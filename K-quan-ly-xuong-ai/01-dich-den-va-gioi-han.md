# 1. Đích đến và giới hạn: một game cần tạo ra điều gì?

**Bạn đã biết:** chưa cần kiến thức kỹ thuật. Chương này bắt đầu từ quyết định của người chủ.

**Câu hỏi chính:** trước khi xây, cần chốt điều gì để biết có đáng làm tiếp không?

## 1. Câu chuyện

Một nhóm định làm **Xưởng Nhỏ**, game sắp xếp dây chuyền đồ chơi. Họ muốn thu nhập mà không phải trực vận hành mỗi ngày. Agent đề xuất 50 tính năng và lịch làm ba tháng. Bản kế hoạch rất đẹp nhưng chưa nói người chơi nào mua, kiếm bao nhiêu thì đủ, và ai xử lý sự cố sau phát hành.

Lập trình nhanh chưa trả lời được những câu đó. Nếu mục tiêu chỉ là “hoàn thành game”, nhóm có thể thắng về sản xuất mà thua về tiền và thời gian.

Toàn bộ dữ liệu từ đây là dựng để học. Xưởng Nhỏ không đại diện cho một game thật.

## 2. Tự nghĩ — dừng 30 giây

Một game thu 30 triệu nhưng tốn 35 triệu có đáp ứng mục tiêu thu nhập không? Một game lãi 5 triệu nhưng cần chủ làm 100 giờ mỗi tháng thì sao? Thử viết một câu thành công có cả **tiền còn lại** và **công người**.

## 3. Tách bốn thứ thường bị gọi chung là “tiền”

**Doanh thu** là tiền bán được trước các khoản khấu trừ liên quan. **Tiền thực nhận** là tiền về sau những khoản khấu trừ đang tính. **Lãi đóng góp mỗi đơn** là tiền thực nhận trừ chi phí phát sinh thêm vì đơn đó. **Chi phí cố định** là khoản phải bỏ ra cho giai đoạn dù có bán được hay không.

Không dùng một hệ số cửa hàng tưởng tượng làm sự thật. Trong bài này, đề bài cho sẵn:

| Khoản | Giả định học |
|---|---:|
| Giá niêm yết | 120.000 đồng/đơn |
| Tiền thực nhận bình quân sau các khoản khấu trừ đã giả định | 80.000 đồng/đơn |
| Chi phí tăng thêm cho mỗi đơn | 20.000 đồng/đơn |
| Chi phí cố định cho giai đoạn thử | 12.000.000 đồng |
| Công người cho giai đoạn thử | 40 giờ |
| Giá trị quy đổi một giờ công | 150.000 đồng |

Các khoản trên là giả định kế toán giản lược, không phải phí hoặc thuế thực tế của nền tảng nào. Khi làm thật phải liệt kê khoản đã tính, khoản chưa tính và kỳ đo; tránh trừ phí hai lần.

Lãi đóng góp = 80.000 − 20.000 = **60.000 đồng/đơn**. Hòa vốn tiền mặt cho giai đoạn thử cần 12 triệu / 60.000 = **200 đơn**. Tính cả 40 giờ công quy đổi thành 6 triệu thì cần (12 + 6) triệu / 60.000 = **300 đơn**.

Hai kết quả không mâu thuẫn: một câu hỏi là tiền ra có thu hồi được không; câu kia hỏi thời gian đã bỏ vào có được bù theo mức quy đổi đã chọn không. Giờ tiết kiệm được cũng không tự biến thành tiền vào tài khoản.

Quan trọng hơn: 200 đơn là **mức cần**, không phải **số sẽ bán**. Phép chia chưa cung cấp bằng chứng có người mua.

## 4. Ba cách đặt mục tiêu

| Cách | Điểm mạnh | Điểm yếu và lúc gãy |
|---|---|---|
| “Làm xong game hay” | Gợi hướng sáng tạo | Không biết đến đâu dừng, không có giới hạn mất mát |
| “Thu 30 triệu” | Dễ đếm | Có thể mua doanh thu bằng chi phí lớn hơn |
| “Kiểm chứng khách hàng trong ngân sách, sau đó xét lãi và công vận hành” | Gắn quyết định với hậu quả | Phải thừa nhận chưa biết doanh số, không hứa thành công ngay |

Mục tiêu tốt chưa cần dài. Ví dụ: “Trong giai đoạn thử bốn tuần, tìm bằng chứng nhóm khách hàng đã chọn muốn chơi và cân nhắc mua Xưởng Nhỏ; tổng chi không quá 12 triệu, công người không quá 40 giờ. Chỉ mở rộng khi đã xem dữ liệu ở chương 2–4.”

Đây là giới hạn cho tình huống học, không phải khuyến nghị ngân sách của bạn. Chưa chi tiền hay đăng gì ra ngoài khi làm bài.

## 5. Tăng quy mô thì vỡ ở đâu?

Một dự án có thể nhớ giới hạn trong đầu. Vài dự án cần ghi chung cách tính công và tiền để so được. Nhiều dự án cần tách chi phí dùng chung; nếu mỗi game đều coi công cụ dùng chung là miễn phí, cả xưởng có thể lỗ dù bảng từng game trông đẹp.

Mac, Windows, iOS và Android không đổi phép tính. Chúng làm thay đổi khoản chi, thiết bị kiểm thử và công hỗ trợ cần đưa vào giả định.

## 6. Bài tập — điền mục 1 của hồ sơ

Viết mục tiêu giai đoạn thử, ba giới hạn và hai mức hòa vốn bằng lời của mình. Sau đó đổi tiền thực nhận thành **65.000 đồng**, giữ các giả định khác. Tính lại hai mức hòa vốn và viết một điều cần xác minh trước khi sản xuất sâu.

Không cần làm bảng tính hay viết code. Giấy và máy tính cầm tay là đủ.

## 7. Đối chiếu sau khi làm

Lãi đóng góp mới = 45.000 đồng/đơn. Hòa vốn tiền mặt cần làm tròn lên: **267 đơn**. Tính cả công người: **400 đơn**. Việc doanh số cần tăng không chứng minh game thất bại; nó cho thấy độ nhạy với tiền thực nhận. Cần xác minh khả năng tìm khách và mức họ sẵn sàng trả, không đi sửa game cho đủ số tưởng tượng.

**Đạt khi:** bạn tự tính được hai trường hợp, không gọi doanh thu là lợi nhuận, và phân biệt số cần bán với bằng chứng sẽ bán được. Chưa đạt thì tính lại với một đơn trước, rồi nhân lên.

**Giờ bạn biết thêm:** lãi đóng góp, hòa vốn, công người, giới hạn đầu tư.

**Bài sau:** [2. Khách hàng và khác biệt](02-khach-hang-va-khac-biet.md). Nối với kho cũ: nguyên tắc “đích → điều kiện → việc” trong [J10, phần 1–3](../J-niem-tin/10-ai-so-huu-xong.md); chưa cần đọc các cổng triển khai.
