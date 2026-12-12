# J11 — Hỏi bạn khi nào: giữ quyết định của bạn mà bạn gần như không phải có mặt

> Cần đọc trước: J06 (quyền kiếm được), J10 (ai định nghĩa xong).
> Đối chiếu với code và tài liệu của một monorepo game không công khai, 2026-12-07; cập nhật quyết định và hiện trạng 2026-12-08.

## Chuyện mở đầu

Một hệ chạy đêm tốt nhưng mỗi sáng hỏi bạn năm câu: "A hay B?", "đẹp chưa?", "chơi thử giúp tôi?". Sau một tuần bạn trả lời qua loa cho xong, rồi sau hai tuần bạn không mở nữa.
Bạn không lười; hệ đã biến bạn thành một *nút thắt có nhiệm vụ trả lời đều đặn*. Câu hỏi thiết kế đúng không phải "hỏi hay không", mà là "hỏi *thứ gì*, *bao nhiêu lần*, và đo bằng gì".

## Dừng 30 giây

Hãy nhớ một sáng bạn đáng lẽ nên bị hỏi mà không ai hỏi, và một sáng bạn bị hỏi mà lẽ ra không cần.
Điều gì phân biệt hai trường hợp? Thử viết ra trong một câu trước khi đọc tiếp; phần dưới đưa một câu trả lời cụ thể.

---

## 1. Thước đo: số lần bạn bị hỏi cho mỗi việc xong

Mọi quyết định thiết kế ở bài này đi ra từ một con số duy nhất: **bạn bị hỏi bao nhiêu lần trên mỗi việc hoàn thành**. Càng thấp càng tốt, miễn là các quyết định thuộc về bạn vẫn là của bạn.
Hệ đo thêm một số đi kèm: **số quyết định bạn phải lật lại** (văn phòng tự quyết rồi bạn thấy sai). Hai số đối trọng nhau: hỏi ít mà lật nhiều nghĩa là văn phòng tự quyết những thứ không nên; hỏi nhiều mà lật ít nghĩa là hỏi thừa.

Đây là cách nghĩ giống **một ngân sách chú ý**: sự chú ý của bạn là tài nguyên khan hiếm nhất của cả hệ (hơn cả token, hơn cả giờ máy), nên mỗi câu hỏi phải "đáng tiền".

## 2. Ba loại quyết định của bạn

Hệ chia quyết định thành hai kiểu quen thuộc trong kỹ thuật: **cửa một chiều** (đi qua rồi không quay lại được, hoặc quay lại rất đắt) và **cửa hai chiều** (làm sai thì sửa dễ). Chỉ cửa một chiều mới cần bạn.

| Loại | Ví dụ | Ai quyết |
|---|---|---|
| Một chiều | tiêu tiền, xoá dữ liệu, đăng ra ngoài | **bạn**, mỗi lần |
| Định nghĩa đích và gu | mốc đích, ảnh neo, danh sách "không bao giờ" | **bạn**, một lần mỗi mốc hoặc chủ đề |
| Đổi hướng | đổi mốc đích, khai tử một game | **bạn**; khai tử thì văn phòng nêu sẵn một mặc định, bạn im thì làm theo |
| Mọi thứ còn lại (hai chiều) | cách cài, chia mảng, thứ tự, bố cục trong khung gu, thang cân bằng | **văn phòng**, có ghi nhật ký |

Một luật chặn leo thang: văn phòng **không được tự nâng** một việc hai chiều thành một chiều để "xin phép cho chắc", và nghi ngờ thì coi là một chiều. Cả hai hướng sai đều tốn: xem nhẹ thì bạn lật nhiều, xem nặng thì bạn bị hỏi tràn.

Hệ có hai chỗ ép luật này bằng máy chứ không bằng lời nhắc:
- Khi gửi việc, dòng nào trong kế hoạch có kiểu "bạn duyệt / bạn test / bạn chơi" (mà không liên quan tiền hay xoá dữ liệu) thì máy **từ chối**: "bạn chỉ duyệt tiền và xoá dữ liệu; giao cho QA hoặc thiết kế".
- Mảng nào nghe có vẻ cần mắt (xem ảnh, "đẹp", "polish", so cạnh) thì không vào hàng chạy đêm; nó đi theo đường phiếu giao bộ phận, kèm yêu cầu nghiệm thu.

## 3. Nghiệm thu hằng ngày: QA và thiết kế thay bạn

**Phương án đã xét:** mỗi sáng bạn dành 5 phút chọn A/B cho các mục chưa chắc.
**Hệ đang làm:** nghiệm thu hằng ngày do bộ phận QA và thiết kế làm; bạn chỉ vào khi có một neo mới (một chủ đề mới, một mốc mới).
**Vì sao:** bạn đã thôi chơi thử từ giữa tháng 10; hệ phải chạy với đúng thực tế đó chứ không giả định một thói quen bạn không có. Hỏi mỗi sáng làm *tăng* đúng con số cần giảm.
**Cái giá (đây là cái giá thật, không nên giấu):** các giám khảo LLM chấm hình ảnh hiện **chưa dùng được làm cổng**. Phép đo gần nhất cho độ đồng thuận với người chỉ khoảng 67% và tỷ lệ cho qua nhầm 13–35%, trong khi ngưỡng đặt ra là cho qua nhầm không quá 5% và đồng thuận ít nhất 85%.
Nghĩa là với phần *gu*, chuyện "QA/thiết kế nghiệm thu" mới đúng một nửa: máy chưa đủ tin để thay bạn, nên phần gu vẫn đổ về bạn qua kênh neo hiếm hoi. Khi giám khảo LLM cho phần gu chạm được ngưỡng thì gánh này mới nhẹ đi. Và khi nó nhẹ, ngưỡng "cho qua nhầm không quá 5%" cũng cần được đo bằng mẫu đủ lớn (J07, J13).

## 4. Hỏi theo mốc, không hỏi theo đêm

Trong buổi debate, bạn từng nói muốn có một buổi "intake" mỗi tối: 10–15 phút trả lời các câu hỏi mà hệ dự đoán sẽ kẹt trong đêm, để đêm chạy trơn tru.
Ý đó hay ở chỗ *hỏi trước thì rẻ hơn hỏi giữa chừng*. Nhưng chạy mỗi tối thì tự nó phá thước đo ở mục 1: đêm nào cũng hỏi nghĩa là số lần bị hỏi trên mỗi việc xong cao một cách có hệ thống.

**Đề xuất (mặc định nếu bạn im lặng):** giữ ý hay, đổi nhịp. Hỏi trước **một lần khi bắt đầu một mốc hoặc chủ đề mới**, bằng đúng gói năm quyết định ở J10. Đêm bình thường không hỏi.
Phần trong gói mà còn đánh dấu "THIẾU" là việc xin bạn hoặc bộ phận chủ, **không phải** chỗ để agent tự đoán rồi chạy.

| Nhịp hỏi | Mạnh | Yếu |
|---|---|---|
| Mỗi đêm | bắt kẹt sớm | số lần bạn bị hỏi tăng đều; chất lượng câu trả lời xuống dần |
| Mỗi mốc (đề xuất) | hỏi đúng lúc thông tin có giá trị cao nhất; một lần cho cả chuỗi đêm | nếu đầu mốc chưa lường hết, đêm giữa mốc vẫn kẹt, và phải có kênh bất thường |
| Không bao giờ | không phiền | trôi mục tiêu |

Kênh bất thường vẫn tồn tại: một việc cần tiền hoặc xoá dữ liệu thì dừng đúng chỗ đó và đợi bạn, các việc khác tiếp tục.

### Giữa hai mốc: chống trôi mà không hỏi mỗi đêm

Hỏi đầu mốc thì rẻ, nhưng một mốc kéo nhiều đêm và mục tiêu có thể trôi dần. **Đã chốt tối 7/12**:

- Điều kiện phát hành mới phải trích một dòng mục đích hoặc điều cấm trong gói ý định.
- Báo cáo tuần có tỷ lệ token rơi vào mảng nối tới điều kiện của mốc; tụt thì bộ phận thiết kế xem lại kế hoạch, không hỏi bạn.
- Bạn chỉ bị hỏi ở **ba sự kiện**, kèm ảnh đặt cạnh ảnh neo: mốc đạt hết điều kiện máy; một mảng muốn làm được thì phải phạm một điều cấm; thiết kế trả lại cùng một điều kiện hai lần.
- 14 ngày không sự kiện nào thì bạn nhận một bản tóm tắt, bỏ qua được.

**Phương án đã xét:** hỏi theo lịch · hỏi theo sự kiện. **Chọn:** sự kiện. **Vì sao:** số câu hỏi đi theo số chỗ có gì đó để quyết, không theo số ngày. **Cái giá:** trôi chậm, không chạm sự kiện nào, chỉ lộ ở lưới 14 ngày.

**Hiện trạng:** đã vào nhánh chính ngay trong ngày 8/12. Điều kiện mới phải trích dòng gói ý định (máy chỉ kiểm câu trích có thật, không kiểm liên quan); báo cáo tuần tính tỷ lệ token vào mảng nối điều kiện mốc; câu hỏi tới bạn đi qua **một cửa duy nhất** và cửa đó đòi ảnh đặt cạnh ảnh đã duyệt; 14 ngày không sự kiện thì gửi bản tóm tắt. Chưa có số đo nào về việc nó giảm trôi hay không.

## 5. Câu "tiến độ phẳng" có phải sự kiện dừng không?

Một câu bạn còn nợ: nếu nhiều lô liền gộp xong mà không điều kiện phát hành nào chuyển xanh thêm, hệ có nên dừng không?
Mặc định đề xuất (bạn im thì chạy): **không dừng**. Chỉ hiện trong báo cáo tuần và gửi phiếu cho thiết kế xem lại kế hoạch.
Lý do: điều kiện phát hành đổi chậm, một hai đêm phẳng là bình thường; và hiện chưa có phép đo tự động nên "phẳng" có thể chỉ là "chưa ai đo". Chỉ khi có số đo thật thì luật dừng này mới có nghĩa.

## 6. Ba cách tổ chức việc hỏi, so với nhau

| Cách | Mạnh | Yếu |
|---|---|---|
| Hỏi bạn cho chắc | an toàn tưởng tượng | bạn là nút thắt; trả lời qua loa |
| Tự quyết hết, bạn xem báo cáo | nhanh | các quyết định một chiều có thể trượt qua |
| **Phân loại một chiều/hai chiều + QA/thiết kế nghiệm thu + hỏi theo mốc (đang chọn)** | số lần hỏi thấp, vẫn giữ quyền ở đúng chỗ | phần gu chưa tự động hoá được nên gánh vẫn nằm một chỗ |

## 7. Scale

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ: một game | bạn tự chốt mọi thứ, vì chính bạn là QA; vẫn nên ghi lại ba loại quyết định |
| Vừa: vài game (hôm nay) | gói năm quyết định mỗi mốc; QA/thiết kế nghiệm thu; đo "số lần bị hỏi trên mỗi việc xong" |
| Lớn: nhiều game, chủ đề dùng chung | nhãn gu gắn theo chủ đề (không theo game) để công của bạn không nhân theo số game; giám khảo LLM chạm ngưỡng thì mới giảm tiếp |

Một so sánh chi phí đáng nhớ: nếu gu phải gắn theo cặp (game × chủ đề), 10 game × 3 chủ đề tốn ước chừng 40–70 giờ của bạn; gắn theo chủ đề dùng chung thì còn khoảng 8–10 giờ. (Ước tính trong thiết kế gốc, chưa đo.)

## Tự làm thử

1. Ghi lại bạn bị hỏi (bởi đồng nghiệp, bởi công cụ) mấy lần trong hôm nay. Chia vào ba loại ở mục 2. Cái nào lẽ ra không cần là của bạn?
2. Tự tính: nếu một game cần 1 giờ chốt đầu mỗi mốc và mỗi mốc mất khoảng 2 tuần chạy đêm, mỗi đêm bạn bị hỏi bao nhiêu phút trung bình? So với cách "mỗi tối 15 phút".
3. Chọn một quyết định "hai chiều" bạn vẫn hay tự giữ. Nó thực sự có thể sửa lại trong bao lâu, với giá bao nhiêu? Nếu đủ rẻ, bạn có đồng ý để người khác quyết không?
