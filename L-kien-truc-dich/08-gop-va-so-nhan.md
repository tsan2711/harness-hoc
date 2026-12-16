# Bài L08 — Gộp + sổ nhận: rebase, chấm lại, chỉ fast-forward, và vì sao không còn gộp tay

> **Bạn đã biết** (L01, L04, L07): mỗi việc làm trên nhánh riêng `feat/<việc>` trong worktree riêng; bộ chấm đặt `passed` (hoặc chủ duyệt
> `bi:` thì `passed`); sổ việc có một người ghi cho mỗi trường; nhật ký chỉ ghi thêm.
> **Bài này mổ bước cuối:** việc đã đạt đi vào nhánh chính thế nào, vì sao theo đúng ba động tác (rebase → nếu nhánh chính đã đổi thì chấm
> lại → fast-forward), sổ nhận là gì và vì sao nó chỉ ghi thêm, và vì sao không còn ai gộp tay.
> Đọc khoảng 17 phút.

---

## 1. Câu chuyện

Hai trợ lý AI làm hai việc song song qua đêm. Việc A đổi tên hàm `Damage()` thành `ApplyDamage()` ở mọi chỗ gọi. Việc B thêm kỹ năng mới,
gọi `Damage()`. Mỗi việc được chấm trên nhánh của nó: **cả hai đạt** — vì lúc chấm B, hàm `Damage()` vẫn còn.

Sáng ra, một người gộp A vào nhánh chính, rồi gộp B. Git không báo xung đột: A và B sửa **file khác nhau**. Nhánh chính không build được:
B gọi một hàm không còn tồn tại.

Tuần sau, một người khác gộp tay một việc lúc 11 giờ đêm, giải xung đột bằng cách "lấy bản của tôi", xoá mất nửa thay đổi của việc trước.
Không ai biết việc nào đã thật sự vào nhánh chính, việc nào bị đè — vì ghi chép "việc này đã nhận" nằm trong tin nhắn chat.

Hai lỗi, hai gốc: **đạt trên nhánh ≠ đạt sau khi ghép**, và **gộp tay không để lại bằng chứng**.

## 2. Dừng 30 giây

- Lỗi `Damage()` gọi là gì? Vì sao git không bắt được?
- Có những cách nào đưa một nhánh vào nhánh chính? Cách nào để lại lịch sử dễ đọc nhất?
- "Việc X đã được nhận" nên ghi ở đâu, ai ghi, và có được sửa không?

---

## 3. Ý chính trong một câu

> **Chỉ gộp đúng thứ đã được chấm: đặt nhánh việc lên đỉnh nhánh chính hiện tại (rebase); nếu nhánh chính đã đổi kể từ lúc chấm thì chấm
> lại; rồi chỉ cho phép tiến thẳng (fast-forward) — không có commit gộp, không có tay người giải xung đột; mỗi lần gộp ghi một dòng vào sổ
> nhận chỉ-ghi-thêm, kèm mã commit và đường tới bằng chứng.**

Tên chuẩn:
- **Semantic conflict** (xung đột ngữ nghĩa / xung đột logic): hai thay đổi không đụng cùng dòng nên git ghép êm, nhưng ghép lại thì sai.
  Git chỉ thấy **văn bản**, không thấy **ý nghĩa**.
- **Rebase**: chép lại các commit của nhánh lên trên một gốc mới, như thể nhánh được bắt đầu từ đó.
- **Fast-forward (ff)**: nhánh chính chỉ việc "dời con trỏ" tới commit cuối của nhánh việc — được khi nhánh việc đã nằm *trên* nhánh chính.
  `--ff-only`: nếu không tiến thẳng được thì **từ chối**, không tự tạo commit gộp.
- **Merge queue / "not rocket science rule"** (hàng đợi gộp; quy tắc Graydon Hoare, Rust): *nhánh chính luôn qua test* — chỉ gộp thứ
  đã được test **ở đúng trạng thái sẽ trở thành nhánh chính**.

---

## 4. Ba cách gộp — và vì sao chọn rebase + ff

| Cách | Lịch sử sau đó | Được test đúng trạng thái? | Ghi chú |
|---|---|---|---|
| **Merge commit** (`git merge` tạo commit gộp) | rẽ nhánh rồi hợp lại, nhiều đường | **không** — trạng thái sau gộp chưa ai chạy | dễ, phổ biến; chính là câu chuyện mục 1 |
| **Squash** (nén cả nhánh thành 1 commit) | thẳng, mỗi việc 1 commit | chỉ khi test lại sau nén | mất các bước trung gian của thợ (ghi chú tiến độ vẫn còn) |
| **Rebase + fast-forward** (hệ đích) | **thẳng**, commit của thợ giữ nguyên thứ tự | **có**, nếu chấm lại sau rebase | nhánh chính không bao giờ có commit "do máy gộp" |

Câu hỏi thứ hai ở mục 2: lịch sử **thẳng** là dễ đọc nhất — mỗi commit trên nhánh chính là một bước của một việc đã đạt; `git bisect` (tìm
commit gây lỗi bằng chia đôi) chạy đúng.

---

## 5. Gộp từng bước — đầu vào, xử lý, đầu ra

Đầu vào: một việc `passed`. Đầu ra: việc `done` + một dòng sổ nhận + worktree đã dọn — **hoặc** việc quay về chấm lại / về hàng chờ / đợi.

| # | Bước | Nếu không được | Vì sao |
|---|---|---|---|
| 1 | Kho chính đang đứng ở **nhánh chính** chưa? | **đợi** (ghi "merge-wait"), không làm gì | chủ có thể đang làm tay trên nhánh khác; gộp lúc đó sẽ làm hỏng việc của chủ |
| 2 | Gốc của nhánh việc **có còn là đỉnh nhánh chính** không? | — | biết nhánh chính đã đi tiếp kể từ lúc thợ bắt đầu/được chấm chưa |
| 3a | Nếu còn: sang bước 4 | — | đã test đúng trạng thái sẽ thành nhánh chính |
| 3b | Nếu không: **rebase** nhánh việc lên đỉnh mới | xung đột → huỷ rebase, **trượt** "xung đột khi rebase; làm lại trên nhánh chính mới" | không có tay người giải xung đột: thợ lượt sau làm lại trên gốc mới, và bộ chấm chấm lại toàn bộ |
| 3c | Rebase êm → **chấm lại phần máy** (lệnh kiểm + test ẩn + vùng khai báo), *không* hỏi lại AI chấm hay chủ | trượt như mọi lần trượt | **đây là chỗ bắt lỗi `Damage()`**. Giữ kết quả AI/chủ vì diff của thợ không đổi — chỉ gốc đổi |
| 4 | `merge --ff-only` | không tiến thẳng được (ai đó vừa commit vào nhánh chính) → **đợi**, tick sau làm lại từ bước 2 | không bao giờ tự tạo commit gộp |
| 5 | Ghi **một dòng** vào sổ nhận, commit riêng dòng đó | — | bằng chứng: ngày, việc, ai nhận (bộ chấm / chủ), đường tới nhật ký, mã commit |
| 6 | Đẩy lên kho từ xa **nếu** cấu hình cho phép | — | có game chủ muốn tự đẩy |
| 7 | Dọn worktree + nhánh việc; việc → `done` | — | worktree vứt được (L04) |

Câu hỏi đầu mục 2: lỗi `Damage()` là **xung đột ngữ nghĩa**; git không bắt vì hai việc không sửa cùng dòng. Chỉ **chạy test trên trạng
thái đã ghép** mới bắt được — bước 3c.

**Vì sao không gộp hàng loạt?** Hàng đợi gộp lớn (GitHub merge queue, Bors) gom nhiều việc, test chung một lần cho rẻ, trượt thì chia đôi
tìm thủ phạm. Hệ đích gộp **từng việc một** trong một vòng: ở quy mô vài chục việc/đêm, đơn giản hơn và lý do trượt luôn thuộc đúng một
việc. Gom mẻ là lựa chọn khi quy mô lớn (mục 8).

---

## 6. Sổ nhận — vì sao chỉ ghi thêm

**Sổ nhận** (accepted ledger) là một file trong **kho của game**, mỗi dòng một việc đã vào nhánh chính:

```json
{"date": "2026-12-16", "feature": "kit-sign", "accepted_by": "bi", "evidence": "sanne-core:~/.sanne-core/PJ/runs.jsonl#kit-sign", "commit": "a1b2c3d"}
```

Ba thiết kế, ba lý do:

| Thiết kế | Vì sao |
|---|---|
| **Chỉ ghi thêm**, không sửa, không xoá | lịch sử nhận là sự thật đã xảy ra; sửa được thì không còn là bằng chứng. Sai thì ghi thêm dòng đính chính |
| **Chỉ lõi ghi**; thợ sửa nó → trượt (L07 bước 3) | người làm không tự ghi "đã nhận" — tách nhiệm vụ |
| **Nằm trong kho game**, không trong thư mục lõi | đi theo code: clone kho là có cả lịch sử nhận; ai đọc kho cũng thấy việc nào đã vào, ai nhận, bằng chứng ở đâu |

Câu hỏi thứ ba mục 2: ghi **trong kho**, **do lõi ghi lúc gộp**, **không sửa**.

Sổ nhận khác **nhật ký chạy** (`runs.jsonl`, L01): nhật ký ghi *mọi* sự kiện (giao, thoát, chấm, trượt…), nằm ở lõi; sổ nhận chỉ ghi *kết
quả cuối*, nằm ở game và trỏ ngược về nhật ký. Sổ nhận là thứ dùng để **đo** (L09: số việc xong mỗi tuần) và để người ngoài kiểm.

---

## 7. Vì sao không còn gộp tay

| Gộp tay làm được | Hệ đích thay bằng |
|---|---|
| giải xung đột | trượt + thợ làm lại trên gốc mới (rẻ hơn thời gian người, và kết quả được chấm lại) |
| "nhìn qua thấy ổn" | bộ chấm (L07) |
| chọn lúc gộp | vòng 5 phút + bước 1 (đợi khi chủ không ở nhánh chính) |
| ghi "đã nhận" | sổ nhận tự ghi |

Chủ vẫn có thể commit tay vào nhánh chính bất cứ lúc nào — vòng gộp chỉ **đợi** và **rebase lên** thay đổi của chủ, rồi chấm lại. Chủ
không bao giờ phải giải xung đột cho máy.

---

## 8. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 việc song song | gốc hiếm khi đổi | gần như không | — |
| **Vừa** — vài việc song song, chấm lại tốn phút (Unity) | việc gộp trước làm việc sau phải chấm lại | **chấm lại dây chuyền**: N việc cùng đạt → việc thứ N chấm lại N−1 lần | `touches` không giao nhau → ít xung đột; giữ song song thấp với game chấm đắt |
| **Lớn** — hàng chục việc/giờ | chấm lại từng việc không kịp | hàng đợi gộp dài hơn hàng đợi làm | **gom mẻ** (test chung N việc, trượt thì chia đôi), **test có chọn lọc** (chỉ test phần bị ảnh hưởng), hoặc tách kho |

---

## 9. Bốn nền tảng

| | Lưu ý khi gộp tự động |
|---|---|
| **macOS** | hệ file mặc định **không phân biệt hoa thường**: hai việc tạo `Enemy.cs` và `enemy.cs` → git trên Mac lẫn lộn. Kiểm tên trùng khác hoa thường là kiểm rẻ nên có |
| **Linux** | phân biệt hoa thường; là chỗ hai file trên cùng tồn tại được — lỗi chỉ lộ khi người dùng Mac/Windows clone |
| **Windows** | không phân biệt hoa thường; **xuống dòng CRLF** — cấu hình `core.autocrlf` khác nhau làm diff "đổi toàn bộ file" và rebase xung đột giả. Cố định bằng `.gitattributes` |
| **iOS / Android** | gộp vào nhánh chính ≠ phát hành: bản dựng cho cửa hàng là một bước riêng (ký, tải lên). Sổ nhận ghi việc đã vào code, không phải đã tới người chơi |

Với Unity thêm: file `.meta` (mã định danh tài nguyên) và scene/prefab dạng YAML — hai việc cùng sửa một scene gần như luôn xung đột. Đó là
lý do `touches` cho scene nên hẹp và ít việc song song đụng scene.

---

## 10. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ:** phiên AI tự commit + push thẳng lên `main` của repo dùng chung (luật "pull trước, commit nhỏ, push ngay"); va chạm giữa các
phiên được giữ bằng WORKBOARD (bảng nhận mảng) và lời nhắc. Sổ `production/accepted.jsonl` của PJ có, nhưng do agent QA/GD ghi.

**Lõi mới:** `sanne-core/core.py` `def merge`.

| Ý trong bài | Chỗ thật |
|---|---|
| bước 1: kho chính phải ở nhánh chính, không thì đợi | `symbolic-ref --short HEAD` ≠ `game.main` → log `merge-wait` |
| bước 2–3: gốc còn là đỉnh? rebase, xung đột → trượt | `merge-base` so `rev-parse main`; `rebase` / `rebase --abort` + `fail` |
| bước 3c: chấm lại phần máy sau rebase | log `rebase`, `status = 'grading'`, cờ `rebased`; `grade` thấy cờ thì bỏ `review:` và `bi:` — **thêm 12-16** (commit `5f0e090`). Trước đó gộp rebase rồi ff luôn, nên một việc chờ `bi:` nửa ngày có thể vào `main` ở tổ hợp chưa ai test. Test: `test_main_moved_breaks_combo_not_merged`, `test_main_moved_after_bi_accept_regrades_machine_only` |
| bước 4: chỉ tiến thẳng | `merge --ff-only`; không được → `merge-wait` |
| bước 5: sổ nhận | `ACCEPTED = docs/production/accepted.jsonl` (trong `PROTECTED`); dòng có `date, feature, accepted_by, evidence, commit`; commit `accepted: <việc> (<ai>)` |
| bước 6: đẩy tuỳ game | `push = false` cho PJ (Bi tự đẩy) |
| bước 7 | `drop_wt`, `status = 'done'` |
| lần duyệt cũ không áp cho bản làm lại | `fail` xoá `accepted_by` (cũng 12-16) |
| song song thấp với game chấm đắt | `[game.PhantomJoker] parallel = 1` |

---

## 11. Bài tập (5 phút, không cần máy)

1. Việc A đạt lúc 2:00, gộp lúc 2:05 — nhánh chính không đổi giữa hai lúc. Có chấm lại không?
2. Việc B đạt, chờ `bi:`. Trong lúc chờ, chủ commit tay sửa một file khác. Chủ `accept` B. Chuyện gì xảy ra, theo thứ tự?
3. Như câu 2, nhưng commit của chủ sửa đúng dòng B sửa.
4. Lúc vòng gộp chạy, chủ đang đứng ở nhánh `thu-nghiem`.
5. Một việc sửa `accepted.jsonl` để xoá dòng của việc cũ "cho gọn".
6. Vì sao chấm lại sau rebase không hỏi lại AI chấm?

---

## Tóm tắt một dòng

**Chỉ gộp đúng trạng thái đã được chấm: rebase lên đỉnh nhánh chính, nhánh chính đã đổi thì chấm lại phần máy, rồi chỉ fast-forward; xung
đột thì thợ làm lại chứ không ai giải tay; mỗi lần gộp ghi một dòng chỉ-ghi-thêm vào sổ nhận trong kho game, trỏ về bằng chứng.**

**Giờ bạn biết thêm:** xung đột ngữ nghĩa, rebase, fast-forward / `--ff-only`, quy tắc "nhánh chính luôn qua test", hàng đợi gộp và gom
mẻ, lịch sử thẳng + bisect, sổ nhận vs nhật ký chạy, hoa thường và CRLF khi gộp đa nền tảng.

**Bài sau (L09):** Đo 4 số a/b/c/d — số việc xong, token mỗi việc, tỉ lệ trượt, tỉ lệ phí — và vòng phản hồi: đo để quyết, không đo để
trang trí.

---

<details><summary>Đáp án bài tập</summary>

1. Không — gốc vẫn là đỉnh (bước 3a), gộp thẳng.
2. `accept` → `passed` → vòng gộp: gốc ≠ đỉnh → rebase êm → log `rebase` → `grading` → chấm lại phần máy (không hỏi lại chủ) → đạt →
   fast-forward → sổ nhận ghi `accepted_by: bi`.
3. Rebase xung đột → huỷ → **trượt** "xung đột khi rebase…", lần duyệt cũ bị xoá; thợ lượt sau làm lại trên gốc mới; xong lại phải qua
   đủ phễu, kể cả `bi:`.
4. Bước 1 → `merge-wait`, đợi; khi chủ quay về nhánh chính, tick sau gộp.
5. L07 bước 3 → trượt (file chỉ lõi ghi). Sổ nhận không bao giờ xoá dòng.
6. Diff của thợ không đổi, chỉ gốc đổi; AI chấm và chủ đã chấm *nội dung thay đổi*. Cái gốc mới có thể làm hỏng là **hành vi** — thứ lệnh
   kiểm và test ẩn bắt được, rẻ hơn hỏi lại.

</details>

## Thuật ngữ

- **Xung đột ngữ nghĩa** — ghép êm về văn bản nhưng sai về ý nghĩa.
- **Rebase** — đặt lại các commit của nhánh lên gốc mới.
- **Fast-forward / `--ff-only`** — nhánh chính chỉ dời con trỏ; không được thì từ chối.
- **Merge queue** — hàng đợi gộp, test đúng trạng thái sẽ thành nhánh chính.
- **Bisect** — tìm commit gây lỗi bằng chia đôi lịch sử.
- **Sổ nhận** — file chỉ-ghi-thêm trong kho game, mỗi dòng một việc đã vào nhánh chính.
