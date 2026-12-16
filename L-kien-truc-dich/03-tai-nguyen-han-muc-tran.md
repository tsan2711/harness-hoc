# Bài L03 — Tài nguyên: hạn mức, chuỗi hãng, trần giờ/tiền, và vì sao hết hạn mức không tính là trượt

> **Bạn đã biết** (L00–L02): harness giữ 5 loại việc model không tự làm, trong đó loại 5 là **tài nguyên thật**; controller mỗi 5 phút
> theo dõi việc đang chạy, dừng lượt quá trần giờ, và chỉ giao việc khi có hãng còn hạn mức; số lần thử (`attempts`) quyết định khi nào
> việc bị `blocked`.
> **Bài này mổ phần tài nguyên:** tiền và lượt gọi AI đến từ đâu, hết thì sao, "trần" đặt ở đâu và ai giữ, vì sao lỗi hết hạn mức phải
> tách khỏi lỗi của thợ, và vì sao harness *không* chọn model mạnh/yếu theo độ khó việc.
> Đọc khoảng 18 phút.

---

## 1. Câu chuyện

Một nhóm chạy 6 việc qua đêm trên một tài khoản AI trả theo gói tháng. Gói có **hạn mức 5 giờ**: dùng quá một ngưỡng thì phải đợi tới
khung giờ kế.

**0 giờ 40**, việc thứ 3 đang làm dở thì tài khoản chạm hạn mức. Chương trình AI thoát với thông báo *"usage limit reached, resets at
5:00"*. Controller của nhóm thấy mã thoát khác 0, coi là **trượt**, tăng số lần thử, giao lại ngay. Lần hai thoát sau 3 giây, cùng thông
báo. Lần ba cũng vậy. Việc 3 thành `blocked` — "đã thử 3 lần, thất bại". Rồi tới việc 4, 5, 6: mỗi việc ba lần thử trong vòng 20 phút,
tất cả `blocked`.

Sáng ra, sổ ghi **6 việc thất bại**. Không việc nào thật sự thất bại. Người chủ đọc sổ, nghĩ "tiêu chí khó quá", và hạ tiêu chí xuống.
Một lỗi về **tiền** đã bị ghi thành lỗi về **chất lượng**, và dẫn tới một quyết định sai về chất lượng.

## 2. Dừng 30 giây

- Liệt kê mọi lý do một lượt thợ có thể kết thúc mà **không phải vì thợ làm kém**.
- Nếu bạn chỉ được nhìn log cuối của lượt chạy, làm sao phân biệt "hết hạn mức" với "thợ làm hỏng"?
- Đoán xem: giữa "trần giờ", "trần tiền", "trần token", cái nào **thợ không tự giữ được** dù nó muốn?

---

## 3. Ý chính trong một câu

> **Model không có ví tiền và đồng hồ treo tường. Harness giữ ba thứ đó — còn bao nhiêu, đã tiêu bao nhiêu, đã chạy bao lâu — và
> tách bạch lỗi tài nguyên khỏi lỗi chất lượng. Mọi phán đoán về *cách dùng* tài nguyên (model nào, nghĩ sâu bao nhiêu) để model tự làm.**

Hai câu hỏi tách bạch:

| Câu hỏi | Ai trả lời | Vì sao |
|---|---|---|
| **Còn được chạy không?** (tài khoản còn lượt? đã tiêu quá trần?) | harness | sự thật bên ngoài model: nằm ở máy chủ của hãng, ở đồng hồ, ở sổ chi |
| **Nên dùng bao nhiêu?** (model nào, nghĩ bao lâu, chia việc ra sao) | model (và hãng) | phán đoán theo nội dung việc — đúng thứ model giỏi lên mỗi năm |

Tên chuẩn trong ngành:
- **Circuit breaker** (cầu dao): một dịch vụ lỗi liên tục thì "ngắt" — ngừng gọi nó một thời gian, chuyển sang dự phòng, hết thời gian
  thì thử lại. Không đốt thời gian gọi vào chỗ chắc chắn lỗi.
- **Fallback chain** (chuỗi dự phòng): danh sách thứ tự ưu tiên; cái đầu hỏng thì dùng cái kế.
- **Budget / quota** (ngân sách / hạn mức): trần do người đặt (budget) và trần do nhà cung cấp đặt (quota).
- **Phân loại lỗi** (error taxonomy): lỗi *thử lại được* (tạm thời, không do mình) khác lỗi *không thử lại được* (do mình).

---

## 4. Bốn loại tài nguyên và ai giữ

| Tài nguyên | Ví dụ | Ai đặt trần | Ai đo | Hết thì |
|---|---|---|---|---|
| **Hạn mức tài khoản** (quota) | gói tháng: số lượt / 5 giờ, giới hạn tuần | hãng | hãng (harness chỉ thấy khi bị từ chối) | khoá tài khoản đó một thời gian, dùng tài khoản/hãng kế; việc quay về `todo` **không tính trượt** |
| **Tiền mỗi lượt** | 5 USD cho một việc | người chủ | chương trình của hãng (có cờ trần tiền) | chương trình tự dừng; tính **một lần trượt** — thợ đã có cơ hội và đã biết trần |
| **Giờ mỗi lượt** | 3 giờ | người chủ | controller (đồng hồ) | giết cả nhóm tiến trình, tính một lần trượt (L02) |
| **Máy** | một Unity mỗi lúc, RAM, GPU | thực tế vật lý | controller (`parallel`) | không giao thêm; việc chờ lượt sau |

Ba cột cuối cho thấy một điều: **chỉ hạn mức tài khoản là "không lỗi của ai"**. Trần tiền và trần giờ do chủ đặt và thợ biết trước, nên
vượt trần là thợ đã chọn cách làm tốn hơn mức cho phép — đó *là* một loại trượt, và lời giao lượt sau mang lý do "quá trần" để thợ tự đổi
cách.

---

## 5. Nhận ra "hết hạn mức" — và vì sao không tính là trượt

Câu chuyện mục 1 hỏng ở một chỗ duy nhất: **phân loại lỗi sai**. Cách sửa:

```
lượt thợ thoát
   │
   ├── mã thoát ≠ 0 VÀ vài nghìn ký tự cuối của log khớp mẫu hạn mức
   │     ("usage limit", "rate limit", "429", "quota exceeded", "limit reached"…)
   │        → ghi sự kiện "limit" vào nhật ký (kèm số token đã dùng)
   │        → khoá hãng/tài khoản đó 1 giờ (ghi thời điểm mở khoá vào một file nhỏ)
   │        → việc về todo, attempts KHÔNG đổi
   │        → lượt sau: controller chọn hãng kế trong chuỗi; hết hãng → không giao, đợi
   │
   └── còn lại → attempts + 1 → đi chấm (L07)
```

Vì sao **không tính là trượt**, ba lý do:
1. **Số lần thử là ngân sách cho chất lượng.** Ba lần thử nghĩa là "cho thợ ba cơ hội làm đúng". Tiêu cơ hội vào lỗi không phải của thợ là
   lấy mất cơ hội thật.
2. **Số đo bị nhiễm.** Tỉ lệ trượt (con số c, L09) được dùng để quyết định dời luật, sửa tiêu chí. Trộn lỗi tiền vào là ra quyết định chất
   lượng từ dữ liệu tiền — đúng cái sai của người chủ trong câu chuyện.
3. **Thử lại ngay là vô ích.** Hạn mức không tự hết sau 3 giây. Cầu dao (khoá 1 giờ) ngừng đốt lượt vào chỗ chắc chắn lỗi.

Vì sao nhận ra bằng **mẫu chữ trong log** chứ không hỏi máy chủ của hãng: các chương trình dòng lệnh của hãng không có API công khai cho
"còn bao nhiêu lượt". Mẫu chữ là bằng chứng có sẵn. Cái giá: hãng đổi câu thông báo thì phải thêm mẫu — một dòng, có test.

**Đơn giản hoá đang dùng:** khoá cố định 1 giờ, không đọc giờ mở lại trong thông báo ("resets at 5:00"). Khoá ngắn hơn thời gian thật
thì lượt sau gặp lại lỗi, khoá thêm 1 giờ — tốn vài giây, không tốn lần thử. Đọc chính xác giờ mở là cải tiến khi số đo cho thấy cần.

---

## 6. Năm cách quản tài nguyên — thử trên cùng đêm 6 việc

### Cách A — Không quản: gọi tới khi lỗi

- **Ưu:** không có code.
- **Nhược:** đúng câu chuyện mục 1. Một đêm mất trắng, sổ ghi sai.
- **Điểm gãy:** lần chạm hạn mức đầu tiên.

### Cách B — Chỉ tiêu tỉ lệ model: "model đắt ≤ 40% số lượt"

- **Ưu:** khống chế chi phí trung bình; dễ báo cáo.
- **Nhược:** là chỉ tiêu **hoạt động**, không phải đầu ra (Goodhart, L00). Để giữ chỉ tiêu xanh, việc khó bị giao cho model rẻ, làm hỏng,
  làm lại — tổng tốn hơn. Không ai chứng minh được chỉ tiêu này làm sản phẩm ra nhiều hơn.
- **Điểm gãy:** khi model đắt rẻ đi (giá giảm mỗi năm) — chỉ tiêu cũ thành vô nghĩa nhưng vẫn được giữ.

### Cách C — Harness chọn model theo độ khó việc ("việc cơ học → rẻ, việc phán đoán → đắt")

- **Ưu:** về lý thuyết tiết kiệm.
- **Nhược:** **đoán độ khó là phán đoán** — trước khi làm thì không ai biết chắc. Harness đoán sai thì tốn cả lượt rẻ thất bại lẫn lượt
  đắt làm lại. Phải nuôi bảng phân bậc, luật phân bậc, chỉnh bậc.
- **Điểm gãy:** model mạnh tự điều chỉnh mức suy nghĩ theo việc (đã có ở các model đời mới) → harness quyết đè lên thứ model làm tốt hơn.

### Cách D — Chuỗi dự phòng + cầu dao + trần do chủ đặt (hệ đích)

- **Ưu:** harness chỉ giữ ba sự thật (còn lượt? tiêu bao nhiêu? chạy bao lâu?). Một dòng cấu hình đổi thứ tự hãng. Lỗi tiền không lẫn vào
  lỗi chất lượng.
- **Nhược:** không tối ưu chi phí bằng cách đổi model theo việc — cố ý. Nếu muốn rẻ hơn, chủ hạ trần, model tự xoay trong trần.
- **Điểm gãy:** nhiều tài khoản cùng một hãng với hạn mức khác nhau, chia sẻ giữa nhiều máy → cần sổ hạn mức chung (xem mục 8).

### Cách E — Bộ định tuyến bên ngoài (LLM router: OpenRouter, LiteLLM…)

Một dịch vụ đứng giữa, tự chọn hãng/model theo giá, độ trễ, lỗi.

- **Ưu:** dự phòng giữa nhiều hãng có sẵn, có bảng chi phí.
- **Nhược:** chỉ dùng được với **API trả theo token**, không dùng được với gói tháng của chương trình dòng lệnh chính hãng (Claude Code,
  Codex). Thêm một chỗ dữ liệu đi qua.
- **Điểm gãy:** khi phần lớn công việc chạy bằng gói tháng — trường hợp của một nhóm nhỏ.

## 7. Bảng so sánh

| | Hết hạn mức | Lỗi tiền lẫn lỗi chất lượng? | Ai chọn model | Code phải nuôi | Khi model rẻ đi / giỏi lên |
|---|---|---|---|---|---|
| A. Không quản | mất đêm | **lẫn** | cố định | 0 | — |
| B. Chỉ tiêu tỉ lệ | tuỳ | lẫn | harness (gián tiếp) | trung bình | chỉ tiêu thành lồng |
| C. Theo độ khó | tuỳ | tuỳ | **harness đoán** | **nhiều** | bảng bậc thành lồng |
| **D. Chuỗi + cầu dao + trần** | **chuyển hãng / chờ** | **tách** | **model / một dòng cấu hình** | **~30 dòng** | **không đổi** |
| E. Router ngoài | chuyển hãng | tách | router | 0 (nhưng thêm dịch vụ) | tốt, nhưng chỉ cho API |

**Quy luật rút ra:** harness quản **giới hạn** (đã chạm chưa, còn bao nhiêu), không quản **lựa chọn** (dùng thế nào trong giới hạn). Giới
hạn là sự thật bên ngoài; lựa chọn là phán đoán.

---

## 8. Trần đặt ở đâu — và vì sao đưa con số cho model

Trần có thể giữ ở ba chỗ, từ ngoài vào trong:

| Chỗ | Ví dụ | Bảo đảm? |
|---|---|---|
| **Hệ điều hành / controller** | giết nhóm tiến trình sau 3 giờ | có — thợ không chặn được |
| **Chương trình của hãng** | cờ trần tiền mỗi lượt (`--max-budget-usd` của Claude Code) | có, nếu hãng hỗ trợ — **không phải hãng nào cũng có** |
| **Lời giao** | "bạn có tối đa 3 giờ và 5 USD" | không — đây là **thông tin cho kế hoạch**, không phải chốt |

Hai chỗ đầu là **chốt** (D03 cách B/C). Chỗ thứ ba là **thông tin**: một model biết mình có 3 giờ sẽ lên kế hoạch khác với khi tưởng mình
có vô hạn (ví dụ: chạy bộ test nhỏ trước, không chạy cả bộ 40 phút ba lần). Đúng quy luật 3 của D03: chỉ ghi vào ngữ cảnh khi nó đổi cách
lên kế hoạch — và trần tài nguyên đúng là loại đó.

**Không phải trần nào cũng có chốt.** Một hãng có cờ trần tiền, hãng khác không. Với hãng không có, chốt duy nhất là trần giờ. Ghi rõ
điều này trong cấu hình thay vì giả vờ mọi hãng như nhau.

---

## 9. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 tài khoản, 1 hãng | chạm hạn mức là đợi | gần như không | cầu dao 1 giờ |
| **Vừa** — vài tài khoản, 2 hãng, chạy qua đêm | chuỗi dự phòng | **tài khoản sai** bị dùng (tài khoản cá nhân của chủ thay vì tài khoản dành cho thợ); hai hãng khác cờ trần | thợ chạy trong **hồ sơ riêng** chỉ đăng nhập tài khoản dành cho nó (L04); cấu hình ghi rõ hãng nào có trần tiền |
| **Lớn** — nhiều máy chia chung tài khoản | mỗi máy một controller | máy A biết tài khoản đã chạm hạn mức, máy B không biết và đốt tiếp | **sổ hạn mức chung** (một file/kho dùng chung, ghi "tài khoản X khoá tới 5:00"); trần tiền **theo tuần** cho cả nhóm, không chỉ theo lượt |

Ở quy mô lớn, câu hỏi chuyển từ "lượt này tốn bao nhiêu" sang **"tuần này tốn bao nhiêu cho mỗi tính năng được nhận"** — đó là con số b
của L09, và là con số duy nhất nói được tài nguyên có đang dùng tốt không.

---

## 10. Bốn nền tảng — giới hạn tài nguyên ở tầng hệ điều hành

| | Trần giờ / CPU / RAM cho một tiến trình | Giết cả nhóm | Ghi chú |
|---|---|---|---|
| **macOS** | `ulimit` (CPU giây), không có giới hạn RAM cứng dễ dùng; launchd có `HardResourceLimits` | `killpg` trên nhóm tiến trình (`start_new_session`) | App Nap có thể làm chậm tiến trình nền khi máy rảnh → đo thời gian bằng đồng hồ thật, không bằng CPU |
| **Linux** | **cgroups** (systemd `RuntimeMaxSec`, `MemoryMax`) — chuẩn và mạnh nhất | `killpg` hoặc dừng cả cgroup | container (Docker) là cgroup + namespace |
| **Windows** | **Job Objects**: giới hạn thời gian, RAM, số tiến trình cho cả nhóm | đóng Job → mọi tiến trình trong Job chết | không có nhóm tiến trình kiểu Unix; tiến trình con không tự chết theo cha nếu không dùng Job |
| **iOS / Android** | hệ điều hành tự đặt trần (RAM, thời gian nền) và **giết app không báo trước** | — | app phải luôn sẵn sàng bị giết — cùng lý do controller phải idempotent (L02) |

Điện thoại là ví dụ cực đoan của bài này: hệ điều hành giữ toàn bộ tài nguyên, app không được biết trước khi nào bị dừng, nên app tốt lưu
trạng thái liên tục. Thợ AI trong hệ đích ở vị trí giống app: trần do bên ngoài giữ, nên **ghi chú tiến độ** (L01) phải cập nhật trước
khi dừng, không phải chỉ lúc xong.

---

## 11. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ là cách B + C.** `company/models.toml` chia việc theo bậc (mechanical / routine / judgment / plan), có chỉ tiêu "% Opus ≤ 40%", tràn
sang hãng khác khi bận 15 phút, đổi tài khoản tự động (`acctpick` + registry + breaker). Bản đánh giá `company/research/l10/12-danh-gia-lai.md`
giữ ý tưởng **breaker**, bỏ phần **phân bậc** — vì Bi chốt 12-15 "mặc định Opus, ngày càng dùng model mạnh hơn": bảng bậc là nợ phải nuôi.

**Lõi mới là cách D.** `~/Documents/GitHub/Unity/sanne-core/`:

| Ý trong bài | Chỗ thật |
|---|---|
| chuỗi dự phòng, một dòng | `config.toml`: `chain = ["claude"]` (Codex nghỉ tới hết 12-18; từ 12-19 `["codex", "claude"]`, chỉ tài khoản alanrae) |
| model cố định, không theo độ khó | `config.toml` `[agent.claude] cmd = [… "--model", "opus" …]` |
| trần mỗi lượt | `[caps] usd = 5, hours = 3`; `max_attempts = 3` |
| trần tiền là chốt của hãng | `--max-budget-usd {usd}` trong lệnh Claude; **lệnh Codex không có cờ tương ứng** → với Codex chỉ có trần giờ |
| nhận ra hết hạn mức | `LIMIT_RE` đầu `core.py`; nhánh `limit` trong `def watch` |
| cầu dao 1 giờ | `def set_limit`, `def limits` (file `~/.sanne-core/limits.json`), `def pick_agent` bỏ qua hãng đang khoá |
| đếm token/tiền mỗi lượt cho số đo | `def usage` (đọc dòng kết quả JSON của Claude, sự kiện `turn.completed` / `token_count` của Codex) |
| thợ dùng đúng tài khoản dành cho nó | `def agent_env`: `HOME=~/.sanne-worker`, token dài hạn đọc từ Keychain mục `sanne-worker-claude` (vì hồ sơ HOME giả không có Keychain riêng) |
| một Unity mỗi lúc | `[game.PhantomJoker] parallel = 1`; chấm chạy qua `unity-turn.sh` để xếp lượt Unity |

**Đã dựng 12-16:** lời giao có dòng "Trần lượt này: 3 giờ, 5 USD; lượt thứ 1/3" (`def prompt_for`, commit `45def83`).
**Chưa dựng (thiết kế):** đọc giờ mở khoá trong
thông báo hạn mức; sổ hạn mức chung nhiều máy (chưa có máy thứ hai).

---

## 12. Bài tập (5 phút, không cần máy)

Mỗi kết thúc lượt dưới đây: tính là trượt hay không? Controller làm gì tiếp? Đáp án ở cuối.

1. Thợ thoát mã 1, log cuối: `Error: 429 Too Many Requests`.
2. Thợ chạy 3 giờ 2 phút, bị controller giết.
3. Claude Code tự dừng vì chạm `--max-budget-usd 5`.
4. Máy mất mạng 10 phút, thợ thoát với `ECONNRESET`.
5. Thợ thoát mã 0 nhưng không commit gì.
6. Codex thoát vì tài khoản hết hạn mức tuần (còn 4 ngày mới mở).

---

## Tóm tắt một dòng

**Harness giữ ví tiền và đồng hồ — còn lượt không, tiêu bao nhiêu, chạy bao lâu — đặt chốt ở hệ điều hành và chương trình của hãng, đưa
con số cho model tự liệu, và không bao giờ để lỗi tiền ghi thành lỗi chất lượng; chọn model nào, nghĩ sâu bao nhiêu là việc của model.**

**Giờ bạn biết thêm:** quota vs budget, circuit breaker, fallback chain, phân loại lỗi thử-lại-được / không, LLM router, cgroups, Job
Objects, chốt vs thông tin cho kế hoạch.

**Bài sau (L04):** Cách ly — worktree mỗi việc, hồ sơ thợ riêng, ảnh sao lưu mỗi giờ và đường lùi: làm sao để hỏng một việc không bao giờ
hỏng bản chính.

---

<details><summary>Đáp án bài tập</summary>

1. **Không trượt.** Khớp mẫu hạn mức → khoá hãng 1 giờ, việc về `todo`, `attempts` giữ nguyên, lượt sau dùng hãng kế hoặc đợi.
2. **Trượt** (một lần). Lý do "quá trần 3 giờ" vào lời giao lượt sau.
3. **Trượt.** Trần do chủ đặt, thợ biết trước. Lượt sau thợ thấy lý do và tự chọn cách tốn ít hơn.
4. **Không nên tính trượt** — lỗi hạ tầng tạm thời, cùng loại với hạn mức. Hệ hiện tại *chưa* có mẫu cho lỗi mạng → sẽ bị tính trượt; đây
   là ứng viên thêm mẫu **khi số đo cho thấy nó xảy ra thật** (vòng của D03 mục 8), không thêm trước.
5. **Đi chấm, và trượt ở bước rẻ** ("nhánh không có commit mới"). Không phải lỗi tài nguyên.
6. **Không trượt**, nhưng khoá 1 giờ là quá ngắn: mỗi giờ sẽ thử lại và bị từ chối một lần (tốn vài giây, không tốn lần thử). Chấp nhận
   được; nếu lặp nhiều thì đọc giờ mở khoá từ thông báo, hoặc chủ bỏ hãng khỏi chuỗi bằng một dòng cấu hình.

</details>

## Thuật ngữ

- **Quota** — hạn mức do nhà cung cấp đặt (số lượt, token, trong một khung thời gian).
- **Budget** — trần do chính mình đặt (tiền, giờ mỗi lượt / mỗi tuần).
- **Circuit breaker (cầu dao)** — ngắt gọi một dịch vụ đang lỗi trong một thời gian rồi thử lại.
- **Fallback chain** — danh sách dự phòng theo thứ tự ưu tiên.
- **Lỗi thử-lại-được** — tạm thời, không do bên làm (hạn mức, mạng); không tính vào chất lượng.
- **LLM router** — dịch vụ đứng giữa chọn hãng/model cho mỗi lời gọi API.
- **cgroups / Job Objects** — cơ chế Linux / Windows giới hạn tài nguyên cho cả một nhóm tiến trình.
