# Bài L00 — Bản đồ: 5 tầng, một việc đi từ đầu tới cuối, và vì sao hệ cũ phình to

> **Bạn đã biết** (chặng A, D03): agent là một model AI chạy vòng lặp "đọc → nghĩ → gọi công cụ → đọc kết quả"; mỗi chữ trong ngữ cảnh
> tốn tiền ở *mọi* lượt gọi; hook là đoạn mã chạy ở một điểm của vòng lặp, có thể nhắc hoặc chặn; luật nên đặt ở điểm sớm nhất mà nó
> có thể kiểm được.
> **Bài này trả lời câu Bi hỏi 12-15:** "ghi tổng quát hệ thống mình sẽ migrate qua, input đầu vào qua cái gì xử lý, tại sao như vậy, đi
> từng cái một". L00 là bản đồ: chưa đi sâu tầng nào, nhưng sau bài này bạn biết mỗi tầng nhận gì, trả gì, và vì sao có nó. L01→L11 mỗi
> bài mổ một tầng.
> Đọc khoảng 20 phút.

---

## 1. Câu chuyện

Một nhóm làm game nhỏ có một người chủ và vài trợ lý AI. Chủ nói: *"làm cái biển hiệu góc phố, đèn neon"*.

**Cách thứ nhất — công ty giả lập.** Nhóm đã dựng một "công ty" gồm 18 phòng ban, mỗi phòng là một trợ lý AI có hộp thư riêng. Câu nói
của chủ thành một phiếu gửi tới phòng Điều phối. Điều phối chuyển cho phòng Mỹ thuật. Mỹ thuật làm xong mô hình, gửi phiếu sang phòng
Lập trình để gắn vào cảnh. Lập trình gửi sang phòng Kiểm thử. Kiểm thử đọc phiếu, thấy thiếu ảnh chụp, **trả lại**. Mỹ thuật chụp ảnh, gửi
lại. Kiểm thử nhận, chuyển phòng Thiết kế duyệt cảm giác. Thiết kế đang bận việc khác, phiếu nằm 2 ngày.

Ba ngày sau biển hiệu vẫn chưa vào game. Mỗi phòng làm đúng phần mình. Phần lớn tiền AI đốt vào việc **đọc phiếu, viết phiếu, chuyển
phiếu**, không phải dựng biển hiệu.

**Cách thứ hai — một dây chuyền.** Câu nói thành **một dòng trong một cuốn sổ**, có sẵn câu "thế nào là xong" viết bằng lệnh máy chạy
được. Một chương trình nhỏ, không có AI, mỗi 5 phút liếc sổ, thấy dòng mới → mở một bản sao riêng của dự án → gọi **một** trợ lý AI làm
trọn việc. Xong, một **bộ chấm** khác chạy bài kiểm. Đạt → gộp vào game, ghi sổ. Trượt → trả về chính trợ lý đó kèm lý do.

Cả hai cách đều có AI làm việc. Khác nhau ở **thứ bao quanh AI**. Thứ bao quanh đó gọi là **harness** (bộ yên cương), và bài này vẽ
bản đồ của nó.

## 2. Dừng 30 giây

- Liệt kê những việc trong câu chuyện mà **chính trợ lý AI không thể tự làm cho mình**, dù nó thông minh tới đâu. (Gợi ý: nghĩ về tiền,
  về chuyện tự chấm bài, về lúc máy tắt.)
- Ở cách thứ nhất, đếm số lần một thông tin được **viết ra rồi đọc lại** giữa hai AI. Mỗi lần đó tốn gì, và có thể sai ở đâu?
- Đoán: nếu model AI giỏi gấp đôi vào năm sau, phần nào của cách thứ nhất trở nên **thừa**? Phần nào của cách thứ hai vẫn **cần**?

---

## 3. Ý chính trong một câu

> **Harness chỉ giữ những thứ mà một model giỏi gấp đôi vẫn không tự làm được cho chính nó. Mọi thứ khác để model tự quyết.**

Có đúng năm loại việc như vậy. Mỗi loại có một lý do *không phụ thuộc độ thông minh*:

| # | Việc | Vì sao model giỏi mấy cũng không tự làm |
|---|---|---|
| 1 | **Thẩm quyền**: tiêu tiền, xoá dữ liệu, đẩy code lên kho chung | Ai tự cấp quyền cho chính mình thì quyền đó vô nghĩa. Luật nằm trong chỗ model sửa được thì không còn là luật |
| 2 | **Bằng chứng ngoài model**: test, bộ chấm, ảnh so mẫu | Tự chấm bài mình thì lạc quan. Model càng giỏi càng giỏi *làm cho qua bài kiểm* (định luật Goodhart, D03) |
| 3 | **Trạng thái bền**: việc nào đang ở đâu, đã thử gì | Phiên AI kết thúc là quên sạch. Việc chạy qua đêm cần một chỗ nhớ nằm ngoài đầu nó |
| 4 | **Cô lập + đường lùi**: bản sao riêng, ảnh chụp sao lưu | Hai AI sửa cùng file thì phá nhau. Làm hỏng thì phải quay về được — model không hoàn tác được thứ đã ghi đè |
| 5 | **Tài nguyên thật**: hạn mức tài khoản, trần giờ, trần tiền | Model không biết tài khoản còn bao nhiêu lượt, không có đồng hồ treo tường |

Ngoài năm loại này — cách lên kế hoạch, chia bước, đọc tài liệu nào, chọn mức suy nghĩ, khuôn báo cáo, nhắc nhở — là **phán đoán**. Model
mỗi năm phán đoán giỏi hơn; khuôn cứng do người viết thì không giỏi lên. Với model yếu, khuôn là **nạng** (giúp đi). Với model mạnh, cùng
cái khuôn đó thành **lồng** (kìm lại).

Bằng chứng bên ngoài cho câu lọc này:
- Anthropic, *Building effective agents* (2024): "tìm giải pháp đơn giản nhất có thể, chỉ thêm phức tạp khi cần".
- **mini-swe-agent**: harness khoảng 100 dòng, giải hơn 74% bộ bài sửa lỗi phần mềm thật SWE-bench Verified — ngang các hệ phức tạp.
- Nghiên cứu "Freehand" (2026): với model hàng đầu, harness ép quy trình riêng **làm tăng chi phí ~67%**; harness quyết thay model ít nhất
  thắng cả 11 bài đo.
- Google (2025) đo hệ nhiều agent: ở việc **tuần tự** (bước sau cần kết quả bước trước), chia cho nhiều agent làm **tụt 39–70%** so với một
  agent.

---

## 4. Năm tầng — mỗi tầng nhận gì, làm gì, trả gì

Vẽ năm loại việc ở mục 3 thành một chồng tầng. Một việc đi từ trên xuống; kết quả chấm quay ngược lên.

```
┌───────────────────────────────────────────────────────────────┐
│ 1. NGƯỜI CHỦ        đặt mục tiêu · giữ quyền · cấp tài nguyên  │
└──────────────────────────────┬────────────────────────────────┘
                 mục tiêu + "thế nào là xong"
┌──────────────────────────────▼────────────────────────────────┐
│ 2. TRÍ TUỆ (thợ AI) tự nghĩ cách làm và làm                    │◄──┐
└──────────────────────────────┬────────────────────────────────┘   │
                 hành động đề xuất (chạy lệnh X, sửa file Y)          │
┌──────────────────────────────▼────────────────────────────────┐   │ trượt:
│ 3. RANH GIỚI KIỂM SOÁT  cho / hỏi chủ / chặn · giao việc · sổ  │   │ lý do
└──────────────────────────────┬────────────────────────────────┘   │
                 hành động đã được phép                               │
┌──────────────────────────────▼────────────────────────────────┐   │
│ 4. THỰC THI & TÀI NGUYÊN  bản sao riêng · máy · hạn mức        │   │
└──────────────────────────────┬────────────────────────────────┘   │
                 một nhánh code đã làm xong                           │
┌──────────────────────────────▼────────────────────────────────┐   │
│ 5. CHẤM ĐỘC LẬP     chỉ tầng này được nói "đạt"                │───┘
└──────────────────────────────┬────────────────────────────────┘
                 đạt: gộp vào sản phẩm + một dòng sổ nhận → chủ xem số mỗi tuần
```

Đi từng tầng, cùng một khuôn: **vào · ai xử lý · bên trong làm gì · ra · vì sao thiết kế vậy.**

### Tầng 1 — Người chủ

- **Vào:** ý muốn của chủ + số đo tuần trước (tuần qua nhận được bao nhiêu tính năng, tốn bao nhiêu).
- **Ai xử lý:** người, nói chuyện với *một* phiên AI. Đây là **chỗ duy nhất dùng AI để hiểu ý người**.
- **Bên trong:** AI đổi câu nói thành một mục trong sổ, và quan trọng nhất là viết **tiêu chí đạt bằng lệnh máy chạy được** ("lệnh test
  KitSign phải xanh"). Cái không viết được thành lệnh (gu, cảm giác, màu) thì ghi rõ "cần mắt chủ duyệt, so với ảnh mẫu X". Chủ chỉ cần
  đồng ý tiêu chí.
- **Ra:** một dòng mới trong sổ việc.
- **Vì sao:** tiêu chí viết **trước** khi làm thì không ai — kể cả AI làm việc — đổi được sau. Để người làm tự nói "xong chưa" thì AI sẽ
  nói xong khi chưa xong. Quyền (tiền, xoá) ở tầng này vì đó là loại 1: không ai tự cấp cho mình.

### Tầng 2 — Trí tuệ (thợ AI)

- **Vào:** việc + tiêu chí đạt + ghi chú lượt trước để lại (đã thử gì, kẹt ở đâu) + nếu lượt trước trượt thì **lý do trượt**.
- **Ai xử lý:** model mạnh nhất đang có, chạy trong harness *của hãng* (chương trình dòng lệnh chính hãng như Claude Code, Codex), không
  phải harness tự viết.
- **Bên trong:** tự lên kế hoạch, tự tìm tài liệu (đọc file, tìm chữ trong thư mục), tự viết code, tự chạy thử. Hệ thống **không chỉ
  cách**. Tri thức của dự án là file thường; muốn biết gì thì AI tự đi tìm, không ai nhét sẵn vào đầu nó.
- **Ra:** **hành động đề xuất** — "tôi muốn chạy lệnh này", "tôi muốn ghi file kia". Chưa phải hành động thật.
- **Vì sao:** đây là tầng model tự làm tốt nhất và mỗi năm tốt hơn. Mọi dòng code harness đặt ở đây (khuôn kế hoạch, thứ tự bước, nhắc
  nhở) là nợ phải nuôi và sẽ thành lồng.

### Tầng 3 — Ranh giới kiểm soát

Ba bộ phận, cả ba đều **không dùng AI** và **AI không sửa được**:

| Bộ phận | Vào | Làm gì | Ra |
|---|---|---|---|
| **Khoá an toàn** | từng hành động đề xuất | so với luật cố định: tiêu tiền → giữ 72 giờ chờ chủ; xoá dữ liệu → chụp sao lưu trước; đẩy đè kho chính → chặn. Bản thân khoá hỏng → **chặn** (không cho qua) | cho / hỏi chủ / chặn kèm lý do |
| **Controller** (bộ điều khiển) | sổ việc + nhật ký đang chạy + hạn mức | mỗi vài phút so "cái muốn có" với "cái đang có" rồi bù phần thiếu: việc mới → giao; lượt quá trần → dừng; hai việc đụng cùng file → chỉ cho một | lệnh giao việc + một dòng nhật ký |
| **Sổ trạng thái** | chỉ controller và bộ chấm ghi | một file sổ việc (việc nào ở đâu) + một nhật ký chỉ-thêm (đã xảy ra gì) | sự thật duy nhất để mọi bên đọc |

- **Vì sao không dùng AI ở đây:** giao việc là **phép so sánh**, không phải phán đoán. Dùng AI thì vừa tốn token vừa có thể đoán sai, và
  không lặp lại được (cùng đầu vào, AI có thể ra hai quyết định khác nhau). Chương trình thường: cùng đầu vào → cùng quyết định, chết giữa
  chừng thì lần thức sau đọc lại sổ và làm tiếp. Cách này gọi là **vòng reconcile** (vòng đối chiếu) — đúng cách Kubernetes giữ hàng
  nghìn máy chủ chạy (bài L02).
- **Vì sao AI không sửa được:** luật nằm trong chỗ AI ghi được thì không phải luật (loại 1).
- **Vì sao chỉ một đường ghi:** khi nhiều bên cùng ghi trạng thái, chúng giẫm lên nhau — việc bị trả lại, kẹt, làm trùng (bài L01).

### Tầng 4 — Thực thi & tài nguyên

- **Vào:** hành động đã được phép.
- **Ai xử lý:** hệ điều hành, git, engine game — công cụ có sẵn, không tự viết.
- **Bên trong:** mỗi việc chạy trong **một bản sao riêng** của dự án (git worktree: một thư mục làm việc thứ hai trên nhánh riêng); hỏng
  thì xoá thư mục, bản chính không bị đụng. Mỗi lượt có **trần giờ và trần tiền**; quá trần thì dừng. Hết hạn mức tài khoản → chuyển sang
  tài khoản/hãng kế tiếp, và **không tính là việc trượt** (vì lỗi đó không do thợ). Mỗi giờ chụp một ảnh sao lưu, giữ 7 ngày.
- **Ra:** một nhánh code có commit.
- **Vì sao:** loại 4 và 5. Đường lùi rẻ nhất là thứ git có sẵn, nên không phải viết code hoàn tác riêng.

### Tầng 5 — Chấm độc lập

- **Vào:** nhánh code + tiêu chí đạt.
- **Ai xử lý:** một chương trình chấm nằm **ngoài tầm ghi** của thợ.
- **Bên trong:** kiểm **rẻ trước, đắt sau** (D03): niêm phong bộ test ẩn còn nguyên không → có thay đổi chưa commit không → có đụng file
  cấm không → rồi mới chạy lệnh kiểm + **test ẩn** (thợ không được thấy) → nếu tiêu chí cần đánh giá thì gọi một phiên AI **mới tinh,
  không thấy lịch sử của thợ** để chấm → tiêu chí cần mắt chủ thì chờ chủ.
- **Ra:** đạt → gộp vào sản phẩm + một dòng **sổ nhận**. Trượt → lý do (dạng chuẩn) quay về tầng 2.
- **Vì sao:** loại 2. Đây là phần duy nhất mà model mạnh hơn **không thay được** — ngược lại, model càng mạnh càng cần nó.

---

## 5. Một việc đi từ đầu tới cuối

Theo đúng việc "biển hiệu góc phố" qua 12 bước. Mỗi bước một dòng: dữ liệu nào vào, ai xử lý, cái gì ra. Cột cuối là tầng.

| # | Bước | Vào | Ai xử lý | Ra | Tầng |
|---|---|---|---|---|---|
| 1 | Chủ nói việc | câu nói | phiên AI nói chuyện với chủ | mục tiêu + tiêu chí đạt (lệnh máy + "cần mắt") | 1 |
| 2 | Ghi sổ | mục mới | file JSON có khuôn cố định | dòng `status: todo`, `passes: false`, `touches: [thư mục biển hiệu]` | 3 |
| 3 | Controller thức dậy | sổ + nhật ký | chương trình 5 phút/lần | "việc này chưa ai làm → giao" | 3 |
| 4 | Chọn hãng + trần | hạn mức còn lại | một hàm trong controller | hãng A, tối đa 3 USD, 2 giờ | 4 |
| 5 | Tạo bản sao riêng | tên việc | `git worktree` | thư mục + nhánh `feat/kit-sign` | 4 |
| 6 | Gọi AI | việc + tiêu chí + ghi chú lượt trước | **cổng gọi AI**: một hàm duy nhất biết cách gọi từng hãng | một tiến trình AI chạy trong thư mục riêng | 3→2 |
| 7 | AI làm | lời giao | model, tự lên kế hoạch | hành động đề xuất, từng cái một qua khoá an toàn | 2↔3 |
| 8 | Bộ chấm | nhánh + tiêu chí | chương trình chấm, rẻ trước đắt sau | đạt / trượt + lý do | 5 |
| 9 | Gộp + sổ nhận | nhánh đạt | git: đặt lên đầu bản chính rồi gộp thẳng (fast-forward) | bản chính có thêm biển hiệu + một dòng sổ nhận | 5 |
| 10 | Đo hằng tuần | sổ nhận + nhật ký | script đếm, không AI | 4 con số: nhận bao nhiêu, mỗi việc tốn bao nhiêu, bao nhiêu % bị trả lại, bao nhiêu % token đốt cho chính harness | 1 |
| 11 | Tri thức | câu hỏi của AI lúc làm | AI tự tìm trong file | câu trả lời có nguồn | 2 |
| 12 | Đổi hệ thống | đề xuất sửa harness | chạy thử trên bộ việc chuẩn, so với bản cũ | áp hoặc bỏ | 1 |

Ba điểm đáng dừng lại:

**(a) Chỉ hai chỗ có AI: bước 1 (hiểu ý người) và bước 7 (làm việc).** Bước 8 có thể gọi AI chấm, nhưng là một phiên sạch, không phải
bên làm. Mọi bước còn lại là chương trình thường — rẻ, lặp lại được, không bịa.

**(b) Không có bước nào "AI giao việc cho AI".** Trong câu chuyện mục 1, mỗi lần một phòng chuyển phiếu cho phòng khác là một lần
thông tin bị **nén thành chữ rồi giải nén lại**, mất chi tiết ở giữa. Dây chuyền này chỉ có một thợ làm trọn việc, một bộ chấm, và sổ.

**(c) Vòng phản hồi ngắn.** Trượt thì lý do đi thẳng về thợ ở lượt kế (bước 8 → 6), không qua ai. Mỗi tuần, lý do trượt được đếm, lý do
đứng đầu được dời chốt lên sớm hơn (D03 mục 8).

---

## 6. Bốn cách tổ chức một hệ có nhiều AI — thử trên cùng việc biển hiệu

### Cách A — Không harness: chủ nói chuyện trực tiếp với một AI

- **Ưu:** đơn giản nhất. Việc nhỏ làm rất nhanh.
- **Nhược:** chủ phải ngồi canh. AI tự nói "xong". Máy tắt là mất mạch. Không chạy qua đêm được.
- **Điểm gãy:** khi có hơn một việc cùng lúc, hoặc khi chủ không ngồi đó.

### Cách B — Công ty giả lập: mỗi phòng ban một AI thường trực, gửi phiếu cho nhau

- **Ưu:** dễ hình dung (giống công ty thật). Mỗi AI chuyên một mảng, ngữ cảnh gọn.
- **Nhược:** mỗi lần chuyển phiếu tốn token đọc + viết, và mất thông tin. Việc tuần tự (mô hình → gắn cảnh → kiểm) bị chia ra nhiều tay,
  đúng loại việc mà đo đạc cho thấy nhiều agent làm tệ hơn một agent. Phòng nào cũng *có thể* trả lại → kẹt.
- **Điểm gãy:** số phòng tăng thì số cặp có thể chuyển phiếu tăng theo bình phương (18 phòng → 153 cặp). Đồng thời mỗi phòng cần luật,
  hộp thư, trạng thái riêng → nhiều nguồn sự thật.

### Cách C — Quản lý AI: một AI "giám đốc" chia việc cho các AI thợ

- **Ưu:** linh hoạt; giám đốc có thể chia việc lớn thành phần nhỏ chạy song song.
- **Nhược:** giám đốc là AI → tốn token cho việc điều phối, có thể chia sai, có thể ra lệnh quá chi tiết làm thợ hỏng (Cognition, công ty
  làm agent lập trình, báo đúng hiện tượng này). Quyết định giao việc không lặp lại được.
- **Điểm gãy:** khi giám đốc chết giữa chừng: trạng thái nằm trong đầu nó.

### Cách D — Dây chuyền tất định: controller không AI + một thợ mỗi việc + bộ chấm độc lập (hệ đích)

- **Ưu:** chỉ dùng AI ở chỗ cần phán đoán. Một nguồn sự thật, một đường ghi. Chết giữa chừng thì tiếp được. Thợ không tự chấm mình.
- **Nhược:** không tự "thông minh" chia lại việc lớn — cố ý để chủ hoặc AI ở bước 1 chia. Tiêu chí đạt phải viết được trước; việc mơ hồ
  ("làm cho vui hơn") khó đưa vào.
- **Điểm gãy:** việc thật sự cần nhiều chuyên môn *song song* trên các phần độc lập (ví dụ dựng 30 biển hiệu khác nhau) — lúc đó vẫn là
  D, chỉ là 30 dòng sổ chạy song song, mỗi dòng một thợ.

### Cách E — Quy trình cứng: harness viết sẵn từng bước (lên kế hoạch → viết code → tự review → sửa → nộp), AI chỉ điền

- **Ưu:** dễ dự đoán; hợp với model yếu.
- **Nhược:** với model mạnh, khuôn bắt đi đường vòng mà nó không cần → tốn hơn (con số ~67% ở mục 3).
- **Điểm gãy:** mỗi lần model mới ra, khuôn lại lỗi thời một chút.

## 7. Bảng so sánh

| | AI ở đâu | Nguồn sự thật | Ai nói "đạt" | Chết giữa chừng | Chi phí phụ (token không làm sản phẩm) | Khi model giỏi gấp đôi |
|---|---|---|---|---|---|---|
| A. Không harness | khắp nơi | đầu AI | AI tự nói | mất | thấp | vẫn cần chủ canh |
| B. Công ty giả lập | mọi phòng | nhiều hộp thư | phòng kiểm thử (AI) | phiếu kẹt | **rất cao** | phần lớn bộ máy thừa |
| C. Giám đốc AI | giám đốc + thợ | đầu giám đốc | giám đốc (AI) | mất kế hoạch | cao | giám đốc thừa dần |
| **D. Dây chuyền tất định** | **thợ (+ phiên chấm sạch)** | **một sổ** | **bộ chấm ngoài** | **tiếp được** | **thấp** | **gần như không đổi** |
| E. Quy trình cứng | từng ô của khuôn | khuôn | bước review trong khuôn | tuỳ | trung bình | khuôn thành lồng |

**Quy luật rút ra:** đặt AI ở chỗ cần **phán đoán**; đặt chương trình thường ở chỗ cần **lặp lại được, bền, có thẩm quyền**. Cột cuối là
phép thử: thứ gì trở nên thừa khi model giỏi lên thì đừng xây.

---

## 8. Vì sao hệ cũ phình to — bốn cơ chế (không phải lỗi lặt vặt)

Hệ "công ty giả lập" ở mục 1 không ai thiết kế để to. Nó **mọc** to, theo bốn cơ chế có tên:

**1. Tối ưu cho bảng kiểm, không cho đầu ra (Goodhart áp vào chính harness).** Đặt chỉ tiêu "số lần agent vấp giảm" → thêm hook nhắc để
giảm vấp. Đặt chỉ tiêu "tỉ lệ dùng model đắt ≤ 40%" → thêm bộ chọn model. Mỗi chỉ tiêu sinh thêm một thành phần để chỉ tiêu xanh. Chỉ
tiêu xanh hết, sản phẩm vẫn chưa ra.

**2. Dày chỗ model tự làm, hở chỗ model không làm được.** Công sức đổ vào phòng ban, quy trình, nhắc nhở (tầng 2 — model tự làm tốt dần)
trong khi khoá tiền/xoá lại là hook **fail-open** (hỏng thì cho qua) và nằm trong thư mục AI sửa được (tầng 3 — chỗ duy nhất cần cứng).
Ngược đúng chỗ.

**3. Nhiều đường cùng ghi trạng thái.** Gửi phiếu, định tuyến, nhịp giao việc, chạy đêm, môi giới — năm bộ phận cùng ghi "việc này đang ở
đâu". Hai bên ghi khác nhau → kẹt, trả lại, làm trùng. Ngành phần mềm gọi đây là thiếu **single writer** (một người ghi duy nhất).

**4. Không có cơ chế bỏ (bánh cóc — ratchet).** Thêm thành phần thì dễ, có lý do ngay ("vừa có sự cố"). Bỏ thì cần chứng minh nó thừa —
mà không có phép đo nào làm việc đó. Nên chỉ quay một chiều: to lên.

**Thuốc cho từng cơ chế** (các bài sau đi sâu):

| Cơ chế | Thuốc | Bài |
|---|---|---|
| Goodhart | chỉ đo **đầu ra** (tính năng được nhận/tuần) và chi phí; không đo hoạt động | L09 |
| Dày sai chỗ | câu lọc 5 loại ở mục 3: ngoài 5 loại → không xây | L00 (bài này) |
| Nhiều đường ghi | một sổ, chỉ controller + bộ chấm ghi | L01, L02 |
| Bánh cóc | trần cứng (số dòng code, % token) + **thử tắt từng thành phần** mỗi tháng: tắt mà không tụt → xoá | L11 |

Vì sao **dựng lại** thay vì sửa dần: ba cơ chế đầu nằm ở **kiến trúc** (ai ghi, luật đặt ở đâu, đo gì). Sửa dần trên một khối lớn thì vẫn
phải nuôi cả khối trong lúc sửa. Dựng lõi mới cạnh hệ cũ, đóng băng hệ cũ (không xoá) để còn đường lùi và để so số.

---

## 9. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Hình dạng | Cái vỡ trước | Hệ đích giữ thế nào |
|---|---|---|---|
| **Nhỏ** — 1 dự án, vài việc/tuần | cách A là đủ | chủ phải canh; AI tự nói xong | thêm sổ + bộ chấm là đủ; controller có thể chưa cần |
| **Vừa** — vài dự án, chục việc/ngày, chạy qua đêm | cần controller + bản sao riêng | hai thợ sửa cùng file; hết hạn mức giữa đêm | `touches` (file sẽ đụng) chặn chạy chồng; chuỗi dự phòng hãng; trần giờ |
| **Lớn** — nhiều sản phẩm, nhiều người duyệt, nhiều máy | nhiều sổ, nhiều controller | **chất lượng của harness**: luật mâu thuẫn, thành phần chết, số đo nhiễu | mỗi dự án một kho + một dòng cấu hình; chuyên môn là **gói dữ liệu** (tri thức + tiêu chí chấm), không là agent thường trực; nhiều máy thì mỗi máy một controller nhận việc theo "hợp đồng thuê" có hạn (lease) |

Quy luật giống D03: thứ vỡ khi lớn **không phải là dung lượng** (máy chạy được), mà là **chất lượng của chính bộ máy**. Nên trần cứng và
thử-tắt quan trọng hơn khi lớn, không phải ít đi.

Một hệ quả dễ bỏ sót: ở hệ đích, **số agent đang chạy = số việc đang chạy**. Không có agent nào "trực" khi không có việc. Ở cách B, 18
phòng tồn tại kể cả khi không có việc, và mỗi phòng vẫn đốt token để đọc hộp thư.

---

## 10. Bốn nền tảng — hệ điều hành đã dựng đúng 5 tầng này

Một điện thoại chạy hàng trăm app do người lạ viết. Nó giải đúng bài toán của bài này: cho một thứ thông minh-nhưng-không-tin-được chạy
mà không phá máy. Đặt cạnh nhau:

| Tầng | iOS | Android | macOS | Windows |
|---|---|---|---|---|
| 1. Chủ | người dùng: cấp quyền, trả tiền (Face ID cho mỗi giao dịch) | người dùng | người dùng, mật khẩu admin | người dùng, UAC |
| 2. Trí tuệ | app — tự quyết cách làm | app | app | app |
| 3. Ranh giới | kernel + sandbox + entitlements, app **không sửa được** | quyền khai trong manifest + quyền runtime | sandbox + TCC (hỏi khi app đọc Desktop/Documents) | AppContainer + UAC |
| 4. Thực thi | tiến trình riêng, hạn RAM/pin, bị giết khi quá | tiến trình riêng, bị giết khi thiếu RAM | tiến trình riêng, launchd quản lý | tiến trình riêng, Task Scheduler |
| 5. Chấm độc lập | App Review của Apple | Play review + pre-launch report | notarization + Gatekeeper | SmartScreen + kiểm chữ ký |

Hai điểm khác giữa các nền tảng đáng nhớ khi **chạy chính harness**:

- **Controller cần được gọi dậy định kỳ.** macOS: `launchd` (một file plist, giống cron nhưng chạy lại cả khi máy ngủ dậy). Windows: Task
  Scheduler. Linux: systemd timer / cron. **iOS và Android không cho** một chương trình tự thức dậy mỗi 5 phút ở nền (hệ điều hành giết để
  giữ pin) → harness không chạy *trên* điện thoại; điện thoại chỉ là chỗ **chủ nhận thông báo và duyệt** (tầng 1).
- **Sandbox cho thợ AI.** macOS dùng Seatbelt (cơ chế sandbox của Apple, Claude Code và Codex gọi nó). Linux dùng bubblewrap / Landlock.
  Windows hỗ trợ kém hơn → thường chạy thợ trong WSL hoặc máy ảo.

Bài học từ Apple: App Review là "chấm cuối" đắt nhất cho người làm app (đợi cả ngày, trượt là nộp lại cả bản). Nên Apple đẩy phần lớn
luật lên sớm (Xcode cảnh báo lúc build) và giữ App Review cho những gì không kiểm sớm được. Đúng D03.

---

## 11. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ là cách B.** Số đo thật, tuần W48–W51 năm 2026:

| Đo | Hệ cũ (harness trong repo Seriously) | Đích |
|---|---|---|
| Code Python của harness | ~85.000 dòng | lõi ≤ 3.500 dòng |
| Phần token đốt cho chính harness | 76% trung bình, **92%** tuần W51 | ≤ 20% |
| Việc bị trả lại / kẹt giữa phòng | **138 lần** tuần W48 | ~0 (không còn phiếu) |
| Đơn vị | 18 phòng ban, mỗi phòng một hộp thư + phiên nền | 4 vai lúc chạy + gói domain |
| Game lên store | 0 | — |

Cả bốn cơ chế ở mục 8 đều có dấu vết thật: KPI "số lần vấp" và "% Opus" (Goodhart); khoá tiền là hook fail-open trong `policy.toml` của
repo (dày sai chỗ); `kit company send` + `route` + dispatch tick + conductor đêm + broker cùng ghi trạng thái (nhiều đường ghi);
`tools/harness/backlog.md` chỉ có thêm, không có phép đo để bỏ (bánh cóc).

**Hệ đích là cách D**, đã dựng ở repo riêng `tsan2711/sanne-core` (clone `~/Documents/GitHub/Unity/sanne-core`):

| Tầng | Thành phần thật | Mở ở đâu để kiểm chứng |
|---|---|---|
| 1 | Bi + phiên Claude này; tiêu chí `bi:` trong sổ | `PhantomJoker/production/features.json` (khi có việc đầu tiên) |
| 2 | `claude -p` / `codex exec` trong hồ sơ thợ `~/.sanne-worker` | hàm `prompt_for` trong `sanne-core/core.py` |
| 3 | khoá W0 (`Seriously/tools/w0/`, bật 12-15) · controller `core.py tick` (launchd `sanne.core`, 5 phút) · `features.json` + `runs.jsonl` | `tools/w0/w0_trust.py`, `def tick` trong `core.py` |
| 4 | worktree `feat/<id>` · chuỗi hãng trong `config.toml` · snapshot giờ (launchd `sanne.w0`) | `def pick_agent`, `def set_limit` trong `core.py` |
| 5 | `def grade`: niêm phong sha256 test ẩn ở `~/.sanne-core/<game>/grader` → … → AI chấm sạch → `bi:` · gộp ff-only · `docs/production/accepted.jsonl` | `def grade`, `def merge` trong `core.py` |
| đo | a/b/c/d | `Seriously/tools/w1/w1_measure.py` |

Trạng thái 12-16: lõi 873 dòng `core.py`, 79 test xanh, đã push; thợ Claude đăng nhập bằng token dài hạn trong Keychain; harness cũ đóng
băng (`autorun = false`), không xoá. Cổng `touches` lúc ghi file đã dời lên sớm (đêm 12-15, `sanne-core/gates/touches.py`: hook chặn Edit/Write ngoài vùng
khai báo; lệnh shell vẫn do bộ chấm kiểm sau — D03 mục 11). Chưa xong: việc PJ thật đầu tiên chạy qua lõi, Codex quay lại sau 12-18.

Trang có sơ đồ bấm từng bước: `Seriously/company/research/l10/14-de-hieu.html`. Tổng quát từng phần + lý do bỏ cũ:
`15-tong-quat-he-moi.md` cùng thư mục.

---

## 12. Bài tập (5 phút, không cần máy)

Với mỗi thành phần dưới đây, trả lời hai câu: (1) nó thuộc loại nào trong 5 loại ở mục 3, hay **không thuộc loại nào**? (2) nếu không
thuộc, harness có nên xây nó không? Đáp án ở cuối.

1. Một hook nhắc agent "nhớ chạy test trước khi báo xong" ở mỗi lượt.
2. Một chương trình giết tiến trình AI sau 2 giờ.
3. Một file mẫu bắt agent viết kế hoạch theo 7 mục cố định trước khi code.
4. Bộ test ẩn mà agent không đọc được.
5. Một AI "trưởng phòng" đọc báo cáo của các AI thợ rồi quyết ai làm tiếp.
6. Ảnh sao lưu thư mục dự án mỗi giờ.
7. Một bộ chọn model: việc dễ dùng model rẻ, việc khó dùng model đắt.
8. Sổ ghi việc nào đang `running`, bắt đầu lúc mấy giờ.

---

## Tóm tắt một dòng

**Harness chỉ giữ năm thứ model không tự làm được cho mình — thẩm quyền, bằng chứng ngoài, trạng thái bền, cô lập + đường lùi, tài
nguyên thật — xếp thành 5 tầng mà một việc đi qua từ trên xuống; mọi thứ khác để model tự quyết, và hệ cũ phình vì làm ngược đúng điều
đó.**

**Giờ bạn biết thêm:** harness, nạng vs lồng, 5 loại việc harness phải giữ, 5 tầng (chủ · trí tuệ · ranh giới · thực thi · chấm), vòng
reconcile, single writer, worktree, test ẩn, phiên chấm sạch, sổ nhận, 4 kiểu tổ chức hệ nhiều AI, 4 cơ chế phình (Goodhart · dày sai chỗ
· nhiều đường ghi · bánh cóc), lease.

**Bài sau (L01):** Sổ việc là sự thật duy nhất — trạng thái có những giá trị nào, ai được ghi trường nào, vì sao nhật ký chỉ được thêm
không được sửa, và chuyện gì xảy ra khi hai bên cùng ghi một sổ.

---

<details><summary>Đáp án bài tập</summary>

1. **Không thuộc loại nào** (là cách làm). Không xây: thay bằng bộ chấm (loại 2) tự chạy test — agent quên chạy thì trượt, lần sau tự nhớ.
2. Loại 5 (tài nguyên: trần giờ). Xây.
3. **Không thuộc** — khuôn cách làm. Không xây: nạng với model yếu, lồng với model mạnh.
4. Loại 2 (bằng chứng ngoài). Xây — phần quan trọng nhất.
5. **Không thuộc** — điều phối bằng phán đoán = cách C. Không xây: controller tất định giao việc; chia việc lớn là việc ở bước 1.
6. Loại 4 (đường lùi). Xây.
7. **Không thuộc** — chọn theo độ khó là phán đoán. Không xây; chỉ giữ phần "hãng này hết hạn mức → chuyển hãng kế" (loại 5).
8. Loại 3 (trạng thái bền). Xây — và chỉ controller được ghi.

</details>

## Thuật ngữ

- **Harness** — mọi thứ bao quanh model AI để nó làm việc được: công cụ, quyền, sổ, bộ chấm, nhịp chạy.
- **Nạng / lồng** — cùng một khuôn: giúp model yếu đi được, nhưng kìm model mạnh lại.
- **Vòng reconcile** — mỗi lần thức dậy so "muốn có" với "đang có" rồi bù phần thiếu; chết giữa chừng thì lần sau làm tiếp.
- **Single writer** — mỗi mẩu trạng thái chỉ có một bên được ghi.
- **Worktree** — thư mục làm việc thứ hai của cùng một kho git, trên nhánh riêng.
- **Test ẩn** — bài kiểm bộ chấm chạy nhưng thợ không được thấy, để thợ không làm cho qua bài kiểm.
- **Phiên chấm sạch** — phiên AI mới, không thấy lịch sử của bên làm, dùng để chấm.
- **Sổ nhận** — danh sách những việc đã đạt và được gộp; là thước đo đầu ra.
- **Fail-open / fail-closed** — khoá hỏng thì cho qua / khoá hỏng thì chặn.
- **Bánh cóc (ratchet)** — cơ chế chỉ quay một chiều; ở đây: thêm thì dễ, bỏ thì không có đường.
- **Lease** — quyền làm một việc có hạn giờ; hết hạn mà chưa gia hạn thì máy khác được nhận.
