# J08 — Một việc đi qua hệ chạy đêm như thế nào: bức tranh toàn cảnh hôm nay

> Học bài này TRƯỚC J09–J13: các bài sau mỗi bài đào sâu một chặng của bản đồ ở đây.
> Cần đọc trước: J01 (vòng lặp, xong = lệnh kiểm qua), J07 (ba vòng phản hồi).
> Mọi chi tiết dưới đây đã đối chiếu với code của một monorepo game không công khai (đọc lúc 2026-12-07); chỗ nào code khác tài liệu thì theo code.
> **Cập nhật 2026-12-08:** bỏ trần cố định ở chặng 2; ước tính của mảng đã tới sổ lô (chặng 7). Đường đi của một *kế hoạch*: [J14](14-plan-di-tron-duong.md).

## Chuyện mở đầu

Tối nay bạn giao một lô 6 việc cho hệ chạy đêm, rồi đi ngủ. Sáng ra báo cáo ghi "4 xong, 1 cất sang bên, 1 chưa chạy".
Bạn có tin "4 xong" không? Câu trả lời trung thực: **tuỳ chặng nào đã nói chữ "xong" đó**, và mỗi chặng tin được ở một mức khác nhau.
Bài này đi theo đường đi của một việc, từng chặng một, để bạn biết chữ "xong" nặng bao nhiêu ký.

## Dừng 30 giây

Hãy tự vẽ pipeline CI của dự án Unity bạn quen: commit → build → test → review → merge.
Với mỗi mũi tên, tự hỏi "lỗi nào lọt qua mũi tên này?". Giữ danh sách đó; hệ chạy đêm là một pipeline tương tự nhưng người "commit" là một agent.

---

## 1. Bản đồ: bảy chặng, mỗi chặng chặn một loại lỗi

| # | Chặng | Ai làm | Tốn token? |
|---|---|---|---|
| 1 | Cổng gửi: kiểm kế hoạch trước khi nhận việc | máy (và một lượt phản biện nếu lô lớn) | ít |
| 2 | Vòng điều phối: mở chỗ làm, chia việc, canh điều kiện dừng | chương trình thường, không có LLM | **0** |
| 3 | Phiên làm việc: agent viết code | agent | nhiều nhất |
| 4 | Lệnh kiểm + soát phạm vi | máy | 0 |
| 5 | Người chấm độc lập | agent khác, rẻ hơn, chỉ đọc | ít |
| 6 | Gộp vào nhánh chính, **chạy lại** lệnh kiểm trên đó | máy | 0 |
| 7 | Báo cáo + đo cả lô | máy, dựng từ sổ ghi chứ không từ lời agent | 0 |

Hãy để ý: chỉ chặng 3 và 5 dùng "trí khôn" LLM. Năm chặng còn lại là máy móc tất định. Đây là chủ ý: càng nhiều thứ máy làm được thì càng ít thứ phải tin lời agent.

## 2. Đi qua từng chặng

### Chặng 1 — Cổng gửi

Một việc được gửi dưới dạng danh sách "mảng". Mỗi mảng gồm: lời giao, **lệnh kiểm** (phải thoát mã 0 mới tính xong), và **phạm vi** (những thư mục agent được phép sửa).
Trước khi nhận, máy kiểm *hình thức*: mỗi mảng có dòng tiêu chí chấm với đúng một ngưỡng số; kế hoạch có phần "cách làm" với ít nhất hai phương án và một ước tính token; không quá 40 mảng;
đường dẫn nhắc tới có thật; không có mảng nào đẩy việc "chơi thử, duyệt bằng mắt" cho chủ dự án. Kế hoạch trên 5 mảng còn qua đúng một lượt phản biện của một agent khác.
Nếu lô trước của game đó có dưới một nửa mảng xong, máy chặn việc gửi lại *nguyên văn* các mảng đã trượt.

- **Bắt được:** kế hoạch mơ hồ, tiêu chí không đo được, đường dẫn bịa, gửi lại cái đã hỏng mà không sửa gì.
- **Hở:** máy chỉ kiểm hình thức, nó không biết tiêu chí đó *có đáng đo không*. Người phản biện là LLM chưa hiệu chuẩn, và nếu nó hết hạn mức hay lỗi thì lô vẫn được gửi, chỉ là không có dấu "đã phản biện".

### Chặng 2 — Vòng điều phối (0 token)

Một chương trình Python thường, cứ 30 giây "gõ nhịp" một lần. Nó không hiểu gì về game; nó chỉ làm quản lý hạ tầng:
mở cho mỗi làn một **worktree** riêng (một bản làm việc git tách biệt, giống mở một clone nhỏ cho từng người), kiểm đĩa trống, kiểm cái hàng rào chặn lệnh nguy hiểm đã nạp được chưa (không nạp được thì **không chạy**, kiểu "đóng cửa khi có sự cố"),
và canh điều kiện dừng. Trước 8/12 có cả trần cố định (mỗi mảng dài khoảng 3 triệu token, 80 lượt, 3 giờ, 3 phiên; mỗi đêm khoảng 12 triệu token và 8 giờ); nay **đã bỏ** (J09 nói vì sao). Còn lại: ba mảng liên tiếp hỏng thì cả làn bị dừng; phiên im lặng hẳn quá một giờ thì bị cắt; hết hạn mức thật thì chờ; thiếu đĩa thì không chạy; bạn dừng tay được bất cứ lúc nào.

- **Bắt được:** chạy khi đĩa đầy, chạy không có hàng rào, một làn hỏng kéo cả đêm cháy token.
- **Hở:** chính tầng hạ tầng này là chỗ việc "không chạy được" nhiều nhất. Từ 5/12, trong 34 lượt kết thúc kiểu "không chạy" thì 14 là do worktree không dựng được, 7 hết giờ đêm, 7 do mảng phụ thuộc đã hỏng, 6 do thiếu đĩa.
  Nghĩa là trong 102 lượt kết thúc của giai đoạn đó, 34 lượt (một phần ba) là việc chưa hề đến tay agent.

### Chặng 3 — Phiên làm việc

Agent nhận: lời giao, lệnh kiểm, phạm vi, và nếu đây là phiên thứ hai trở đi thì cả **bản bàn giao** của phiên trước (gồm mục "đã thử và thất bại, cấm lặp lại").
Một phiên bị cắt khi ngữ cảnh gần đầy (khoảng 140–160 nghìn token) thì ghi bàn giao rồi mở phiên mới. Nếu phiên sau không đưa cây sửa hay kết quả kiểm tiến hơn phiên trước, mảng bị cất sang bên.
Song song, một bộ phát hiện kẹt theo dõi trong phiên (lặp lệnh, đứng log, quay lại trạng thái cũ) nhưng **đang chạy chế độ chỉ ghi**; J09 nói vì sao.

- **Bắt được:** agent quên giữa chừng, lặp lại hướng đã thử.
- **Hở:** agent vẫn là bên duy nhất biết mình thực sự làm gì. Mọi chặng sau đều là kiểm tra ngoài, không phải giải thích trong.

### Chặng 4 — Lệnh kiểm và phạm vi

Phiên báo xong thì máy chạy lệnh kiểm trong worktree. Thoát mã 0 thì máy so danh sách file đã đổi với phạm vi được giao; sửa ra ngoài phạm vi là cất mảng sang bên.

- **Bắt được:** code không chạy, test đỏ, agent "tiện tay" sửa nơi không được giao.
- **Hở:** lệnh kiểm giống bài thi 5 câu: agent có thể học tủ đúng 5 câu, sửa test cho khớp, hoặc làm đúng chữ mà sai ý. Đó là lý do có chặng 5.

### Chặng 5 — Người chấm độc lập

Một agent khác (model rẻ nhất, chỉ có quyền đọc) nhận: lời giao (cắt ở 4.000 ký tự), phạm vi, đuôi kết quả lệnh kiểm (1.500 ký tự cuối), thống kê diff và **diff cắt ở 24.000 ký tự**.
Nó **không** thấy agent làm đã nghĩ gì. Lời dặn của nó: chỉ trả lại khi lỗi rõ ràng, chứng minh được, nằm trong lời giao; "nghi ngờ mà không chắc thì cho đạt".
Trả lại thì lý do được đưa vào bản bàn giao cho một phiên sửa, **chỉ một lần**; lần thứ hai trượt là cất mảng. Lần chấm lại bị ép chỉ xét "điểm lần trước đã sửa chưa", không được nêu điểm mới, để người chấm không dời cột mốc.
Nếu người chấm không đưa ra kết luận (mạng lỗi, hết hạn mức), hệ **không** coi là đạt: chờ 2, 10, 30, 60 phút rồi cất mảng.

- **Bắt được:** làm sai mục tiêu, che lỗi, sửa test cho khớp.
- **Hở:** (a) diff dài hơn 24.000 ký tự thì người chấm chỉ thấy phần đầu; (b) lời dặn "nghi ngờ = đạt" đẩy sai số về phía lọt lỗi; (c) trước tối 7/12 chưa ai kiểm lại người chấm. Phép kiểm đầu tiên (20 việc, một agent mạnh hơn chấm lại) thấy **1/20** ca cho đạt mà lẽ ra sai, và ca đó là lỗi từ khâu viết mảng (lời giao đòi sửa một file nằm ngoài phạm vi). Xem J13 để hiểu 1/20 chứng minh được gì và không được gì.

### Chặng 6 — Gộp vào nhánh chính

Công việc nằm trên nhánh riêng của làn. Gộp thế này: chỉ áp thay đổi lên cây chung **nếu các file đó đang sạch** (không phiên nào khác đang sửa dở); rồi **chạy lại lệnh kiểm của mọi mảng đã xong, trên nhánh chính**; qua hết mới commit, và commit còn phải qua cổng pre-commit của kho. Trượt chỗ nào thì gỡ thay đổi, giữ nguyên nhánh làn.
Đây là chỗ giống CI nhất: "chạy được trên máy tôi" không đủ, phải chạy được trên main.

- **Bắt được:** xung đột giữa hai làn, mảng B chỉ đúng khi mảng A chưa bị sửa, lỗi chỉ lộ khi ghép.
- **Hở:** kiểm lại bằng *cùng* lệnh kiểm, nên nếu lệnh kiểm yếu thì kiểm lại cũng yếu. File đang dở của phiên khác thì không gộp, chỉ để nhánh đó chờ.

### Chặng 7 — Báo cáo và đo cả lô

Báo cáo sáng dựng từ **sổ ghi sự kiện** (từng phiên, từng lệnh, từng lần chấm), không từ lời agent. Mỗi mảng được xếp: *đã vào code* / *đã nối vào game* / *chưa làm*.
Cuối lô, máy tự đo: bao nhiêu mảng xong trên số mảng thực sự chạy, bao nhiêu qua người chấm ngay lần đầu, token mỗi mảng xong, giờ mỗi mảng xong, và (từ 8/12) tổng ước tính của lô. Phép đo này chạy **trước** bước gộp, nên mảng gộp trượt vẫn được đếm là xong. Số này nuôi luật "lô dưới 50% thì dừng" ở lần gửi sau (J09, J12).

- **Bắt được:** báo cáo tô hồng; một lô tệ lặng lẽ lặp lại.
- **Hở:** toàn bộ phép đo là về *làm việc*, không có phép đo nào về *tiến tới mốc phát hành*. Sáng ra, câu "đêm qua thêm mấy điều kiện phát hành xanh?" chưa trả lời được (J07, J10, J13).

## 3. Số đo thật: cái gì đã đổi theo thời gian

| Giai đoạn | Mảng xong / mảng thực sự chạy | Token rơi vào mảng xong | Người chấm trả lại / có kết luận |
|---|---|---|---|
| 14–30/11 | 186/306 (61%) | 44% | 77/131 |
| 1–4/12 | 49/93 (53%) | 45% | 57/106 |
| từ 5/12 (3 ngày, mẫu nhỏ) | 51/68 (75%) | 74% | 3/45 |

Đây là **số đếm sự kiện chấm**, không phải số việc: một việc bị trả lại rồi chấm lại tính hai lần. Và ba ngày gần nhất có thể chỉ là việc dễ hơn.
Điều rút ra đúng cỡ: hệ chạy ổn hơn, nhưng chưa tách được công của từng sửa đổi, và chưa biết "xong" có thật không (J07 đã nói tại sao tỷ lệ trả lại tụt không tự chứng minh điều gì).

## 4. Vì sao thiết kế này (một quyết định cho cả bức tranh)

**Phương án đã xét:** để một agent điều phối "thông minh" quyết định chia việc, theo dõi, quyết dừng.
**Hệ đang làm:** điều phối bằng chương trình tất định, 0 token; chỉ hai chỗ dùng LLM (làm, chấm).
**Vì sao:** một agent điều phối phải giữ cả đêm trong ngữ cảnh, càng dài càng nhiễu và càng đắt; còn một vòng lặp thường thì không quên, không bị thuyết phục, và kiểm thử được bằng test thường.
**Cái giá:** không có chỗ nào "tự biết" việc này sắp hỏng. Mọi phán đoán phải được viết thành luật cụ thể (điều kiện dừng, số lần sửa, ngưỡng lô), nên luật sai thì sai đều đều, và phải có số đo để thấy.

## 5. Scale

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ: một người, vài việc mỗi đêm | chặng 3, 4 và 6 (agent làm, lệnh kiểm, chạy lại trên main); sáng bạn tự đọc diff thay chặng 5 |
| Vừa: hàng chục mảng mỗi đêm (hôm nay) | đủ bảy chặng; thêm kiểm tra mẫu người chấm |
| Lớn: nhiều game, nhiều bộ phận | thêm chặng đo mốc tự động sau mỗi lần gộp, và luật một chiều giữa các bộ phận (J10, J13) |

## Tự làm thử

1. Lấy một mảng đã xong tuần trước. Với mỗi chặng 4, 5, 6, ghi một lỗi *có thể* lọt qua chặng đó mà mảng này có thể mang theo.
2. Trong bảng số, tính lại: vì sao "3/45" và "3 trên số việc" khác nhau? (Gợi ý: một việc bị chấm bao nhiêu lần?)
3. Chọn một mũi tên trong pipeline CI của bạn mà chỉ có "máy kiểm hình thức", không có ai kiểm nội dung. Nghĩ xem nó đang ở chặng nào của bảy chặng trên.
