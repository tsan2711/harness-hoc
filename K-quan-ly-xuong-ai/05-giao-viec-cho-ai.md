# 5. Giao việc cho AI: để người quản lý không phải làm lại

**Bạn đã biết:** cần một thử nghiệm cụ thể thay vì chỉ sản xuất thêm nội dung.

**Câu hỏi chính:** một người hoặc agent mới nhận việc cần biết gì để làm đúng mà không hỏi liên tục?

## 1. Câu chuyện

Người quản lý giao “sửa hướng dẫn Xưởng Nhỏ cho dễ hiểu”. Agent thêm đoạn video dài và chấm mình đã xong. Nhóm kiểm thấy bản thử lớn hơn, người chơi vẫn không biết kéo đồ vật nào đầu tiên.

Lời giao việc chưa nêu vấn đề quan sát, kết quả cần thay đổi và cách kiểm. “Dễ hiểu” là đích đáng muốn, nhưng chưa phải hợp đồng làm việc đủ rõ.

## 2. Tự nghĩ — dừng 30 giây

Nếu agent hỏi “dùng mũi tên hay bàn tay?”, bạn có thực sự cần chọn không? Còn nếu nó hỏi “được mua một gói hoạt ảnh không?”, ai quyết? Thử phân biệt thay đổi đảo ngược được trong phạm vi với thay đổi quyền và ngân sách.

## 3. Hiểu đủ cơ chế để giao đúng

**Model** tạo đề xuất từ ngữ cảnh được cấp. **Agent** kết hợp model với chương trình có thể đọc dữ liệu và thực thi công cụ. **Harness** là phần bao quanh quản lý vòng làm việc, dữ liệu, công cụ và quyền. Viết “không vượt ngân sách” trong lời nhắc chưa chứng minh hệ thực sự ngăn được vượt; cần cơ chế giới hạn và ghi nhận thực tế.

**Ngữ cảnh** là dữ liệu agent đang được cung cấp trong lần làm việc. Agent khác hoặc phiên mới có thể không thấy đầy đủ cuộc trò chuyện trước. Vì vậy phiếu việc phải mang được mục đích, nguồn và điều kiện kiểm; không chỉ ghi “làm như đã bàn”.

**Phụ thuộc** là thứ cần có trước khi làm phần khác. Sửa bản hướng dẫn xong mới quay clip bản mới. Nếu chạy hai việc ấy đồng thời mà không chỉ phiên bản, clip có thể ghi bản cũ. **Quyền** nói được phép làm gì; **năng lực** nói làm được tốt đến đâu. Hai thứ này khác nhau.

Nguồn kỹ thuật để đối chiếu: [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents), mục phân biệt quy trình định sẵn với agent tự chọn bước. Bài xuất bản năm 2024 và có lưu ý công cụ đã đổi; ở đây chỉ dùng phân biệt kiến trúc, không lấy hướng dẫn cài đặt cũ làm mặc định. Kiểm nguồn ngày 11-12-2026.

## 4. Một phiếu việc đủ dùng

Ví dụ học, không phải lệnh chạy trên dự án thật:

> **Mục đích:** người chơi mới nhận ra vật đầu tiên cần kéo, không cần người quan sát chỉ cách. Quan sát nguồn: 6/10 người cần giúp hoặc không hoàn thành ở lượt đầu; xem ghi chú từng trường hợp trước khi sửa.
>
> **Phạm vi:** sửa chỉ dẫn ở bước kéo đầu tiên. Giữ vòng chơi, số máy và độ khó. Không thêm video, không đổi hệ thống mua bán.
>
> **Đầu vào:** bản thử v0.1 và nhật ký quan sát đã ẩn thông tin riêng. **Đầu ra:** bản v0.2, mô tả thay đổi, đoạn ghi thao tác từ mở mới tới qua bước đầu.
>
> **Kiểm:** người kiểm độc lập mở lại từ trạng thái chưa chơi, thực hiện thao tác đúng và thử kéo sai; không lỗi, không che vùng kéo. Chỉ dẫn biến mất sau khi hoàn thành. Bằng chứng phải gắn phiên bản.
>
> **Giới hạn:** tối đa 4 giờ công quy đổi của giai đoạn thử; không mua công cụ, không đăng công khai, không xóa dữ liệu. Đây là trần giả định trong bài học, không phải trần được hệ thật cưỡng chế.
>
> **Tự quyết:** cách biểu diễn chỉ dẫn trong phạm vi, tổ chức mã và tài liệu. **Dừng và báo:** cần quyền mới, không tái hiện được lỗi hoặc hết trần. Báo điều đã làm và chưa biết; không tự nới tiêu chí.
>
> **Bàn giao:** ghi cách mở bản, kiểm đã chạy và kết quả. Chưa tuyên bố người chơi thích hơn; việc đó cần đợt quan sát mới.

Lưu ý quan trọng: kiểm kỹ thuật ở đây chỉ xác nhận chỉ dẫn hoạt động. Nó chưa xác nhận “không cần người giúp” trên người mới. Phiếu kết nối một thay đổi có thể kiểm với phép thử chương 3, không tráo hai việc làm một.

## 5. Ba cách tổ chức thực hiện

| Cách | Ưu | Nhược | Điểm gãy |
|---|---|---|---|
| A. Chủ chỉ từng bước | Kiểm soát trực tiếp | Công chủ cao | Mọi lựa chọn nhỏ đều chờ |
| B. Giao kết quả, phạm vi và bằng chứng | Người nhận tự chọn cách làm | Cần đầu vào rõ và người kiểm | Người nhận tự định nghĩa lại “xong” |
| C. Nhiều agent làm song song | Có lợi khi việc độc lập | Công giao nhận, xung đột, ghép kết quả | Cùng sửa một chỗ hoặc dùng đầu vào chưa xong |

Với một bước hướng dẫn, B thường đủ cho tình huống này. Chưa có dữ kiện cho thấy thêm ba agent sẽ tiết kiệm tổng công. Số người làm đồng thời không phải thước đo năng suất cuối cùng.

## 6. Scale và nền tảng

Một việc cần một phiếu gọn. Nhiều việc cần mã phiên bản, chủ sở hữu và thứ tự phụ thuộc. Nhiều phiên cần tách vùng sửa và kiểm khi ghép; mỗi agent tự kiểm xanh chưa chứng minh bản ghép xanh.

Trên Mac/Windows, ghi đúng cách mở và lệnh cho môi trường đó. Với iOS/Android, phân biệt bản cài, thiết bị và quyền cần thiết. Cùng một lời giao không làm bốn môi trường tự tương đương.

## 7. Bài tập — điền mục 5 của hồ sơ

Viết phiếu cho việc “chuẩn bị hai bản giới thiệu để thử thông điệp” ở chương 4. Yêu cầu đầu ra có thể kiểm khi chưa đăng ra ngoài. Nêu một phụ thuộc, quyền tự quyết, điều cần xin phép và điều kiện dừng. Không chép phiếu hướng dẫn rồi đổi mỗi tên.

## 8. Đối chiếu sau khi làm

Phiếu tốt yêu cầu hai bản cùng định dạng, cùng gameplay và khác đúng thông điệp cần thử; ghi giả thuyết mỗi bản; kiểm không dùng hình không có quyền; giao bản nháp và kế hoạch đo. Phụ thuộc là bản gameplay nguồn đã xác định phiên bản. Công bố và liên hệ bên ngoài cần quyền cụ thể; hoàn thành nháp không tự cho phép đăng.

**Đạt khi:** người nhận mới biết làm gì, không làm gì, nộp gì và ai kiểm; không hứa hiệu quả thị trường trước thử. Chưa đạt thì nhờ AI chỉ ra câu nào trong phiếu còn có hai cách hiểu, rồi bạn tự sửa.

**Giờ bạn biết thêm:** model/agent/harness, ngữ cảnh, phụ thuộc, phạm vi và quyền.

**Bài sau:** [6. Nghiệm thu và số đo](06-nghiem-thu-va-so-do.md). Đọc sâu tùy chọn: [A01, phần 1–3](../A-nen/01-vong-lap-agent.md) và [J10, phần 1–4](../J-niem-tin/10-ai-so-huu-xong.md).
