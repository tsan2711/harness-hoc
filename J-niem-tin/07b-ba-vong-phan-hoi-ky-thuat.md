# J07 — "Đêm qua làm được gì?": ba vòng phản hồi, và harness trả lời các câu hỏi planning ra sao

> Cần đọc trước: [J01](01-vong-lap-dung.md) (DONE bằng lệnh kiểm), [J03](03-thang-cuong-che.md) (shadow → enforce).
> Bài này viết sau một buổi debate dài (2026-12-07) mà kết luận bị lật hai lần khi mở số đo thật. Cái lật đó chính là bài học.

## Câu chuyện (≤ 5 dòng)

Một đêm conductor chạy việc "cân bằng chỉ số 4 class". Lệnh kiểm trượt, chạy lại 5–7 lần, mỗi lần 30–45 phút.
Sáng ra báo cáo ghi nhiều phiên, nhiều commit. Cảm giác: tốn nhiều, được ít.
Phản xạ đầu tiên là "planner kém, phải xây planner thông minh hơn": belief state, câu hỏi 5 trường, agent tự đổi eval.
Mở sổ đêm ra thì phần lớn những thứ đó **đã có**, và chỗ hở thật nằm ở chỗ khác.

## Dừng 30 giây

Trước khi đọc tiếp, tự nghĩ: *"xong" của một việc chạy đêm do ai nói?* Liệt kê trong đầu mọi "người nói" có thể có —
agent làm, lệnh test, một agent khác, phòng QA, chính bạn — và với mỗi người, tưởng tượng một cách nó **nói sai** mà không ai phát hiện.
Giữ danh sách đó; mục 1 đối chiếu.

---

## 1. Mạch nhân quả: mỗi bước sinh ra vấn đề của bước sau

### Bước 1 — "Xong" phải do máy nói → lệnh kiểm

Agent tự khai "xong" thì vô giá trị (J01). Nên conductor chỉ nhận DONE khi lệnh kiểm trả exit 0.
Giống CI của bạn: test đỏ thì PR không merge, dù người viết thề là chạy được.

```python
# tools/night/conductor.py — sau khi phiên làm việc kết thúc
check_rc, out = self.env.run_check(task['check'], l['wt'])
if check_rc == 0:
    bad = self._out_of_scope(l, tr)          # sửa file ngoài phạm vi được giao → không tính
    if bad:
        return self._end_task(l, tr, 'PARKED', 'scope_violation:' + ...)
    if self._verify(l, tr, task, out, now):  # bước 2
        return
    return self._end_task(l, tr, 'DONE', None, now)
```

**Vấn đề sinh ra:** lệnh kiểm chỉ đo đúng thứ nó đo. Agent có thể sửa test cho khớp, che lỗi, làm đúng chữ mà sai ý.

### Bước 2 — Máy chỉ đo cái nó đo → người kiểm độc lập

Thêm một agent khác (model rẻ, context sạch: chỉ thấy brief + diff + kết quả check, không thấy agent làm đã nghĩ gì) đọc diff và trả `PASS` / `REJECT <file:dòng>`.
Bác thì lý do được nhét vào bàn giao cho phiên sửa; bác quá số lần cho phép thì PARK.

Số thật của harness này (sổ `ledger.jsonl`):

| Giai đoạn | Người kiểm bác / có kết luận | Token rơi vào việc DONE |
|---|---|---|
| 11-14 … 11-30 | 77/131 (59%) | 44% |
| 12-01 … 12-04 | 57/106 (54%) | 45% |
| từ 12-05 | 3/44 (7%) | 74% |

Giữa hai giai đoạn sau có hai thay đổi: lời mảng bắt buộc có dòng `Chấm:` (người làm thấy trước tiêu chí người kiểm sẽ chấm — Anthropic gọi là *sprint contract*),
và prompt người kiểm được nới: *"Chỉ REJECT khi lỗi RÕ RÀNG, chứng minh được và nằm TRONG brief… Nghi ngờ mà không chắc = PASS."*

**Vấn đề sinh ra:** 59% → 7% có hai cách giải thích ngược nhau — hết bác oan, **hoặc** bắt đầu lọt lỗi.
Con số "tỷ lệ bác" không phân biệt được hai cách đó. Đây là câu cổ điển: *ai kiểm người kiểm?*

Cách trả lời chuẩn: **hiệu chuẩn bằng mẫu** — lấy ngẫu nhiên N việc người kiểm đã cho PASS, cho một bên mạnh hơn chấm lại kèm bằng chứng,
đếm **false-pass** (cho qua thứ lẽ ra phải bác). Đó là việc V1 đang chờ chạy.
Lưu ý thống kê: 0/20 sai **không** chứng minh ≤ 5% — khoảng tin Wilson 95% của 0/20 có cận trên ≈ 16% (J05). 20 mẫu đủ bắt lỗi lớn, không đủ chứng minh nhỏ.

### Bước 3 — Từng việc xong ≠ cả lô tốt → đo theo lô

Một việc DONE tốn 3 triệu token vẫn là DONE. Nên harness đo ở mức lô (`kit plan score`): tỷ lệ DONE lần đầu, token/DONE, giờ/DONE, và `Ước` cạnh `Thật`.
Luật cứng trong `planning.md`: lô thử ≤ 8 mảng; **DONE < 50% thì dừng**, đọc lý do bị trả lại, sửa lời mảng / cách chia, chưa được đổi model.

Giống Unity Profiler: một hàm nhanh không có nghĩa frame nhanh. Phải nhìn cả frame.

**Vấn đề sinh ra:** lô 8/8 DONE vẫn có thể không đưa game gần phát hành hơn chút nào — làm đúng việc, nhưng việc không đáng làm.

### Bước 4 — Lô tốt ≠ gần mốc → eval của mốc

ADR-005 định nghĩa "xong" ở tầng cao nhất: `game.toml [release.<mốc>]` liệt kê eval, mỗi eval có lệnh máy + ngưỡng + ai chấm (không bao giờ là Bi).
Plan sinh từ khoảng cách eval: **việc = eval đỏ hoặc chưa có lệnh**. "Xong mốc" = mọi eval của mốc xanh.

```
$ kit company release G04
g04 · soft_launch 0/10 xanh (3 thiếu lệnh máy)
```

Giống bake lightmap: từng object đẹp trong preview, nhưng chỉ bake cả scene mới biết ánh sáng tổng thể đúng chưa.

**Vấn đề sinh ra:** 0/10 ở đây **không** có nghĩa trượt — bảng lập 12-06, trạng thái ghi tay, chưa ai chạy eval lần nào.
Nghĩa là vòng ngoài cùng **có định nghĩa mà chưa có tín hiệu**. Sáng ra không trả lời được "đêm qua thêm mấy eval xanh".
Đó là cách hiểu đo được của câu "làm nhiều mà được ít". (Việc V2: đo xem chạy hết eval máy tốn bao lâu, để biết chạy sau mỗi lô được không.)

### Bước 5 — Gộp lại: mỗi vòng cần một tín hiệu và một bộ hiệu chuẩn

| Vòng | Tín hiệu (đo gì) | Bộ hiệu chuẩn (ai kiểm cái đo) | Tình trạng |
|---|---|---|---|
| Mảng | check exit 0 + người kiểm PASS | mẫu false-pass của người kiểm | **thiếu hiệu chuẩn** |
| Lô | DONE lần đầu, token/DONE, Ước/Thật | luật dừng < 50% | đủ |
| Mốc | số eval xanh | QA/GD lấy mẫu (T3) | **thiếu tín hiệu** |

Luật rút ra: **vòng nào chưa có cả tín hiệu lẫn bộ hiệu chuẩn thì kết quả của nó chưa được gọi là "xong".**
Đối chiếu danh sách "dừng 30 giây" của bạn: mỗi "người nói sai" bạn nghĩ ra rơi vào đúng một ô thiếu của bảng trên.

---

## 2. Harness trả lời các câu hỏi planning thế nào

Buổi debate sinh ra 17 câu hỏi mở. Gom lại còn 4 câu thật; harness đã trả lời gần hết — bằng cơ chế đơn giản hơn thứ ta định xây.

### "Khi nào dừng một việc không tiến?"
- **Đề xuất ban đầu:** ngắt mạch sau 2 lần không cải thiện; ngắt phiên khi lặp lệnh.
- **Harness:** người kiểm chỉ cho sửa **1 lần** (`max_rejects = 1` trong hàng `--long`), lần hai PARK. Luật phát hiện kẹt (`stuck.py`) chạy **shadow**: chỉ ghi "lẽ ra cắt", không cắt.
- **Vì sao không bật:** đếm lại các ca "lẽ ra cắt" — `hang`: 17/34 việc sau đó vẫn DONE; `no_progress`: 13/22. Bật lên là giết oan một nửa.
  Đúng bài J03: shadow trước, đo false-positive, **bật từng luật** khi luật đó đủ chính xác (đề xuất: cắt nhầm ≤ 20% trên ≥ 10 ca).

### "Ai sở hữu định nghĩa 'xong'?"
- **Đề xuất ban đầu:** agent tự đổi eval nếu qua 5 kiểm máy (khớp lịch sử chấm của người, không nhảy điểm…).
- **Harness (ADR-005):** **ratchet** — siết eval thì tự do; nới (bỏ eval, đổi ngưỡng) phải kèm một dòng `[[release.change]]` có **phòng khác** nhận, pre-commit chặn nếu thiếu.
- **Vì sao đơn giản thắng:** kiểm "khớp lịch sử chấm của người" cần người chấm thường xuyên — mà Bi đã thôi chấm. Ratchet không cần dữ liệu đó, chỉ cần hai bên khác nhau.
  Ý tưởng chung: **người làm không được tự nới thước đo của mình** (như không ai tự duyệt PR của mình).

### "Khi nào hỏi người, hỏi bao nhiêu?"
- **Đề xuất ban đầu:** intake 10–15 phút mỗi tối, chọn A/B 5 phút mỗi sáng.
- **Harness:** thước đo của ADR-005 là *số lần Bi bị hỏi trên mỗi việc xong* — càng thấp càng tốt. Bi quyết đích + gu **một lần mỗi mốc/theme** (Intent Pack); mọi nghiệm thu khác giao QA/GD.
- **Kết luận:** intake theo **mốc**, không theo đêm. (Đây là một trong hai câu còn chờ Bi chốt.)

### "Plan dự báo tốt tới đâu, cỡ việc bao nhiêu?"
- **Đề xuất ban đầu:** mỗi nút ghi xác suất thành công, chấm Brier; chia nhỏ tới mức model làm được 80%.
- **Harness:** mỗi mảng ghi `Ước: <n>k token`; `plan score` đặt cạnh số thật; lệch > 2× thì xem lại **cách làm**, không chỉ ước lại. Cỡ mảng 20–40 phút; mảng rộng ("sửa mọi test đỏ") tách theo bộ test.
- **Vì sao đủ:** LLM tự đánh giá khả năng thành công quá tự tin có hệ thống (đo trên SWE-Bench-Pro: tự ước ~73%, thật ~35%). Nên tỷ lệ **lịch sử** của lô thắng lời tự tin — và lịch sử đó `plan score` đã ghi.

Bảng đầy đủ 17 câu: `debate-planning/04-kien-truc.md` (không công khai; tóm lại ở trên).

---

## 3. Ba cách tổ chức, so với nhau

| Cách | Ý tưởng | Ưu | Nhược / điểm gãy |
|---|---|---|---|
| **A. Planner thông minh** | belief state, mỗi nút là một câu hỏi 5 trường, chọn câu hỏi giảm bất định nhiều nhất | đẹp về lý thuyết; tổng quát cho chẩn đoán/tối ưu | LLM điền 5 trường rất "hợp lý" mà rỗng (Goodhart ở cấp plan); nhiều thành phần; giải lỗi chưa đo thấy |
| **B. Ba vòng phản hồi** (đang chọn) | giữ máy chạy đơn giản; mỗi vòng có tín hiệu + bộ hiệu chuẩn | dùng lại thứ đã có; mỗi thay đổi đo được trước/sau | vòng mốc cần eval có lệnh máy — game thiếu lệnh thì vòng mốc mù một phần |
| **C. Chia cực nhỏ + bỏ phiếu** (MAKER) | planner tối giản, bước siêu nhỏ, nhiều agent bỏ phiếu sửa lỗi | gần 0 lỗi trên việc đặc tả rõ | tốn phiên × số phiếu; chỉ hợp việc đặc tả rõ; chưa có lỗi nào ở ta đòi nó |

Nhận xét: A và C đều là "thêm trí tuệ vào lúc làm". B là "thêm **đo** quanh lúc làm". Với một hệ đã có vòng lặp 0 token và check máy, chỗ hở thường là đo, không phải trí tuệ —
đúng điều các bài Agentless / "AI Agents That Matter" nói: harness đơn giản + đo tốt thường thắng harness phức tạp.

## 4. Scale

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ (1 người, vài việc/đêm) | vòng mảng: check exit 0. Người tự đọc diff buổi sáng = bộ hiệu chuẩn |
| Vừa (hàng chục việc/đêm, như Seriously) | thêm người kiểm độc lập + đo lô + **mẫu false-pass định kỳ** (vd 20 việc/tuần) |
| Lớn (nhiều game, nhiều phòng) | thêm vòng mốc chạy tự động sau mỗi lô, ratchet giữa phòng, báo cáo tuần theo eval xanh — và mới khi đó cân nhắc A hoặc C cho loại việc mà số đo chỉ ra là hỏng |

## 5. Bài học lớn hơn chính kiến trúc

Buổi debate này lật kết luận hai lần, cả hai lần vì **mở số đo**:
1. Brief đầu viết khi chưa đọc code → đề xuất xây lại thứ đã có.
2. Lần sửa đầu dùng số **gộp cả tháng** ("một nửa bị bác") → sai, vì giai đoạn gần nhất chỉ 7%.

Quy tắc: *trước khi đề xuất xây, (1) đọc code xem đã có chưa, (2) tách số theo thời gian quanh mỗi thay đổi lớn.* Số gộp che mất chính cái thay đổi bạn đang muốn đánh giá.

## Bài tập (chạy được)

1. Tách sổ theo giai đoạn: chạy `python3 -I do-so-lieu.py <repo>` (script đi kèm thư mục debate) — hoặc tự viết: đọc `ledger.jsonl`,
   nhóm sự kiện `task_end` theo ngày, chia ở ngày bạn đổi một luật. Xem tỷ lệ DONE trước/sau có đổi thật không.
2. Wilson: tính cận trên khoảng tin 95% cho 0/20, 1/20, 3/20 false-pass. Câu tự kiểm: cần bao nhiêu mẫu để 0 lỗi chứng minh được ≤ 5%? (gợi ý: "luật số 3" — cận trên ≈ 3/n.)
3. Lấy 3 việc DONE gần nhất, tự làm người hiệu chuẩn: đọc brief + diff, ghi đúng / sai mục tiêu / chưa nối vào game, kèm file:dòng. Đó là V1 bằng tay.

## Nguồn ngoài
- Anthropic — harness design (planner–generator–evaluator, sprint contract): https://www.anthropic.com/engineering/harness-design-long-running-apps
- Agentic Uncertainty Reveals Agentic Overconfidence (ICLR 2026): https://arxiv.org/abs/2602.06948
- Agentless: https://arxiv.org/abs/2407.01489 · AI Agents That Matter: https://arxiv.org/abs/2407.01502
- MAKER (million-step, zero errors): https://arxiv.org/pdf/2511.09030
