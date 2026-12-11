# 7. Tự động hóa có đáng không: tính cả công sửa hệ thống

**Bạn đã biết:** cách làm có tỷ lệ đạt cao hơn có thể đắt hơn; cần đo công người bên cạnh phí công cụ.

**Câu hỏi chính:** nên tự làm, dùng quy trình cố định hay cho agent tự xử lý?

## 1. Câu chuyện

Mỗi tuần nhóm Xưởng Nhỏ phải gom số liệu và lập báo cáo. Người quản lý muốn “tự động hết” để có thời gian. Agent đề nghị xây một hệ gồm nhiều vai, bộ nhớ dài hạn và tự review. Một người khác đề nghị một chương trình gom bảng theo mẫu cố định.

Cả hai đều là tự động hóa. Cách đáng làm phụ thuộc công việc lặp bao nhiêu, đầu vào đổi thế nào, sai ở đâu và chi phí bảo trì. Tự động nhiều không tự đồng nghĩa được tự do nhiều.

## 2. Tự nghĩ — dừng 30 giây

Bạn bỏ 20 giờ xây một hệ tiết kiệm nửa giờ mỗi tuần. Sau một tháng bạn đã có thêm thời gian chưa? Nếu công sửa lỗi chưa được tính vào nửa giờ, kết luận sẽ lệch theo hướng nào?

## 3. Ba phương án, cùng một khối lượng

**Quy trình cố định** là các bước đã định trước: đọc bảng, tính số, điền mẫu, báo lỗi khi thiếu dữ liệu. **Agent tự chọn bước** có thể xử lý ngoại lệ linh hoạt hơn nhưng cần giới hạn và nghiệm thu.

Phân biệt này dựa trên [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents), phần “What are agents?” và “When (and when not) to use agents”. Nguồn khuyên xét đánh đổi chất lượng với độ trễ và chi phí; các phép tính dưới đây là ví dụ do khóa học dựng, không phải số đo của nguồn.

Dữ liệu sau là ước tính dựng, không phải đo phần mềm thật. Công mỗi tuần **đã gồm kiểm, sửa lỗi và bảo trì bình quân**. Công xây ban đầu chỉ quy đổi thời gian, chưa có khoản trả tiền mặt riêng cho người xây. Phí tiền mặt gồm công cụ và hạ tầng giả định cho đúng việc này.

| Phương án | Công xây ban đầu | Công người/tuần | Phí tiền mặt/tuần |
|---|---:|---:|---:|
| A. Tiếp tục làm tay có công cụ sẵn | 0 giờ | 1 giờ | 300.000 đồng |
| B. Quy trình cố định | 8 giờ | 45 phút | 150.000 đồng |
| C. Agent tự xử lý ngoại lệ | 20 giờ | 30 phút | 400.000 đồng |

Tất cả phải đạt cùng tiêu chí chất lượng. Nếu C cần thêm người chữa kết quả mà chưa tính, bảng không còn so công bằng. Nếu B không xử lý được dữ liệu thật, không được chọn chỉ vì con số đẹp.

## 4. Tính theo hai loại lợi ích

Trong bốn tuần, tổng công A = **4 giờ**; B = 8 + 4 × 0,75 = **11 giờ**; C = 20 + 4 × 0,5 = **22 giờ**. Tiền mặt tương ứng **1,2 triệu**, **0,6 triệu**, **1,6 triệu**. Ngắn hạn, B giảm tiền công cụ nhưng chưa trả lại thời gian đã xây.

**Hoàn vốn thời gian** hỏi khi tổng giờ người của cách mới bắt kịp cách cũ. B tiết kiệm 0,25 giờ/tuần: 8 / 0,25 = **32 tuần** để bằng A. C tiết kiệm 0,5 giờ/tuần: 20 / 0,5 = **40 tuần**. Chỉ đúng nếu khối lượng và công bảo trì giữ như giả định.

Quy đổi giờ công 150.000 đồng như chương 1, chi phí kinh tế lặp mỗi tuần:

- A: 300.000 + 1 × 150.000 = **450.000 đồng**.
- B: 150.000 + 0,75 × 150.000 = **262.500 đồng**, thêm công xây quy đổi **1,2 triệu** ban đầu.
- C: 400.000 + 0,5 × 150.000 = **475.000 đồng**, thêm công xây quy đổi **3 triệu** ban đầu.

B tiết kiệm kinh tế 187.500 đồng/tuần so với A; 1,2 triệu / 187.500 = **6,4 tuần**, tức sang tuần thứ 7 nếu chỉ tính số tuần nguyên. C vừa có công xây vừa có chi phí kinh tế lặp cao hơn A nên **không hoàn vốn kinh tế trong giả định này**.

Vì sao B hòa vốn kinh tế sớm hơn thời gian? Nó còn tiết kiệm tiền mặt mỗi tuần. Đừng gọi 6,4 tuần là thời điểm đã lấy lại tám giờ đã bỏ ra. Hai câu hỏi dùng hai đơn vị khác nhau.

## 5. Chọn gì và khi nào đổi?

| Chọn | Hợp khi | Điểm mạnh | Điểm gãy |
|---|---|---|---|
| A | Việc sắp hết, đầu vào chưa ổn định | Không tốn công xây | Công tăng đều khi khối lượng tăng |
| B | Các bước lặp ổn định, thời gian dùng đủ dài | Dễ đo và kiểm, phí thấp trong đề bài | Ngoại lệ nhiều làm công sửa tăng |
| C | Ngoại lệ có giá trị, agent đã được kiểm | Linh hoạt, có thể giảm công trực tiếp | Phí và công bảo trì ăn hết lợi ích |

Nếu chỉ còn bốn tuần và thời gian người chủ là giới hạn cứng, A có lý. Nếu việc ổn định kéo dài và muốn giảm chi phí kinh tế, B đáng cân nhắc. C chưa có căn cứ trong bảng này; có thể đổi quyết định nếu khối lượng lớn hơn hoặc nó giảm ngoại lệ tốt hơn bằng số đo thật.

Không dùng giờ “tiết kiệm dự kiến” mãi mãi. Sau một giai đoạn, so ước tính với thực tế. Một quy tắc hoặc công cụ sinh ra để bù điểm yếu đã hết cần được thử bỏ từng phần, giữ khả năng quay lại; không tháo hàng loạt rồi mất dấu nguyên nhân.

## 6. Scale và nền tảng

Một báo cáo chưa cần nhiều agent. Nhiều báo cáo dùng chung nguồn có thể dùng lại chương trình; phải tính phần công dùng chung, không nhân toàn bộ chi phí xây cho từng báo cáo. Dữ liệu và định dạng đổi nhiều làm giả định bảo trì mất hiệu lực.

Mac/Windows khác cách chạy công cụ và đường dẫn; iOS/Android có giới hạn môi trường riêng. Chỉ tính tiết kiệm cho nơi quy trình thực sự chạy và đã được kiểm, không coi chuyển nền tảng là miễn phí.

## 7. Bài tập — điền mục 7 của hồ sơ

Tự tính các số trước khi đọc phần 4. Sau đó đổi công bảo trì B thành **90 phút/tuần**. B có còn tiết kiệm thời gian so với A không? Với giá trị giờ công không đổi, B có còn tiết kiệm kinh tế không? Chọn phương án cho kỳ bốn tuần và giải thích điều kiện thay đổi lựa chọn.

## 8. Đối chiếu sau khi làm

B mới tốn 8 + 4 × 1,5 = **14 giờ** sau bốn tuần; không có hoàn vốn thời gian vì mỗi tuần còn tốn nhiều hơn A. Chi phí kinh tế lặp = 150.000 + 1,5 × 150.000 = **375.000 đồng**. Vẫn thấp hơn A 75.000 đồng/tuần; bù 1,2 triệu công xây sau **16 tuần**. Một phương án có thể giảm chi phí kinh tế mà làm mất thêm thời gian, nên phải giữ cả hai giới hạn.

**Đạt khi:** không nhầm hoàn vốn tiền/quy đổi với hoàn vốn giờ; có tính công kiểm và bảo trì; biết trường hợp không nên tự động hóa. Chưa đạt thì viết đơn vị sau từng phép tính.

**Giờ bạn biết thêm:** chi phí tổng, hoàn vốn thời gian, hoàn vốn kinh tế, độ nhạy với bảo trì.

**Bài sau:** [8. Quyết định đầu tư](08-quyet-dinh-dau-tu.md). Đọc sâu: [J12, phần 1–2](../J-niem-tin/12-plan-la-du-bao.md) và [G01, phần 3–5](../G-do-tu-nang-cap/01-gian-giao-quen-thao.md).
