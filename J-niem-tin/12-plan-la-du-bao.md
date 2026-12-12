# J12 — Kế hoạch là một lời dự báo: ghi ước tính, rồi so với số thật

> Cần đọc trước: J02 (đo trước khi sửa), J07 (agent tự tin quá mức), J08 (chặng cổng gửi).
> Đối chiếu với code và sổ chạy của một monorepo game không công khai, 2026-12-07; cập nhật 2026-12-08. Mẫu nhỏ thì ghi rõ.

## Chuyện mở đầu

Một đêm, một việc "cân bằng chỉ số bốn class" chạy bằng cách viết tay một bot cho từng class rồi đo trong Unity, mỗi lần đo 25–30 phút. Thêm một class mới nghĩa là thêm một bot mới và thêm một vòng đo mới: công tăng đều theo từng class, và vẫn lọt những tổ hợp lạ.
Kế hoạch ghi 12 mảng, nghe hợp lý. Không dòng nào hỏi: *có cách rẻ hơn mười lần không?* Bài này nói cách buộc kế hoạch trả lời câu đó trước khi nó đốt tiền.

## Dừng 30 giây

Nhớ lại lần gần nhất bạn ước "task này khoảng 2 ngày". Thực tế mất bao lâu? Và bạn có bao giờ quay lại so không?
Nếu chưa so bao giờ, giữ ý đó: một lời ước mà không ai đem so với thực tế thì chỉ là một cảm giác.

---

## 1. Nguyên tắc: kế hoạch là dự báo, và dự báo thì phải chấm điểm

Trong khoa học dự báo (thời tiết, bầu cử) một dự báo chỉ có giá trị khi có ghi lại và có chấm. Kế hoạch của agent cũng vậy. Hệ làm hai việc rất cụ thể:

1. Mỗi mảng ghi trước **ước tính token** (dạng "300k token").
2. Sau mỗi lô, máy in **tổng ước cạnh token thật**, cùng danh sách lý do dừng. Lệch gấp đôi trở lên thì quay lại xem **cách làm**, chứ không chỉ ước lại con số.

Phần "chứ không chỉ ước lại" là điểm mấu chốt: lệch gấp đôi thường không phải do con số ước dở mà do *chọn đường đi đắt*. Sửa con số mà giữ đường đi thì lần sau vẫn đắt, chỉ là biết trước.

**Tình trạng (8/12):** ngày 7/12, trong 52 lô đã đo **chưa lô nào** có ước tính, vì ước tính của mảng không được chép sang chỗ phép đo đọc. Lỗi ống dẫn đó đã sửa: nay 3 trên 55 lô có số. Ba điểm dữ liệu chưa đủ hiệu chỉnh gì, và cách đọc còn bẫy (tổng ước cộng cả mảng chưa chạy, xem J14 chặng 8). Thiếu ước tính ở một mảng thì máy chỉ **nhắc**; thứ bị chặn là thiếu ước tính trong mục "cách làm" của trang kế hoạch.

**Vượt ước thì sao?** Đã dựng 8/12, chỉ ghi chứ không cắt: thật quá 3 lần ước thì ghi một sự kiện "vượt dự báo" (overrun) và nhắc phiên cứ làm tiếp, bàn giao phải ghi vì sao lệch. Máy còn tính hệ số thật/ước (trung vị) theo loại việc và theo game; một loại lệch quá 2 lần hai lô liền thì lần gửi sau bị chặn cho tới khi phần "cách làm" có một dòng nói đổi gì. Chọn ghi chứ không cắt vì ước tính chưa được hiệu chỉnh: cắt theo nó là cắt theo một con số đoán. Cái giá: việc vượt xa vẫn chạy, bạn chỉ biết sau; và cổng chỉ kiểm có dòng "đổi", không kiểm cách mới có khác thật. Mới có 1 sự kiện trong sổ.

## 2. Phần "cách làm": buộc cân 2–3 phương án theo chi phí

Mỗi cụm mảng lớn (và mọi mảng đo, cân bằng, dựng nội dung lặp) phải có một mục "cách làm" nêu 2–3 phương án, chi phí ước (giờ máy, phút Unity, token, công người) và phương án chọn. Ba câu hỏi dẫn đường:

**a) Lặp bao nhiêu lần, mỗi lần giá bao nhiêu?** Lặp nhiều mà mỗi lần hơn khoảng 10 phút thì tìm đường rẻ hơn hoặc giảm độ chính xác.
Có một **thang tầng từ rẻ tới đắt**: chạy mô phỏng thuần (không có engine, tính bằng giây tới phút) → test chế độ edit của Unity → test chế độ play → chạy có cửa sổ thật và quay clip.
Quy tắc: *lặp ở tầng rẻ, tầng đắt chỉ xác nhận cuối cùng, một lượt.* Giống cách bạn không bake lightmap sau mỗi lần dịch một cái đèn; bạn chỉnh bằng preview rồi bake một lần.

**b) Làm tay hay để máy tìm?** Cái gì phải chỉnh tay theo từng thực thể (bot theo class, con số theo ô) thì đổi thành tham số cộng tìm kiếm tự động (random search, hill-climb). Thực thể mới = một dòng dữ liệu, không phải một đoạn code mới.

**c) Cần tuyệt đối hay đủ tốt cộng bắt ngoại lệ?** Không gian tổ hợp lớn (class × bộ đồ × đá × đồ) thì lấy mẫu ngẫu nhiên có kiểm soát thay vì phủ hết. Seed cố định để tái hiện lại; seed đổi mỗi đêm để lòi ngoại lệ mới; luôn ghi seed vào báo cáo.

**Không cứng nhắc:** làm tốt đôi khi đáng tốn nhiều (đo draw call có cửa sổ thật, duyệt art bằng clip, một lượt đầy đủ trước phát hành). Được phép, nhưng phải ghi một dòng "tốn bao nhiêu, lợi gì, vì sao tầng rẻ không đủ", và gom thành **một** lượt, không lặp ở tầng đắt.

**Máy kiểm gì và không kiểm gì.** Máy từ chối lúc gửi nếu mục "cách làm" thiếu, có ít hơn hai phương án, hoặc thiếu ước tính token. Máy **không** biết phương án có được cân thật hay chỉ điền cho đủ khuôn.
Đó chính là chỗ "Goodhart ở cấp kế hoạch": agent điền mẫu rất trơn tru mà rỗng. Vì vậy người phản biện (và người lập) vẫn phải đọc và hỏi: có phương án rẻ hơn bị bỏ qua không, ước chi phí có lý không.

(Một chỗ tài liệu lệch với code: một đoạn trong hướng dẫn lập kế hoạch vẫn ghi "cổng chỉ nhắc, không chặn" khi thiếu mục này. Thực tế bước kiểm hình thức lúc gửi hàng dài *chặn* khi thiếu hai phương án hoặc thiếu ước tính; một bước trong cổng gửi chỉ in lời nhắc, nhưng bước kiểm hình thức chạy ngay sau nó thì chặn. Hướng dẫn cần sửa cho khớp.)

## 3. Vì sao không bắt agent ghi "xác suất thành công"

**Phương án đã xét:** mỗi việc ghi một xác suất thành công, rồi chấm độ chính xác của dự báo (điểm này gọi là **Brier score**, đo độ lệch bình phương giữa xác suất đã dự báo và kết quả 0/1).
**Hệ đang làm:** không hỏi agent xác suất; ghi tỷ lệ thật của từng lô trước cạnh ước token. Tỷ lệ chia theo loại việc đã có (báo cáo lô in first-pass và hệ số thật/ước cho từng loại), nhưng mới 3 lô có ước nên chưa loại nào có đủ mẫu.
**Vì sao:** một nghiên cứu công bố năm 2026 trên một bộ bài lập trình thật cho thấy các agent tự ước khả năng thành công quá lạc quan *có hệ thống*: tự đoán đúng khoảng 73% nhưng thực tế khoảng 35%. Lời tự tin của agent không đáng làm cơ sở; lịch sử của chính xưởng này đáng hơn nhiều, và nó đã được ghi sẵn sau mỗi lô.
**Cái giá:** lúc mới khởi động chưa có lịch sử (bài toán "khởi động lạnh"). Hệ xử lý bằng cách giữ lô thử nhỏ để tích mẫu, thay vì phỏng đoán.

## 4. Cỡ việc: dùng số đo, không dùng quy tắc ngoài

Một nguồn nghiên cứu ngoài hay được trích gợi ý chia việc nhỏ tới mức agent làm được khoảng 80% thời gian (thay vì 50%). Hệ không mượn con số đó mà dùng dữ liệu của chính mình:

- Hướng dẫn lập kế hoạch yêu cầu một mảng **20–40 phút**, có lệnh kiểm máy; mảng quá rộng ("sửa mọi test đỏ") tách theo từng bộ test.
- Số đo: trong 29 lô có số giờ, **trung vị khoảng 0,6 giờ (khoảng 37 phút) mỗi mảng xong**. Đây là thời gian cả lô chia cho số mảng xong nên là ước lượng thô, nhưng nó nằm đúng trong khoảng 20–40 phút khuyến nghị.
- Lô nhỏ so với lô lớn: lô từ 5 mảng trở lên xong 53/65 (82%); lô 2–4 mảng xong 30/45 (67%). Có vẻ lô lớn hơn tốt hơn, nhưng **mẫu nhỏ và có thể thiên lệch**: lô nhỏ hay là lô chạy lại những mảng khó. Đừng suy ra "lô càng to càng tốt".

**Lô thử không quá 8 mảng.** Quy trình: chạy một lô thử, đo tỷ lệ xong và token mỗi mảng xong; dưới 50% thì dừng, đọc lý do bị trả lại, sửa lời mảng hoặc cách chia, *không đổi model trước*. Tới nay, 3 trên 27 lô có ít nhất 2 mảng thực sự chạy rơi dưới 50%.
Cơ chế dừng này chỉ chặn *việc gửi lô tiếp theo* (không gửi lại nguyên văn mảng đã trượt, và game phải ghi một dòng nói đã xử lô trước thế nào); nó không ngắt lô đang chạy. Đây khác với cách người ta hay mô tả là "lô dưới 50% thì dừng".

## 5. Ba cách làm kế hoạch, so với nhau

| Cách | Mạnh | Yếu |
|---|---|---|
| A. Xác suất thành công mỗi việc, chấm Brier | chuẩn mực trong dự báo | agent quá tự tin có hệ thống; cần nhiều mẫu mới hiệu chỉnh được |
| B. Ước token + cách làm + lịch sử lô (đang dùng) | dùng lại thứ đã có; kiểm được; sửa được cách làm chứ không chỉ con số | mới 3 lô có ước để so; "cách làm" có thể điền cho đủ |
| C. Bộ lập kế hoạch thông minh (mỗi nút một câu hỏi, giữ bản đồ biết/chưa biết) | đẹp, hợp việc chẩn đoán | phức tạp, sửa lỗi chưa đo thấy, dễ điền mẫu rỗng |

## 6. Scale

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ | một dòng "tôi nghĩ tốn X, thật tốn Y" sau mỗi việc; bạn tự so |
| Vừa (hôm nay) | khuôn mảng có tiêu chí và ước tính, cổng máy ở chặng gửi, đo lô tự động |
| Lớn | thêm một người độc lập đọc phần "cách làm", báo cáo tuần theo độ lệch ước/thật, và khi đã đủ lô thì mới hiệu chỉnh ước theo loại việc |

## Tự làm thử

1. Chọn một việc bạn vừa làm. Viết lại hai cách khác để làm nó, và ước chi phí từng cách. Cách bạn đã chọn có rẻ nhất không?
2. Nếu mỗi lần đo cân bằng tốn 25 phút và bạn muốn thử 40 tổ hợp, mỗi đêm 8 giờ chạy được mấy tổ hợp ở tầng Unity? Ở tầng mô phỏng thuần 10 giây mỗi lần thì sao?
3. Tính: lô 8 mảng, xong 3. Dưới 50%. Liệt kê ba câu hỏi bạn sẽ hỏi *trước khi* đổi model.
