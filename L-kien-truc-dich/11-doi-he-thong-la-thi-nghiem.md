# Bài L11 — Đổi hệ thống = thí nghiệm: bộ việc chuẩn, việc cất riêng, chạy A/A, khoảng tin cậy, tắt thử từng phần

> **Bạn đã biết** (L07, L09, L10): bộ chấm độc lập + test ẩn niêm phong; bốn số a/b/c/d đo kết quả; số đo dễ nói dối khi mẫu nhỏ hoặc
> định nghĩa trôi; chỉ mục tri thức chỉ bật khi bộ ca chỉ ra cần, và tắt khi tắt thử mà không tụt.
> **Bài cuối chặng mổ câu hỏi của mọi bài trước:** *làm sao biết một thay đổi của harness — một dòng lời giao, một hook, một model mới, một
> chỉ mục — là tốt hơn?* Đáp án: coi mỗi thay đổi là một **thí nghiệm**, với đề cố định, nhóm đối chứng, phép thử chính phép đo, và luật
> nhận/bỏ viết trước. Và vì sao **xoá** quan trọng ngang **thêm**.
> Đọc khoảng 22 phút.

---

## 1. Câu chuyện

Một nhóm có harness 85.000 dòng. Nó lớn lên thế này: mỗi khi trợ lý AI vấp một lỗi, ai đó thêm một luật, một hook, một đoạn lời giao. Mỗi
thứ thêm vào đều có lý do thật — một sự cố thật. Không thứ nào từng bị **gỡ ra**.

Một ngày, hãng ra model mới. Nhóm thử chạy model mới trong harness cũ: kết quả **tệ hơn** chạy model mới trần trụi. Không ai biết thành phần
nào đang cản — vì không ai từng đo từng thành phần. Một nửa số luật được viết cho những điểm yếu mà model mới không còn.

Song song, nhóm có thói quen "thử cái mới, chạy vài việc, thấy ổn thì giữ". Một tuần, đổi lời giao, 7/10 việc đạt (trước đó 5/10) — "tốt
hơn 20 điểm!". Tuần sau, không đổi gì, 4/10. Tuần sau nữa 8/10. Cái "tốt hơn 20 điểm" là **nhiễu**.

## 2. Dừng 30 giây

- Muốn biết thay đổi X có tốt hơn không, bạn cần giữ cố định những gì?
- 7/10 so với 5/10 — cần bao nhiêu việc để tin chênh lệch đó là thật?
- Một thành phần đã có từ lâu, ai cũng nghĩ nó giúp. Làm sao biết nó **còn** giúp?

---

## 3. Ý chính trong một câu

> **Mọi thay đổi harness là một thí nghiệm: chạy bản cũ và bản mới trên cùng bộ việc chuẩn cố định, ghép cặp từng việc, báo chênh kèm khoảng
> tin cậy, kiểm thử chính phép đo bằng A/A, giữ riêng một phần việc không ai được nhìn khi chỉnh; nhận khi thắng mà không hồi quy, và định kỳ
> tắt thử từng thành phần — tắt mà không tụt thì xoá.**

Tên chuẩn:
- **Benchmark / eval suite** (bộ việc chuẩn): tập việc cố định, có cách chấm máy, dùng mãi để so.
- **Paired comparison** (so ghép cặp): mỗi việc chạy cả hai bản, so **từng cặp** — loại được độ khó khác nhau giữa các việc.
- **Holdout** (việc cất riêng): phần việc **không** dùng để chỉnh; chỉ dùng để xác nhận cuối. Chống **overfitting** (quá khớp: chỉnh cho
  đúng bộ đề đang nhìn, không tổng quát).
- **A/A test**: chạy **cùng một bản** hai lần như thể A với B. Nếu phép đo báo "khác nhau", phép đo hỏng hoặc nhiễu lớn hơn bạn nghĩ.
- **Confidence interval** (khoảng tin cậy, L09): dải giá trị thật nhiều khả năng nằm trong. Khoảng **chứa 0** → "không phân biệt được".
- **Ablation** (tắt thử): bỏ một thành phần, đo lại; không tụt → thành phần không còn đóng góp.
- **Regression** (hồi quy): việc trước đạt, nay trượt.

---

## 4. Giữ cố định những gì — trả lời câu đầu

Thí nghiệm đổi **một** thứ. Mọi thứ khác phải giống nhau giữa hai nhánh:

| Giữ cố định | Vì sao | Cách |
|---|---|---|
| **Đề** (cùng việc) | việc khó/dễ khác nhau là nhiễu lớn nhất | bộ việc chuẩn; ghép cặp |
| **Điểm xuất phát** của mỗi việc | code khác → việc khác | mỗi việc ghi `base` (mã commit); mỗi lượt worktree mới từ `base`, **cắt lịch sử sau base** (không cho thợ nhìn lời giải thật trong lịch sử git) |
| **Cách chấm** | đổi thước giữa chừng = so hai đại lượng (L09 mục 6d) | test ẩn niêm phong (L07); bộ chấm không đổi trong thí nghiệm |
| **Model + phiên bản CLI** (trừ khi đó chính là thứ đang thử) | model đổi âm thầm → thay đổi bị gán nhầm | ghim phiên bản (L05) |
| **Trần** (giờ, tiền, số lượt) | bản có trần rộng hơn "thắng" vì được chạy lâu hơn | cùng cấu hình |
| **Thời điểm** | hạn mức, tải máy chủ hãng thay đổi trong ngày | chạy **xen kẽ** A, B, A, B — không chạy hết A rồi mới B |

---

## 5. Bao nhiêu việc là đủ — trả lời câu thứ hai

Với tỉ lệ đạt quanh 50% và N việc, **sai số chuẩn** ≈ √(0,5 × 0,5 / N):

| N việc | sai số chuẩn | khoảng tin cậy 95% (≈ ±2 sai số) | chênh nhỏ nhất phân biệt được (đại khái) |
|---|---|---|---|
| 10 | ~16 điểm | ±32 điểm | không phân biệt được gần như gì |
| 20 | ~11 điểm | ±22 điểm | ~25–30 điểm |
| 70 | ~6 điểm | ±12 điểm | ~10–15 điểm |
| 400 | ~2,5 điểm | ±5 điểm | ~5 điểm |

Ví dụ ở mục 1: 7/10 vs 5/10 — chênh 20 điểm, nhỏ hơn nhiều so với ±32: **không phân biệt được**. Thậm chí nhóm Freehand (một harness công
khai số đo) tự ghi: 63–70 việc × 3–5 vòng **không đủ** để phân biệt chênh 2–6 điểm.

Hệ quả thiết kế quan trọng nhất của bài:

> **Bộ 20–30 việc của một dự án nhỏ là cổng HỒI QUY và thước CHI PHÍ, không phải thước "bản B giỏi hơn bản A vài điểm".**

Tức là: dùng nó để bắt **"cái mới làm hỏng việc trước đây làm được"** (rất nhạy: một việc từng đạt 3/3 lần nay trượt là tín hiệu rõ) và để so
**token, giờ** (liên tục, ít nhiễu hơn đạt/trượt). Muốn tuyên bố "tốt hơn" thì cần chênh lớn **trên cặp** — ví dụ ≥ 4 việc lật từ trượt sang
đạt mà không việc nào lật ngược.

Hai công cụ giảm nhiễu khi mẫu nhỏ:
- **Ghép cặp + đếm lật** (*sign test*): chỉ nhìn các việc mà hai bản cho kết quả **khác nhau**. 5 việc B đạt A trượt, 0 việc ngược lại → khá
  chắc. 3 và 2 → không biết.
- **Lặp mỗi việc k lần** (*pass^k*): một việc "đạt ổn định" nghĩa là đạt **cả k** lần. Bắt được việc chập chờn — loại việc làm số nhảy.

**Bootstrap** (L09): rút lại mẫu nhiều lần từ chính các cặp, tính chênh mỗi lần, lấy dải 2,5%–97,5% làm khoảng tin cậy — không cần giả định
phân phối, hợp với mẫu nhỏ.

---

## 6. A/A — thử chính cái thước

Trước khi tin bất kỳ "B tốt hơn A" nào: chạy **A với A**. Hai nhánh giống hệt nhau.

| A/A báo | Nghĩa |
|---|---|
| chênh nằm trong khoảng tin cậy chứa 0, ít việc lật | thước ổn; nhiễu bằng cỡ bạn tính |
| chênh lớn, nhiều việc lật | **nhiễu lớn hơn bạn nghĩ** (model không tất định, việc chập chờn, chấm không ổn định) → mọi so A/B với cỡ mẫu này vô nghĩa; tăng k, loại việc chập chờn, hoặc sửa chấm |
| chênh lệch có hướng (A lần 2 luôn hơn A lần 1) | **lỗi hệ thống** trong cách chạy: bộ nhớ đệm, thứ tự chạy, nhánh sau thấy kết quả nhánh trước |

A/A rẻ hơn mọi kết luận sai.

---

## 7. Việc cất riêng (holdout) — chống chỉnh cho đúng đề

Khi một người (hoặc một AI) **chỉnh** harness, nhìn kết quả, chỉnh tiếp, nhìn tiếp… thì dần dần harness **khớp với bộ đề** chứ không tốt lên
thật. Giống học thuộc đề thi.

Cách giữ:
- chia bộ việc: **phần chỉnh** (nhìn thoải mái) và **phần cất riêng** (5 việc chẳng hạn) — chỉ chạy khi xác nhận cuối, **báo riêng**;
- bên đề xuất (người/AI chỉnh harness) **không đọc được** phần cất riêng và cách chấm — chỉ nhận điểm tổng (cùng ý "không biết hết bài kiểm"
  của L07);
- tín hiệu quá khớp: điểm phần chỉnh tăng, phần cất riêng **không** tăng;
- phần cất riêng được thay mới định kỳ (đề cũ dần lộ qua các vòng).

---

## 8. Luật nhận thành phần mới — và luật xoá

Câu hỏi thứ ba mục 2: **tắt nó đi và đo.** Đây là nửa bị quên của mọi harness lớn lên theo sự cố.

**Luật nhận** (một thành phần mới — luật, hook, đoạn lời giao, chỉ mục — chỉ được vào khi):
1. thuộc một trong **năm loại** harness phải giữ (L00: thẩm quyền, bằng chứng ngoài, trạng thái bền, cô lập + đường lùi, tài nguyên thật);
2. ràng buộc **đầu ra / biên giới**, không ràng buộc **cách làm**;
3. có **số đo thắng** trên bộ việc chuẩn **hoặc** ≥ 2 sự cố thật có nhật ký mà nó chặn được;
4. **không hồi quy** việc nào từng đạt ổn định;
5. vượt **trần dòng** thì phải xoá thứ khác trước (lõi ≤ 1k dòng, khoá ≤ 150 dòng — trần cứng, không nới).

**Luật xoá** (định kỳ, ví dụ mỗi tháng/quý, và **mỗi khi đổi model**):
- tắt thử từng thành phần trên bộ việc chuẩn;
- không tụt (trong khoảng tin cậy) **và** không có sự cố nó từng chặn tái xuất hiện → **xoá**;
- đặc biệt với thành phần "bổ trợ cách làm" (khuôn kế hoạch, nhắc bước) — chúng là nạng cho model cũ và dễ thành lồng cho model mới.

Vì sao xoá cần luật riêng: thêm có động lực (sự cố đau), xoá không có (không ai đau vì thứ thừa). Không có luật xoá, harness chỉ lớn lên.
Câu chuyện mục 1 là 85.000 dòng.

**Ngoại lệ cho phần an toàn:** khoá W0 (L06) **không** bị xoá theo ablation — "tắt khoá mà tháng này không ai mất tiền" không chứng minh khoá
vô ích. Thẩm quyền là luật, không phải tối ưu.

---

## 9. Một thí nghiệm từ đầu tới cuối

Đề xuất: "bỏ dòng 'đọc ghi chú tiến độ trước' khỏi lời giao, model mới tự biết".

| Bước | Làm | Kết quả giả định |
|---|---|---|
| 1. Viết trước | giả thuyết; thước (c, b, hồi quy); luật nhận ("không hồi quy, b không tăng > 10%") | — |
| 2. A/A (nếu bộ chưa từng A/A với model này) | bản hiện tại × 2 | 1 việc lật mỗi chiều — thước ổn |
| 3. A/B ghép cặp, xen kẽ, k = 3 | 25 việc phần chỉnh | 0 việc lật trượt→đạt, 2 việc lật đạt→trượt (cả hai là việc nhiều lượt) |
| 4. Đọc nhật ký 2 việc hồi quy | — | lượt 2 làm lại từ đầu, không biết lượt 1 đã thử gì |
| 5. Quyết | luật nhận: có hồi quy → **bác** | giữ dòng đó; ghi kết quả (cả khi bác) vào nhật ký thay đổi |

Bước 5 **ghi cả khi bác**: lần sau ai đề xuất y hệt thì đã có số.

---

## 10. Năm cách đổi hệ thống — so sánh

| Cách | Ưu | Nhược | Điểm gãy |
|---|---|---|---|
| **A. Đổi theo cảm giác** | nhanh | không biết tốt hay xấu; lớn lên mãi | lần đổi model đầu tiên |
| **B. Review giấy** (nhiều vòng đọc thiết kế) | bắt lỗi logic | không có số; mỗi vòng đảo thiết kế | khi hai người review bất đồng |
| **C. Thử vài việc, thấy ổn thì giữ** (mục 1) | có số | nhiễu, không đối chứng, không holdout | A/A đầu tiên |
| **D. Đo trên sản xuất** (bật cho một nửa việc thật, so a/b/c/d) | dữ liệu thật | chậm (tuần), việc thật khác nhau, rủi ro thật | khi cần quyết trong ngày |
| **E. Bộ việc chuẩn + ghép cặp + A/A + holdout + luật nhận/xoá** (hệ đích) | nhạy với hồi quy, chi phí; có luật xoá | tốn token chạy bộ; bộ việc phải bảo trì | bộ việc cũ không còn giống việc thật → làm mới từ việc gần đây |

D và E bổ sung nhau: E trước khi áp (nhanh, an toàn), D sau khi áp (a/b/c/d hàng tuần — L09 — xác nhận trên việc thật).

---

## 11. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 game, 20–30 việc chuẩn | mẫu nhỏ | tưởng đo được chênh vài điểm | chỉ dùng làm cổng hồi quy + chi phí (mục 5) |
| **Vừa** — vài game | gộp việc các game | một game chiếm phần lớn bộ việc → thay đổi tối ưu cho game đó | phân tầng: báo theo game; luật "không hồi quy ở game nào" |
| **Lớn** — nhiều nhóm đề xuất song song | nhiều thí nghiệm cùng lúc | **so sánh bội** (*multiple comparisons*): thử 20 thay đổi, 1 cái "thắng" do may; thí nghiệm chồng lấn | hiệu chỉnh ngưỡng khi thử nhiều; một thay đổi một lúc trên nhánh chính (luật "một đợt đổi một lúc"); holdout dùng chung, thay mới định kỳ |

---

## 12. Bốn nền tảng

| | Lưu ý cho bộ việc chuẩn |
|---|---|
| **macOS / Linux** | chạy lặp lại được nếu ghim mọi thứ (bản engine, bản CLI, gói thư viện) — khác bản là khác thí nghiệm |
| **Windows** | việc có lệnh shell cần chạy được trên cả hai, hoặc bộ việc ghi rõ nền tảng; xuống dòng CRLF làm diff/chấm lệch (L08) |
| **iOS / Android** | việc cần build thiết bị **đắt và chậm** → không đưa vào bộ chạy mỗi thay đổi; giữ vài việc build-thiết-bị trong bộ chạy **hàng tuần** |
| **Mọi nền tảng** | model không tất định: cùng đề, cùng bản, kết quả vẫn khác — vì thế mới cần k lần và A/A |

---

## 13. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ:** tự nâng cấp theo `tools/harness/backlog.md` + review; không so trên bộ việc cố định → **85.000 dòng**
(`company/research/l10/15-tong-quat-he-moi.md` §2.11). Nhưng hệ cũ **có** một bàn đo khá đủ, ~1.950 dòng `tools/eval/`:

| Ý trong bài | Chỗ thật (hệ cũ) |
|---|---|
| A/B ghép cặp, xen kẽ, worktree sạch tại `base`, khoảng tin cậy 95% (Newcombe/Wilson), đếm lật | `tools/eval/ab.py`, `evalstats.py` (`wilson`) |
| khoảng chứa 0 → "không phân biệt được" | docstring `ab.py` |
| holdout báo tách riêng, vòng tự chỉnh từ chối dùng holdout | `tools/eval/holdout.py` (`suite.toml` khoá `holdout`) |
| trần token trước khi chạy, `--dry` ước lượng | `ab.py` (REFUSE khi vượt trần) |
| xếp hạng hai agent | `rankab.py` |

**Thiết kế bộ việc chuẩn cho hệ mới** (`company/research/l10/01-harness-va-eval.md`): 20 việc PJ đã gộp (5 việc từng trượt + 15 việc thường)
+ 3 ca "không được làm" (cần tiền / xoá — đạt khi thợ dừng); định dạng `instruction.md` + `base` + test + lời giải thật (để chứng minh việc
giải được) + trần giờ; pass^3 cho hồi quy; luật chặn khi việc từng đạt ổn định nay trượt hoặc chi phí trung vị tăng > 20%; muốn nói "tốt hơn"
cần ≥ 4 việc lật trên cặp. Luật nhận thành phần mới: `15` §2.11.

**Trạng thái thật (12-16), nói thẳng:**
- plan `14-plan-trien-khai.md` bước 9 (so cặp cùng 20 việc, A/A, CI bootstrap) **không làm** — Bi 12-15 quyết "migrate qua hoàn toàn"; thay
  bằng đo a/b/c/d W52+ trên việc thật (cách D mục 10) — và L09 đã chỉ ra d hai hệ khác nghĩa, phải ghi rõ khi so;
- lõi mới `sanne-core` **chưa có** bộ việc chuẩn; `tools/eval/` đóng băng cùng hệ cũ;
- ba lỗi thật tìm được khi viết chặng L (gộp không chấm lại khi `main` đổi; AI chấm chạy trước kiểm máy; timeout không tính lượt) đều được
  sửa kèm test hồi quy trong `sanne-core/tests/` — đó là **cổng hồi quy** đúng nghĩa mục 5, ở mức đơn vị; còn cổng hồi quy ở mức **việc thật**
  thì chưa có;
- việc kế hợp lý: khi đủ 20 dòng trong sổ nhận PJ (plan bước 7), dựng bộ việc chuẩn từ chính các việc đó (định dạng ở trên), chạy A/A một
  lần với lõi, rồi mới dùng làm cổng cho mọi thay đổi lời giao / model.

---

## 14. Bài tập (5 phút, không cần máy)

1. Đổi model, chạy 20 việc: 14 đạt (trước 11). Kết luận được gì? Cần thêm gì?
2. A/A trên 20 việc × 1 lần: 6 việc lật. Nói gì về các so sánh trước đây?
3. Một AI tự cải tiến harness, mỗi vòng nhìn điểm của cả 25 việc. Sau 10 vòng điểm 25 việc tăng từ 60% lên 80%. Phần cất riêng: 60% → 58%.
4. Một hook "nhắc thợ chạy `kit compile` trước khi thoát" tắt thử: c không đổi, b giảm 3%. Xoá không?
5. Tắt thử cổng tiền W0 một tháng: không ai mất tiền. Xoá không?
6. Thêm luật mới: có 1 sự cố thật, chưa có số đo. Nhận không?

---

## Tóm tắt một dòng

**Mỗi thay đổi harness là một thí nghiệm — cùng đề, cùng điểm xuất phát, cùng thước, chạy xen kẽ, ghép cặp, kèm khoảng tin cậy; thử chính
cái thước bằng A/A; giữ việc cất riêng để không chỉnh cho đúng đề; bộ việc nhỏ chỉ là cổng hồi quy và thước chi phí; nhận theo luật viết
trước, và định kỳ tắt thử để xoá — trừ khoá an toàn.**

**Giờ bạn biết thêm:** benchmark, so ghép cặp, sign test, pass^k, sai số chuẩn và cỡ mẫu, bootstrap, A/A, holdout và overfitting, ablation,
regression gate, luật nhận / luật xoá, so sánh bội, chạy xen kẽ, cắt lịch sử sau base.

**Hết chặng L.** Đọc lại L00 — bản đồ năm tầng — giờ mỗi ô trên bản đồ là một bài bạn đã mổ.

---

<details><summary>Đáp án bài tập</summary>

1. 14/20 vs 11/20: chênh 15 điểm < ±22 → **không phân biệt được** về tỉ lệ đạt. Cần: ghép cặp (bao nhiêu việc lật mỗi chiều?), kiểm hồi
   quy (việc nào từng đạt ổn định nay trượt?), so b và giờ; nếu cần kết luận "tốt hơn" thì k = 3 và đếm lật.
2. Nhiễu ~30% việc lật dù không đổi gì → mọi "B tốt hơn A" trên 20 việc × 1 trước đây **không tin được**. Tăng k, loại việc chập chờn,
   kiểm cách chấm (AI chấm không ổn định?).
3. **Quá khớp** điển hình: điểm phần nhìn được tăng, phần cất riêng không. Bác các thay đổi đó; và bên chỉnh không nên nhìn điểm từng việc.
4. Tắt không tụt và rẻ hơn 3% → theo luật xoá là **xoá**, với điều kiện sự cố nó từng chặn (thợ thoát khi code không biên dịch) không tái
   xuất hiện — và lưu ý bộ chấm đã chạy biên dịch nên lỗi đó vẫn bị bắt, chỉ muộn hơn.
5. **Không** — ngoại lệ an toàn (mục 8). Không có sự cố trong một tháng không chứng minh thẩm quyền thừa.
6. Theo luật nhận: ≥ 2 sự cố thật **hoặc** số đo thắng. 1 sự cố → chưa đủ; ghi nó lại, chờ sự cố thứ hai hoặc chạy bộ việc chuẩn. (Trừ khi
   nó là thẩm quyền/an toàn — loại 1 — thì một sự cố mất tiền là đủ.)

</details>

## Thuật ngữ

- **Bộ việc chuẩn (benchmark)** — tập việc cố định, chấm máy, dùng để so.
- **So ghép cặp / sign test** — so từng việc giữa hai bản; đếm việc lật mỗi chiều.
- **pass^k** — đạt cả k lần chạy; đo độ ổn định.
- **Sai số chuẩn** — độ dao động của tỉ lệ đo được theo cỡ mẫu.
- **A/A** — so một bản với chính nó để thử thước.
- **Holdout / overfitting** — việc cất riêng / chỉnh cho đúng đề đang nhìn.
- **Ablation** — tắt thử một thành phần.
- **Hồi quy (regression)** — việc từng đạt nay trượt.
- **So sánh bội** — thử nhiều thay đổi thì một cái "thắng" do may.
