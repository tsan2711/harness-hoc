# 6. Nghiệm thu và số đo: ai kiểm người nói “xong”?

**Bạn đã biết:** phiếu việc xác định kết quả, quyền và bằng chứng; hoàn thành thay đổi chưa chứng minh hiệu quả kinh doanh.

**Câu hỏi chính:** bằng chứng nào đủ cho quyết định nhận việc và tin một cách làm mới?

## 1. Câu chuyện

Agent báo hướng dẫn Xưởng Nhỏ đã tốt hơn, mọi kiểm thử đều xanh. Người kiểm mở bản mới: mũi tên đúng chỗ, thao tác qua được, nhưng người chơi mới vẫn bỏ ở bước thứ hai.

Không nhất thiết ai nói dối. “Đúng phần đã sửa” và “đạt mục tiêu sản phẩm” là hai tầng khác nhau. Người quản lý cần nhận đúng loại bằng chứng, tránh dùng một số xanh để thay cho tất cả.

## 2. Tự nghĩ — dừng 30 giây

Một bản có 100 phép kiểm chức năng đạt và không có người mua; một bản có người mua nhưng hay mất dữ liệu. Hai bản đã xong chưa? Thử chia “xong” thành vài câu hỏi không thể thay thế nhau.

## 3. Bốn tầng nghiệm thu

| Tầng | Điều cần biết | Ví dụ bằng chứng | Không chứng minh được |
|---|---|---|---|
| Đúng chức năng | Quy tắc tính và trạng thái có đúng? | Kiểm logic, trường hợp biên | Người chơi hiểu giao diện |
| Dùng được | Người dùng đi hết đường thao tác? | Mở mới, thao tác thật, log và ghi hình | Game hấp dẫn |
| Hấp dẫn | Đúng người có muốn tiếp tục? | Quan sát như chương 3 | Họ sẵn sàng trả tiền ở giá đã chọn |
| Kinh tế | Có tiền còn lại và công vận hành chấp nhận được? | Giao dịch, chi phí, công theo kỳ | Tương lai chắc chắn lặp lại |

**Nghiệm thu** là quyết định nhận đầu ra dựa trên tiêu chí đã chốt. **Đánh giá một cách làm** là chạy nó trên tập việc đại diện rồi so với cách cũ. **Mốc so sánh ban đầu** là số của cách cũ với cùng cách đo.

Người làm được sửa cách thực hiện; không tự hạ tiêu chí để được nhận. Nếu tiêu chí sai thật, đề xuất thay đổi và nêu hệ quả để bên có quyền quyết. Với phần chủ quan như hấp dẫn, cho thêm một model đọc báo cáo không thay được hành vi người chơi thật.

## 4. So hai cách làm trên cùng việc

Đề bài dựng: 20 phiếu việc nhỏ, đều đã được bên kiểm độc lập xác nhận kết quả. Cùng đầu vào, cùng tiêu chí và giới hạn cho hai cách A, B:

| Kết quả ghép theo từng việc | Số việc |
|---|---:|
| Cả A và B đạt | 15 |
| Chỉ A đạt | 1 |
| Chỉ B đạt | 3 |
| Cả hai không đạt | 1 |

A đạt 16/20 = **80%**, B đạt 18/20 = **90%**. Chênh lệch quan sát là **10 điểm phần trăm**, không phải bằng chứng B luôn tốt hơn 10% trong mọi việc. Chỉ bốn việc cho kết quả khác nhau; mẫu nhỏ và có thể chưa đại diện cho việc dài, khó hoặc ngoại lệ.

Tổng phí thử A là 100.000 đồng, B 160.000 đồng. Phí trên một việc đạt lần lượt **6.250 đồng** và khoảng **8.889 đồng**. Công người sửa/kiểm của A là 30 phút, B 18 phút cho cả tập. B đắt tiền công cụ hơn nhưng ít công người hơn trong lần đo. Muốn chọn phải đối chiếu mục tiêu chương 1, không chỉ nhìn tỷ lệ đạt.

## 5. Ba cách tạo niềm tin

| Cách | Ưu | Nhược | Điểm gãy |
|---|---|---|---|
| A. Tin báo cáo tự chấm | Nhanh | Người làm và người chấm cùng thiên kiến | Đầu ra hoặc tiêu chí sai mà vẫn xanh |
| B. Chạy lại tiêu chí trên sản phẩm và lấy mẫu kiểm độc lập | Có thể truy nguồn, phát hiện sai thật | Tốn công kiểm và có giới hạn phủ | Bộ kiểm bỏ sót loại lỗi mới |
| C. Nhờ nhiều model bỏ phiếu | Có thêm góc nhìn | Đồng thuận không bảo đảm đúng, có thể cùng sai | Cùng thiếu bằng chứng hoặc cùng hiểu nhầm |

B là nền; C có thể hỗ trợ đọc và tìm điểm cần soi, chưa đủ thay kiểm thực tế. Để bảo vệ phép đánh giá, giữ một nhóm trường hợp chưa dùng khi chỉnh cách làm. Nếu liên tục sửa theo đúng 20 câu, kết quả có thể chỉ phản ánh học thuộc bài kiểm.

## 6. Kiểm chính bộ kiểm

Giả sử trên 10 trường hợp đã biết sự thật: có 4 lỗi thật, 6 trường hợp tốt. Bộ kiểm bắt được 3 lỗi thật, bỏ lọt 1; đồng thời báo lỗi nhầm 2 trường hợp tốt.

- Tỷ lệ bỏ lọt trong lỗi thật = 1/4 = **25%**.
- Tỷ lệ báo nhầm trong trường hợp tốt = 2/6 ≈ **33,3%**.
- Trong 5 lần bộ kiểm báo lỗi, có 2 lần báo nhầm: 2/5 = **40%**. Đây là câu hỏi khác, có mẫu số khác.

Người quản lý cần biết lỗi nào đang đo và mẫu số là gì. Bộ kiểm bắt quá nhiều nhầm có thể kéo công người tăng; bộ kiểm bỏ lọt có thể đẩy lỗi tới khách hàng. Mười trường hợp chỉ là bài tập tính, chưa đủ xác nhận độ tin cậy vận hành.

## 7. Bài tập, scale và nền tảng

Một việc kiểm trên đầu ra thật. Nhiều loại việc cần tách nhóm, tránh việc dễ che việc khó. Nhiều nền tảng cần bằng chứng từ nơi mục tiêu: Mac hoặc Windows chạy được không xác nhận bản Android/iOS chạy được.

Điền mục 6: bốn tầng nghiệm thu; phép tính A/B; có đổi sang B toàn bộ ngay không; cần dữ liệu gì thêm; tính lại ba tỷ lệ bộ kiểm ở phần 6 trước khi xem lời giải.

## 8. Đối chiếu sau khi làm

Chưa đủ căn cứ thay toàn bộ. Có thể thử B trong phạm vi nhỏ, giữ trần phí và kiểm độc lập, thêm việc mới đại diện cho phần khó. Nếu mục tiêu ưu tiên công người, B có tín hiệu đáng thử; nếu ngân sách rất chặt thì cái giá công cụ cần cân lại. “Chưa kết luận toàn hệ” không đồng nghĩa không được thực hiện thử nghiệm nhỏ.

**Đạt khi:** tính đúng mẫu số, nói rõ bằng chứng xác nhận tầng nào, biết kiểm lại bộ kiểm và không gọi mẫu 20 việc là bảo đảm. Chưa đạt thì viết lại mỗi tỷ lệ thành câu “trong số … có …”.

**Giờ bạn biết thêm:** nghiệm thu nhiều tầng, đánh giá có mốc cũ, tỷ lệ ghép theo việc, bỏ lọt/báo nhầm, trường hợp chưa thấy.

**Bài sau:** [7. Tự động hóa có đáng không](07-tu-dong-hoa-co-dang-khong.md). Đọc sâu: [J02, phần 3–4](../J-niem-tin/02-do-truoc-khi-sua.md), [J04, phần 3–4](../J-niem-tin/04-verification.md). Các số dựng ở đây không lấy từ số đo hệ thống trong bài cũ.
