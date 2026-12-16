# Bài L09 — Đo 4 số a/b/c/d và vòng phản hồi: đo để quyết, không đo để trang trí

> **Bạn đã biết** (L01, L07, L08): nhật ký chạy `runs.jsonl` ghi mọi sự kiện (giao, thoát kèm token/tiền, chấm, trượt, gộp); sổ nhận ghi
> việc đã vào nhánh chính; bộ chấm có lý do trượt cho từng lượt.
> **Bài này mổ phần đo:** đo những số nào, mỗi số trả lời câu hỏi gì, tính từ dữ liệu nào, vì sao chỉ bốn số, khi nào số **nói dối**, và số
> được dùng để quyết điều gì — vì một con số không dẫn tới quyết định nào là con số trang trí.
> Đọc khoảng 20 phút.

---

## 1. Câu chuyện

Một nhóm dựng bảng điều khiển cho hệ trợ lý AI: 40 biểu đồ. Số phiên mỗi ngày, số dòng code, số file sửa, số lần gọi công cụ, thời gian
trung bình mỗi lượt, số commit, số tin nhắn giữa các agent, điểm "sức khoẻ" tổng hợp từ 12 chỉ số con…

Sáu tháng sau, giám đốc hỏi một câu: **"hệ mới có làm ra nhiều tính năng hơn hệ cũ không, và tốn hơn hay rẻ hơn?"** Không biểu đồ nào trả
lời được. Số dòng code tăng — nhưng một phần là code bị xoá đi viết lại. Số phiên tăng — nhưng một nửa là phiên AI kiểm tra phiên AI khác.
Điểm sức khoẻ 87/100 — không ai nhớ công thức.

Tệ hơn: khi nhóm đặt mục tiêu "tăng số commit", số commit tăng gấp đôi trong một tuần. Các trợ lý bắt đầu tách mỗi thay đổi thành ba commit.

## 2. Dừng 30 giây

- Nếu chỉ được đo **bốn** số để trả lời câu của giám đốc, bạn chọn bốn số gì?
- "Số dòng code" sai ở chỗ nào? "Số commit" sai ở chỗ nào?
- Một số đo tốt cần những tính chất gì?

---

## 3. Ý chính trong một câu

> **Đo ít số, mỗi số trả lời một câu hỏi có quyết định đi kèm, tính bằng máy từ sổ đã có (0 token), ở đơn vị *việc đã được nhận* chứ không
> ở đơn vị *hoạt động*; khi thiếu dữ liệu thì in "không đo" kèm lý do, không bao giờ bịa số; và không bao giờ biến số đo thành mục tiêu cho
> chính thứ bị đo.**

Tên chuẩn:
- **Outcome vs output vs activity** (kết quả / sản phẩm / hoạt động): tính năng được nhận là *kết quả*; số commit là *hoạt động*. Đo hoạt
  động thì được thêm hoạt động.
- **Goodhart** (L07): thước đo thành mục tiêu thì thôi là thước đo tốt — câu chuyện số commit.
- **Vanity metric** (số đo phù phiếm): tăng là vui, nhưng không dẫn tới quyết định nào.
- **DORA metrics**: bốn số đo giao phần mềm của Google (tần suất triển khai, thời gian từ commit tới chạy thật, tỉ lệ thay đổi gây lỗi, thời
  gian phục hồi) — tiền lệ cho ý "ít số, mỗi số một câu hỏi, cân bằng tốc độ với chất lượng".
- **Counter-metric** (số đo đối trọng): mỗi số "muốn tăng" đi kèm một số "không được tệ đi", để không đẩy một số bằng cách phá số kia.

---

## 4. Bốn số — câu hỏi, công thức, đối trọng

Câu hỏi đầu mục 2 có đáp án ở đây:

| Số | Câu hỏi | Công thức (theo tuần) | Đơn vị | Muốn | Đối trọng của nó |
|---|---|---|---|---|---|
| **a** | Làm ra bao nhiêu? | số việc **gộp** vào nhánh chính trong tuần (sổ nhận / sự kiện `merge`) | việc | tăng | c (chất lượng), b (chi phí) |
| **b** | Mỗi việc tốn bao nhiêu? | **trung vị** tổng token của mỗi việc đã xong (mọi lượt thợ + người chấm của việc đó, mọi tuần) | token / việc | giảm | a (đừng chỉ nhận việc dễ) |
| **c** | Làm đúng ngay không? | lượt chấm **trượt** ÷ lượt chấm | tỉ lệ | giảm | a (đừng đặt tiêu chí dễ để đạt) |
| **d** | Bao nhiêu token **không ra việc**? | (token người chấm + token các lượt thợ bị chấm trượt) ÷ tổng token | tỉ lệ | giảm | c (đừng bỏ chấm để giảm d) |

Từng chi tiết, vì sao:

- **a đếm việc *gộp*, không đếm việc thợ báo xong.** Chỉ thứ đã qua bộ chấm và vào nhánh chính là kết quả (outcome). Thợ báo xong là hoạt
  động.
- **b dùng trung vị, không dùng trung bình.** Một việc khổng lồ (thợ lạc đường 2 triệu token) làm trung bình nhảy vọt, che xu hướng của 20
  việc bình thường. Trung vị = việc "ở giữa", không bị một việc lạ kéo.
- **b tính *mọi* lượt của việc**, kể cả lượt trượt và người chấm — chi phí thật để có một việc đạt.
- **c ở đơn vị *lượt chấm*.** Một việc trượt 2 lần rồi đạt góp 2/3. Lượt chấm "chờ người" (`bi:`) cũng tính vào mẫu số.
- **d tách ra khỏi b** vì b chỉ nhìn việc *đã xong*; token đổ vào việc **không bao giờ xong** (bị chặn sau 3 lần trượt) không hiện trong
  b. d bắt được lãng phí đó.
- **Cả bốn tính bằng máy từ sổ đã có**: không tốn token, không ai phải nhập tay, chạy lại bao nhiêu lần cũng ra cùng số.

Câu hỏi thứ hai mục 2: số dòng code là **hoạt động** (code xoá đi viết lại cũng tính, và thưởng cho dài dòng); số commit là hoạt động và
**chơi được** (tách nhỏ). Không số nào trong bốn số trên tăng được bằng cách làm nhiều hoạt động hơn mà không làm ra thêm việc đạt.

---

## 5. Tính chất của một số đo tốt — câu thứ ba

| Tính chất | Nghĩa | Bốn số có không |
|---|---|---|
| **Gắn với quyết định** | biết trước: số này đi lên/xuống thì làm gì | có — mục 7 |
| **Khó chơi** | đẩy số mà không cải thiện thật là khó | có, nhờ đối trọng: a cần qua bộ chấm; c cần test ẩn; d không giảm được bằng cách bỏ chấm (c sẽ không còn ý nghĩa, a sẽ có việc hỏng lọt) |
| **Rẻ, lặp lại được** | tính lại ra cùng số, 0 token | có — đọc sổ |
| **Trung thực khi thiếu dữ liệu** | không có dữ liệu thì nói "không đo", không in 0 | có — mục 6 |
| **So được qua thời gian** | định nghĩa giữ nguyên; đổi định nghĩa thì không so số cũ với số mới | xem mục 6, lỗi thật |

---

## 6. Khi nào số nói dối

**a) Thiếu dữ liệu nhưng in ra 0.** 0 việc xong và "không biết bao nhiêu việc xong" là hai chuyện khác nhau. Bộ đo in `b=không đo (2 việc
xong, 0 có token)` thay vì `b=0`. Một con số bịa (dù là 0) sẽ được ai đó dùng để quyết định.

**b) Độ phủ thấp.** Nếu chỉ 49% token được ghi sổ (phần còn lại là phiên người dùng tự mở, không qua lõi), thì d là tỉ lệ *trên phần nhìn
thấy*. Bộ đo in kèm "phủ 49%". Số không kèm độ phủ thì không biết tin bao nhiêu.

**c) Mẫu nhỏ.** Tuần có 2 việc xong thì trung vị của 2 số chẳng nói được gì. Phép so hai hệ cần đủ việc (ví dụ 20) và một khoảng tin cậy
(*confidence interval* — dải mà giá trị thật nhiều khả năng nằm trong; tính bằng *bootstrap*: rút lại mẫu nhiều lần từ chính dữ liệu, xem
kết quả dao động bao nhiêu). L11 đi sâu.

**d) Đổi định nghĩa giữa chừng.** Cùng tên, khác đại lượng → so sánh vô nghĩa. Đây không phải lỗi hiếm — xem mục 10.

**e) Đẩy số bằng cách chọn việc.** Nhận toàn việc dễ → a tăng, b giảm, c giảm. Đối trọng ở đây không nằm trong bốn số mà ở **sổ việc**:
việc do chủ đặt, không do thợ chọn; và bộ việc chuẩn cố định khi so hệ (L11).

**f) Giờ đồng hồ khác nhau.** Một tuần được tính theo tuần ISO (thứ Hai → Chủ nhật, theo giờ máy). Hai máy ở hai múi giờ ghi cùng sự kiện
vào hai tuần khác nhau. Nhật ký nên ghi giờ có múi giờ (ISO 8601 có `+07:00`).

---

## 7. Vòng phản hồi — số dẫn tới quyết định nào

Một số đo không có quyết định đi kèm là trang trí. Quyết định cho từng số được viết **trước** khi nhìn số:

| Tình huống | Đọc ra | Quyết định |
|---|---|---|
| **c cao** (nhiều lượt trượt) | đọc lý do trượt (nhật ký) | lý do lặp lại giống nhau → tiêu chí mơ hồ hoặc thiếu tri thức → sửa tiêu chí / thêm vào gói mảng (L10); lý do đa dạng → việc quá to → chia nhỏ |
| **d cao** (nhiều token không ra việc) | phần lớn là lượt trượt hay người chấm? | lượt trượt → như c cao; người chấm → bớt tiêu chí `review:` thay bằng test máy |
| **b tăng** | việc nào kéo trung vị | việc to bất thường → chia nhỏ; mọi việc đều tăng → model/lời giao đổi gì đó (L11) |
| **a giảm** | sổ việc có đủ việc `todo` không? có việc kẹt `review` chờ chủ không? | hết việc → chủ thêm việc; kẹt `bi:` → chủ duyệt, và xem `bi:` nào biến được thành tiêu chí máy |
| **ngưỡng trần** (ví dụ d > 0,2 hai tuần liền) | — | **cắt**, không nới trần (luật định trước, không bàn lại khi đã thấy số) |

**Trần định trước** là chống một bẫy tâm lý: thấy số xấu rồi mới bàn có nên nới không, thì gần như luôn nới.

**Báo cáo là một dòng mỗi tuần.** Không biểu đồ, không bảng điều khiển: `2026-W51  a=… · b=… (n/m việc có token) · c=… (trượt/chấm) · d=…
(tổng token, $)`. Đọc mất 10 giây, có đủ mẫu số để biết tin bao nhiêu.

---

## 8. Năm cách đo — so sánh

| Cách | Ưu | Nhược | Điểm gãy |
|---|---|---|---|
| **A. Không đo, cảm giác** | rẻ | không biết hệ mới tốt hơn không | lần đầu phải quyết bỏ/giữ |
| **B. Bảng điều khiển nhiều số** (mục 1) | thấy nhiều | không trả lời câu hỏi; vanity; Goodhart | khi cần ra một quyết định |
| **C. Khảo sát người dùng / chủ** | đo được gu, hài lòng | chậm, chủ quan, tốn thời gian người | tần suất cao |
| **D. AI tự chấm điểm phiên** | rẻ hơn người | AI đánh giá AI, không neo vào kết quả | khi điểm thành mục tiêu |
| **E. Ít số đo kết quả, đọc từ sổ, có đối trọng, có trần** (hệ đích) | 0 token, khó chơi, gắn quyết định | không đo được gu (đã có `bi:` lo) | khi định nghĩa trôi (mục 6d) |

---

## 9. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 game, vài việc/tuần | mẫu nhỏ | số dao động mạnh tuần này sang tuần khác | đọc xu hướng 4 tuần, không phản ứng một tuần |
| **Vừa** — vài game | gộp số các game | trung vị chung che game đắt | in theo game + chung; việc có tiền tố game |
| **Lớn** — nhiều nhóm | nhóm so nhau | **Goodhart ở cấp tổ chức**: nhóm tối ưu số để đẹp báo cáo | số chỉ dùng để quyết về **hệ** (model, lời giao, harness), không dùng để chấm **người** hay nhóm |

---

## 10. Bốn nền tảng

| | Đo trên nền tảng này |
|---|---|
| **macOS / Linux / Windows** | cùng bộ đo (đọc file JSON); lưu ý múi giờ và mã hoá file (UTF-8 — Windows cũ mặc định mã khác, đọc sổ phải chỉ rõ `encoding="utf-8"`) |
| **iOS / Android** | bốn số đo **hệ làm game**, không đo game. Game trên điện thoại có số riêng (giữ chân người chơi ngày 1/7/30, doanh thu…) — đó là đo **sản phẩm**, ở chỗ khác. Hai loại đo không trộn: a tăng không có nghĩa game hay hơn |

---

## 11. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hai bộ đo, cùng tên bốn số:**

| | `Seriously/tools/w1/w1_measure.py` (hệ cũ, W1a) | `sanne-core/core.py` `measure` / `report` (lõi) |
|---|---|---|
| Nguồn | `tasks.jsonl`, `agent-runs.jsonl` của công ty agent + sổ nhận PJ | `~/.sanne-core/<game>/runs.jsonl` |
| a | dòng `accepted` của PJ + sổ nhận PJ | sự kiện `merge` |
| b | token trung vị / việc DONE (nối theo mã việc) | như vậy, gồm cả token người chấm |
| c | số `rejected` ÷ số việc có mặt trong tuần | lượt chấm trượt ÷ lượt chấm |
| **d** | **token các phòng harness ÷ tổng** — "harness tốn bao nhiêu phần" | **token không ra việc ÷ tổng** — "bao nhiêu phần là lãng phí" |

**Lỗi thật tìm thấy khi viết bài này (12-16):** docstring của `measure` trong lõi ghi "cùng nghĩa `w1_measure.py`" — đúng cho a/b, gần đúng
cho c, **sai cho d**. Hệ cũ có phòng harness tiêu token; lõi không có phòng nào, nên d phải đổi nghĩa. Kế hoạch `14-plan-trien-khai.md` bước
9 muốn "so a/b/c/d W52+ với W48–W51" — với d thì đó là so hai đại lượng (mục 6d). Đã sửa docstring (`sanne-core` `9944fc4`); phép so d phải
ghi rõ hai định nghĩa, hoặc tính lại d hệ cũ theo nghĩa mới (token lượt bị `rejected` ÷ tổng) trước khi so.

**Số thật lúc viết** (`python3 tools/w1/w1_measure.py`, 12-16):

```
2026-W48  a=0 · b=73105 (56/137 việc có token) · c=0.39 (128/328) · d=0.486 (phủ 49% token)
2026-W49  a=0 · b=102301 (97/127)              · c=0.327 (120/367) · d=0.442 (phủ 86%)
2026-W50  a=3 · b=91349 (40/57)                · c=0.325 (80/246)  · d=0.041 (phủ 96%)
2026-W51  a=0 · b=không đo (2 việc, 0 khớp)    · c=0.412 (7/17)    · d=0.919 (phủ 91%)
```

Đọc theo bài:
- **a gần 0** mọi tuần dù hàng trăm việc DONE: vì a chỉ đếm việc **PJ được nhận** vào sổ máy đọc; sổ đó mới có từ 12-15 (3 dòng điền
  ngược). DONE của công ty agent cũ là *hoạt động* (phiếu đóng), không phải *kết quả*.
- **c ~0,33–0,41**: một phần ba lượt bị trả lại — cao; theo mục 7 thì phải đọc lý do trả.
- **d W51 = 0,919** > trần 0,2: tuần dựng W0 và lõi, gần như toàn bộ token là việc harness. Quyết định định trước trong plan: "tuần sau phải
  tụt, không thì cắt".
- **b "không đo"** ở W51 thay vì in 0 — mục 6a.

---

## 12. Bài tập (5 phút, không cần máy)

1. Tuần này a=12, tuần trước a=6. c tuần này 0,05, tuần trước 0,30. Nghi ngờ gì trước khi vui?
2. Muốn giảm d nhanh nhất: bỏ hết tiêu chí `review:`. Chuyện gì xảy ra với a, c, và chất lượng?
3. Một việc tốn 3 triệu token rồi bị chặn sau 3 lần trượt. Nó hiện ở số nào?
4. Đề xuất thêm số thứ năm: "số file sửa mỗi việc". Giữ hay bỏ? Theo tính chất nào ở mục 5?
5. Bộ đo in `d=0.5 (phủ 30% token)`. Bạn kết luận được gì?

---

## Tóm tắt một dòng

**Bốn số — a việc được nhận, b token trung vị mỗi việc, c tỉ lệ lượt chấm trượt, d tỉ lệ token không ra việc — đo kết quả không đo hoạt
động, đọc từ sổ với 0 token, có đối trọng nhau, in "không đo" khi thiếu dữ liệu, mỗi số có quyết định và trần viết trước; đổi định nghĩa
thì không so số cũ với số mới.**

**Giờ bạn biết thêm:** outcome/output/activity, vanity metric, counter-metric, DORA, trung vị vs trung bình, độ phủ, khoảng tin cậy và
bootstrap, trôi định nghĩa, trần định trước, đo hệ khác đo sản phẩm.

**Bài sau (L10):** Tri thức — gói mảng thay phòng ban; AI tự tìm khi cần; và câu hỏi của chủ: vì sao không dựng graph, embedding, RAG,
bộ nhớ — khi nào chúng đáng, khi nào chỉ là trang trí.

---

<details><summary>Đáp án bài tập</summary>

1. c giảm mạnh cùng lúc a tăng gấp đôi: tiêu chí có bị nới không? việc có dễ hơn không (mục 6e)? test ẩn có bị đổi mà không niêm phong lại
   (L07 bước 0 sẽ chặn — nếu có niêm phong)? Mẫu có đủ không?
2. d giảm (mất token người chấm), c có thể giảm (ít tiêu chí để trượt), a có thể tăng — và **chất lượng giảm** vì thứ AI chấm từng bắt giờ
   lọt. Đây là lý do d có đối trọng c và lý do quyết định "bớt `review:`" phải đi kèm "thay bằng test máy".
3. Không ở a (không gộp), không ở b (b chỉ tính việc xong) — **ở d** (3 lượt trượt) và c (3 lượt trượt).
4. Bỏ — không gắn quyết định nào (sửa 1 file hay 20 file không nói việc tốt hay xấu), và chơi được (gộp file / tách file).
5. Chỉ biết về 30% token được ghi sổ; 70% còn lại không thấy. Không kết luận về cả hệ; việc đầu tiên là tăng độ phủ.

</details>

## Thuật ngữ

- **Outcome / output / activity** — kết quả / sản phẩm / hoạt động.
- **Vanity metric** — số đẹp nhưng không dẫn tới quyết định.
- **Counter-metric** — số đối trọng, không được tệ đi khi đẩy số chính.
- **Trung vị** — giá trị ở giữa khi xếp thứ tự; không bị một giá trị lạ kéo.
- **Độ phủ** — phần dữ liệu thật sự được ghi sổ.
- **Khoảng tin cậy / bootstrap** — dải giá trị có khả năng đúng; tính bằng rút lại mẫu nhiều lần.
- **Trần định trước** — ngưỡng cắt viết trước khi thấy số.
