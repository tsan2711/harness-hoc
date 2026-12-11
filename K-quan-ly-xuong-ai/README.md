# Quản lý một xưởng AI tạo ra sản phẩm có người mua

Tuyến học hoàn chỉnh, 8 chương. Biên soạn ngày 11-12-2026 từ kho `harness-hoc`.

**Đích học:** từ một ý tưởng, lập được quyết định đầu tư có căn cứ; giao việc cho AI, nghiệm thu và kiểm tra liệu hệ thống có tạo giá trị với ít công người hơn không. Kết thúc bằng một hồ sơ quyết định, không bằng việc đọc hết thư viện.

Tuyến này ưu tiên vai trò người quản lý sản phẩm và hệ thống AI. Nó không phải khóa tối ưu engine, khóa làm giàu hay cam kết có thu nhập thụ động. Nếu đích học là tự viết renderer hoặc runtime, hãy chọn `engine-core` thay vì học song song hai tuyến.

## Vì sao cần một tuyến mới

Kho cũ có nhiều bài tốt nhưng đang dùng như thư viện tham khảo hơn là khóa học:

- README gốc chia theo linh kiện kỹ thuật; phần công cụ, nhiều phiên, tổ chức và scale vẫn có bài dự kiến chưa viết.
- `ky-nang-thoi-ai` đổi liên tục giữa CPU, đánh giá AI, game design và marketing; bài tập còn gắn với một game cụ thể.
- `B-bo-nho`, `memory-theo-muc-dich` và `migrate-thuc-chien` đi sâu cùng vùng bộ nhớ; học liên tiếp dễ mất câu hỏi ban đầu.
- `J-niem-tin` có cơ chế và đánh đổi hữu ích, nhưng nhiều chi tiết mô tả hệ thống tại một ngày cụ thể. Hiểu bài không đồng nghĩa biết hệ hiện tại đang chạy ra sao.
- `engine-core` là một hướng chuyên môn sâu riêng. Tạm chưa học nó không có nghĩa kiến thức ấy vô giá trị; chỉ là chưa cần cho quyết định trong tuyến này.

**Chọn học trước:** sản phẩm → khách hàng → kiểm chứng → phân phối → giao việc → nghiệm thu → kinh tế tự động hóa → quyết định đầu tư. Chỉ mở bài sâu khi một quyết định cụ thể đòi hỏi nó.

## Cách đi đến cuối

1. Học theo thứ tự bảng dưới. Mỗi chương chia thành ba buổi: đọc và tự đoán; làm bài tập; đối chiếu và sửa. Mỗi buổi dự kiến 25–40 phút, điều chỉnh theo tốc độ của bạn.
2. Dùng tình huống hư cấu **Xưởng Nhỏ** xuyên suốt. Toàn bộ dữ liệu cần cho bài tập nằm trong bài; không cần game cũ, tài khoản trả phí, thiết bị hay đăng bài công khai.
3. Sao chép [Hồ sơ học](HO-SO-HOC.md) vào nơi ghi chép riêng, ngoài repo public. Mỗi chương điền đúng một mục. Không điền đời tư hoặc số kinh doanh thật vào bản mẫu trong repo.
4. Dừng ở khung “Tự nghĩ” trước khi đọc lời giải. Không cần trả lời chatbot. Hãy tự tính và viết nhận định đầu tiên; AI có thể phản biện sau đó.
5. Chỉ chuyển chương khi đạt tiêu chí cuối bài. Nếu chưa đạt, làm lại chỗ sai, không đọc thêm một chặng khác để né bài tập.
6. Hoàn thành cả 8 mục và bài chuyển giao cuối chương 8 là **học hết tuyến này**. Phát hành được game có doanh thu là mục tiêu công việc tiếp theo, không phải điều kiện để được coi là học xong.

Ước lượng tổng: 10–16 giờ nếu mỗi buổi 25–40 phút; không phải thời hạn bắt buộc. Học một buổi mỗi ngày thì có 24 buổi, không cần chạy nước rút.

## Tám chương, tám năng lực

| Chương | Quyết định học được | Kết quả ghi vào hồ sơ |
|---|---|---|
| [1. Đích đến và giới hạn](01-dich-den-va-gioi-han.md) | Thành công nghĩa là gì, được phép mất bao nhiêu? | Một mục tiêu, ba giới hạn, phép tính hòa vốn |
| [2. Chọn khách hàng và khác biệt](02-khach-hang-va-khac-biet.md) | Lý do nào khiến người chơi chọn sản phẩm? | Một giả thuyết và cách làm nó sai |
| [3. Kiểm chứng sự hấp dẫn](03-kiem-chung-su-hap-dan.md) | Sửa, tiếp tục hay dừng bản thử? | Một phép thử có dữ liệu hành vi |
| [4. Đường đến khách hàng](04-duong-den-khach-hang.md) | Nghẽn ở tiếp cận, thông điệp hay sản phẩm? | Một thử nghiệm phân phối có người phụ trách |
| [5. Giao việc cho AI](05-giao-viec-cho-ai.md) | Giao đến đâu, AI tự quyết gì, khi nào dừng? | Một phiếu việc có kiểm chứng và giới hạn quyền |
| [6. Nghiệm thu và số đo](06-nghiem-thu-va-so-do.md) | Có thực sự xong không, tin kết quả đến đâu? | Một bảng nghiệm thu và so sánh hai cách làm |
| [7. Tự động hóa có đáng không](07-tu-dong-hoa-co-dang-khong.md) | Tự làm, quy trình cố định hay agent? | Tính chi phí, thời gian hoàn vốn, công người |
| [8. Quản lý và quyết định đầu tư](08-quyet-dinh-dau-tu.md) | Dữ liệu mới thay đổi quyết định thế nào? | Quyết định có điều kiện và bài chuyển giao |

## Quy tắc chống loãng

- Mỗi chương có một câu hỏi chính. Phần đọc sâu là tùy chọn, không phải bài tập phát sinh.
- Mọi số trong Xưởng Nhỏ là **dữ liệu dựng để học**, không phải số liệu thị trường, hiệu quả agent hay chính sách cửa hàng.
- Không lấy ngưỡng bài tập áp thẳng vào game thật. Ngưỡng thật phải phụ thuộc chi phí, khách hàng, cách lấy mẫu và quyết định cần đưa ra.
- Không cần thêm phòng ban, hook, dashboard hoặc công cụ mới để học xong. Một tệp ghi chép là đủ.
- Nếu chưa có bằng chứng, ghi “chưa biết” cùng cách tìm ra; không bắt AI điền số cho đủ bảng.

## Đọc bài cũ khi cần, không học lại toàn kho

| Khi vướng | Mở đúng phần |
|---|---|
| Chưa hình dung agent thực thi ra sao | [A01 — vòng lặp](../A-nen/01-vong-lap-agent.md), phần 1–3; ví dụ và giới hạn kỹ thuật trong bài cũ cần kiểm lại theo hệ đang dùng |
| Không phân biệt hoạt động và kết quả | [J02 — đo trước khi sửa](../J-niem-tin/02-do-truoc-khi-sua.md), phần 3–4 |
| Không biết kiểm sản phẩm thật | [J04 — verification](../J-niem-tin/04-verification.md), phần 3–4 |
| Không biết ai được đổi tiêu chí | [J10 — ai sở hữu xong](../J-niem-tin/10-ai-so-huu-xong.md), phần 1–4 |
| Hệ hỏi người quản lý quá nhiều | [J11 — hỏi khi nào](../J-niem-tin/11-hoi-nguoi-khi-nao.md), phần 1 và 4; không sao chép các mặc định quyền từ ví dụ cũ |
| Kế hoạch cứ vượt dự toán | [J12 — kế hoạch là dự báo](../J-niem-tin/12-plan-la-du-bao.md), phần 1–2 |
| Càng nâng harness càng nặng | [G01 — giàn giáo quên tháo](../G-do-tu-nang-cap/01-gian-giao-quen-thao.md), phần 3–5 |

Các liên kết này là nguồn biên soạn nội bộ, không phải xác nhận số đo và hiện trạng trong bài cũ còn đúng hôm nay. Tuyến mới tự đủ nội dung; không yêu cầu đọc hết nguồn để hiểu bài.

**Bắt đầu:** [Chương 1 — Đích đến và giới hạn](01-dich-den-va-gioi-han.md).
