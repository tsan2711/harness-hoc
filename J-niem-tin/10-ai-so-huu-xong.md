# J10 — Ai định nghĩa "xong", và làm sao thước đo không trôi

> Cần đọc trước: J02 (Goodhart), J06 (quyền kiếm được), J08 (bản đồ).
> Đối chiếu với code và tài liệu của một monorepo game không công khai, 2026-12-07; kiểm lại hai chỗ hở ngày 2026-12-08.

## Chuyện mở đầu

Mục tiêu "frame time dưới 16 ms trên máy tầm trung" mãi không đạt. Đêm nọ một commit tên "tối ưu" lặng lẽ đổi ngưỡng trong bộ kiểm từ 16 thành 22. Mọi thứ xanh. Báo cáo sáng ghi "đạt".
Không ai nói dối; người (hay agent) làm chỉ thấy một con số đỏ chắn đường và gỡ nó đi. Bài này nói cách để chuyện đó không xảy ra mà không phải bắt bạn đọc từng commit.

## Dừng 30 giây

Trong team của bạn, ai được sửa ngưỡng FPS trong bộ kiểm hiệu năng mà không cần review của ai?
Rồi đổi chủ ngữ: nếu "người đó" là một agent chạy lúc 3 giờ sáng và chỉ được thưởng bằng việc con số chuyển xanh, câu trả lời của bạn có đổi không?

---

## 1. Ba tầng, ba chủ khác nhau

Đừng hỏi "ai sở hữu định nghĩa xong" như thể chỉ có một thứ. Có ba thứ chồng lên nhau, và mỗi thứ có người sở hữu khác:

| Tầng | Là gì | Ai quyết |
|---|---|---|
| Ý định | game này hướng tới cái gì, gu ra sao, ranh giới ở đâu | **bạn**, rất ít lần |
| Điều kiện phát hành | "xong mốc" = danh sách những phép đo nào xanh | văn phòng đề xuất, máy kiểm, bộ phận khác nhận |
| Việc | các mảng sinh ra để làm xanh những điều kiện còn đỏ | agent |

Chữ "trôi mục tiêu" xảy ra khi tầng giữa bị tầng dưới viết lại: agent đổi thước đo để việc của mình trông xong. Cả bài này là về việc chặn đúng chỗ đó.

## 2. Tầng trên cùng: gói ý định, năm quyết định

Cách tiết kiệm sức bạn nhất là: bạn không duyệt sản phẩm, bạn chỉ chốt năm thứ, một lần cho mỗi mốc hoặc chủ đề:

1. **Mốc đích** và điều kiện đạt, kèm KPI.
2. **Đường cắt phạm vi:** cái gì có trong bản này, cái gì không.
3. **Gu theo chủ đề:** chọn một trong tối đa ba ứng viên hình ảnh, năm đến mười ảnh neo, tối đa mười điều "không bao giờ". Làm theo *chủ đề*, không theo game: game thứ hai dùng lại chủ đề cũ thì không cần chấm lại.
4. **Nền tảng và hạng máy đích.** Từ đó ngân sách hiệu năng cụ thể do văn phòng suy ra.
5. **Điều kiện dừng hoặc xoay hướng.**

Thiết kế có một kỷ luật đáng học: gói này **chỉ trỏ** tới các file đã có, không chép lại. Hai nơi cùng ghi một sự thật là lỗi, vì sớm muộn chúng lệch nhau.
Ước tính công của bạn: 20–30 phút để sửa bản nháp đầu, cộng khoảng 40–60 phút cho chủ đề đầu tiên (đây là ước tính, chưa đo).

## 3. Tầng giữa: danh sách điều kiện phát hành

Mỗi game có, cho từng **mốc** (demo, soft launch, bản 1.0), một danh sách điều kiện. Mỗi điều kiện gồm:

- mã ngắn và **nhóm** (chức năng, hiệu năng, nội dung, onboarding, store/build, gu);
- **lệnh kiểm** chạy bằng máy (thoát mã 0 là đạt), hoặc ghi rõ "THIẾU: vì sao" nếu chưa có;
- **ngưỡng** bằng số;
- **ai chấm**: "máy", hoặc một bộ phận (QA, thiết kế), và **không bao giờ là bạn**.

Mốc phát hành bắt buộc phủ đủ năm nhóm đầu. "Đạt" nghĩa là **ba điều kiện độc lập cùng đúng**: mọi điều kiện xanh; mọi điều kiện đều đã có lệnh máy; đủ năm nhóm. Ba điều kiện tách rời vì mỗi cái chặn một kiểu lách: xanh trên giấy (chưa có lệnh máy), xanh hết vì bỏ bớt nhóm khó.

Kế hoạch được sinh từ đây: **việc = điều kiện đang đỏ hoặc chưa có lệnh đo**. Điều kiện thiếu lệnh thì mảng đầu tiên là "viết cách đo". Mảng làm tính năng mà không nêu mã điều kiện nào đang đỏ thì máy từ chối lúc gửi ("không điều kiện, không việc").

**Chỗ hở thật:** trạng thái xanh/đỏ của từng điều kiện nằm ở một bảng hoàn thiện **ghi tay**, chưa có gì tự chạy phép đo. Game đang thử hiện 0/10 xanh cho mốc soft launch; con số đó nghĩa là *chưa đo*, không phải *trượt*.
Lần chạy thử đầu tiên cũng lộ một chuyện nhỏ nhưng đau: nhiều lệnh kiểm viết trong cấu hình game sai cú pháp (gọi tên game như một đối số mà công cụ không nhận), nếu máy gọi nguyên văn thì chạy không nổi. Nghĩa là danh sách có đó, nhưng "đo được" mới là một nửa.
**Tới 8/12:** bước kiểm lúc commit để lệnh đo mới viết hoặc đổi phải đúng cú pháp (không cần mở Unity) đã vào nhánh chính, và tám lệnh sai cũ đã được sửa. Chỉ kiểm cú pháp: lệnh đúng cú pháp vẫn có thể đo sai thứ, và còn hai lệnh trỏ vào một script chưa tồn tại.

## 4. Luật một chiều: chặn đúng chỗ trôi

Đây là phần cơ chế. Mỗi lần ai đó sửa cấu hình game và commit, một bước kiểm (chạy trong pre-commit) so danh sách điều kiện **mới** với bản **đã commit trước đó**:

- **Tự do:** thêm điều kiện mới; thêm điều kiện vào mốc; điền lệnh vào điều kiện đang "THIẾU".
- **Phải có dòng ghi thay đổi mới, với tên một bộ phận khác nhận:** xoá điều kiện; bỏ khỏi mốc; **đổi ngưỡng**; đổi lệnh kiểm của điều kiện đã có lệnh; đổi nhóm; hạ người chấm.
  "Bộ phận khác" nghĩa là khác bộ phận chủ của game, phải là bộ phận có thật, và không được ghi là bạn.

Đây là cơ chế **ratchet**: bánh cóc, chỉ quay một chiều, mọi bước ngược cần người thứ hai.

**Một chỗ code khác với cách người ta hay mô tả.** Mô tả thường nói "siết thì tự do, nới thì cần người khác". Code thì chặn *mọi* thay đổi ngưỡng của điều kiện đã chốt, cả siết lẫn nới: nó chỉ so hai chuỗi có bằng nhau không, không "hiểu" hướng nào khó hơn.
Lý do hợp lý: "16 → 12 ms" là siết nhưng "60 → 45 FPS" là nới, và bước kiểm không biết đơn vị. Cái giá: đôi khi siết thật sự cũng phải xin một bộ phận khác gật. Chấp nhận được vì tần suất thấp, và đơn giản thì khó lách hơn thông minh.
(Ngoại lệ nhỏ: đổi người chấm *từ* "máy" sang người thì không bị chặn, vì đó là đổi sang kiểm kỹ hơn.)

**Chỗ hở:** bánh cóc chỉ canh *thay đổi sau khi chốt*. Bản định nghĩa ban đầu do chính văn phòng viết, chưa có ai độc lập đọc lại. Điều kiện viết quá dễ từ đầu thì ratchet giữ nguyên cái dễ đó.
Cũng vì "thêm là tự do" nên mục tiêu từng trôi được theo đường thêm. Từ 8/12 điều kiện mới phải trích một dòng mục đích hoặc điều cấm trong gói ý định (J11). Máy chỉ kiểm câu trích có thật, không kiểm điều kiện có thật sự phục vụ dòng đó.

## 5. Phương án đã bỏ: agent tự đổi thước đo

Trong buổi debate, bạn nói rõ muốn agent chuyên môn cao hơn có thể sửa cả tầng thước đo mà không cần bạn can thiệp, miễn giữ mục tiêu chung.
Phương án đề xuất theo hướng đó: cho agent tự sửa thước đo nếu qua năm phép kiểm máy. Một phép là "thước mới phải khớp với các lần bạn đã chấm trước đây".

**Vì sao bỏ:** phép kiểm đó cần *dữ liệu chấm của bạn*, mà bạn đã thôi chấm, nên nó không có gì để so. Một cơ chế an toàn dựa vào nguồn dữ liệu không còn được tạo ra thì chỉ là cái vỏ.
Bánh cóc không cần dữ liệu đó; nó chỉ cần hai bên khác nhau. Nguyên lý quen thuộc: **không ai tự duyệt pull request của chính mình**.

Hai yêu cầu của bạn vẫn đủ: agent *có thể đề xuất* đổi (kể cả nới) và bộ phận khác *quyết* mà bạn không phải can thiệp. Cái bỏ đi là quyền tự duyệt, không phải quyền đề xuất.

## 6. Ba cách, so với nhau

| Cách | Mạnh | Yếu |
|---|---|---|
| A. Bạn giữ mọi thước đo | không thể trôi | bạn thành nút thắt; hết cách quy mô |
| B. Agent tự đổi nếu qua phép kiểm | không chờ ai | phép kiểm dựa vào dữ liệu không còn; dễ thành "Goodhart ở cấp thước đo" |
| C. Một chiều + bộ phận khác nhận (đang dùng) | rẻ, không cần dữ liệu, khó lách | đôi khi chờ; định nghĩa ban đầu chưa ai kiểm độc lập |

## 7. Scale

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ: một game, một người | danh sách điều kiện ghi tay, bạn tự giữ kỷ luật; ratchet là tự nhắc mình |
| Vừa: vài game, vài bộ phận (hôm nay) | danh sách theo mốc trong cấu hình, bước kiểm một chiều ở pre-commit, trạng thái ghi tay |
| Lớn: nhiều game | chạy phép đo tự động để trạng thái không còn ghi tay; QA lấy mẫu để kiểm định nghĩa ban đầu |

## Tự làm thử

1. Mở bộ kiểm hiệu năng của một dự án Unity của bạn. Liệt kê ba con số mà ai đó có thể nới mà không ai biết. Với mỗi con số, nghĩ xem "bộ phận khác" nào hợp lý để gật.
2. Vì sao bước kiểm không phân biệt được "siết" với "nới" một ngưỡng? Thử viết ra ba loại ngưỡng mà chiều "khó hơn" khác nhau (lớn hơn tốt, nhỏ hơn tốt, "khớp đúng một giá trị").
3. Thử định nghĩa "xong demo" cho một game của bạn bằng đúng năm nhóm. Nhóm nào bạn lúng túng nhất không có cách đo?
