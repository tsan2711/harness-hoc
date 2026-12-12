# J13 — Kế hoạch sửa tiếp theo, và vì sao theo thứ tự đó

> Cần đọc trước: J08 (bản đồ), J09–J12 (từng chỗ hở). Đọc cuối cùng của chặng J.
> Kết quả đo đầu tiên (tối 2026-12-07) lấy từ hai phép đo độc lập của chính buổi debate; chỗ nào mẫu nhỏ thì ghi rõ.
> **Cập nhật 2026-12-08:** xem mục "Một ngày sau" ngay dưới.

## Chuyện mở đầu

Sau một buổi debate dài, danh sách "việc nên làm" có hơn một chục mục: đổi người chấm, bật luật kẹt, thêm đồng hồ đo mốc, sửa lỗi dựng chỗ làm… Cả mười hai mục đều nghe hợp lý.
Làm cả mười hai cùng lúc là cách chắc chắn nhất để không biết cái nào có tác dụng. Bài này nói cách xếp thứ tự để mỗi bước *đo được* trước khi bước sau bắt đầu.

## Dừng 30 giây

Nếu bạn chỉ làm được một việc trong tuần để biết hệ này có đáng tin không, bạn chọn việc gì?
Thử chọn trước khi đọc. Gợi ý để tự phản biện: việc bạn chọn là một phép *đo*, hay một phép *sửa*?

---

## Một ngày sau: năm việc chen lên trước

Tối 7/12, sau khi bài này viết xong, chủ dự án chốt thêm năm việc. Chúng đi trước sáu bước bên dưới vì là sửa chỗ **thước đo không chạy được**. Kiểm lại trong code sáng 8/12:

| Việc | Hiện trạng |
|---|---|
| Ước tính của mảng tới được sổ lô | **xong**, đã vào nhánh chính |
| Bỏ trần cố định token, lượt, giờ, số phiên, số việc | **xong**, đã vào nhánh chính (J09) |
| Kiểm cú pháp lệnh đo điều kiện phát hành lúc commit | **xong** (8/12 trưa): chặn lệnh đo mới hoặc đổi sai cú pháp; tám lệnh sai cũ đã sửa |
| Sự kiện "vượt dự báo" và hệ số thật/ước theo loại việc | **xong** (J12); mới có 1 sự kiện và 3 lô có ước, chưa đủ để hiệu chỉnh |
| Chống trôi mục tiêu giữa hai mốc | **xong** (J11): điều kiện mới phải trích gói ý định, bạn chỉ bị hỏi ở ba sự kiện |

Cả năm việc đã vào nhánh chính trong cùng ngày 8/12 (bản cập nhật 12/12 đã kiểm lại bằng cách chạy test của từng việc). Bản cập nhật chỉ kiểm lại năm việc này, không đo lại sáu bước dưới.
Một bài học từ chính đợt này: năm việc được xếp thành một chuỗi, mảng sau chờ mảng trước. Mảng thứ hai bị cắt, ba mảng còn lại không chạy. "Mỗi bước qua cổng mới sang bước sau" chỉ đúng khi bước sau **thật sự cần** bước trước (J14).

## 1. Nguyên tắc xếp thứ tự: đo, rồi sửa đúng chỗ đo chỉ ra, rồi mới mở rộng

Buổi debate này đã bị lật hai lần chỉ vì mở số liệu thật ra xem: bản đề xuất đầu viết khi chưa đọc hệ hiện có nên đòi xây lại nhiều thứ đã có sẵn; lần sửa đầu dùng số gộp cả tháng trong khi số theo tuần cho kết luận khác (J07).
Bài học thành luật xếp thứ tự: **không sửa thứ chưa đo**, và **một bước chỉ bắt đầu khi bước trước qua cổng bằng máy kiểm**. Mỗi bước là một đợt thay đổi riêng, chạy bộ kiểm tự động của hệ cho xanh rồi mới sang bước kế.

## 2. Bước 0 — Đo hai thứ

### 2a. Kiểm mẫu người chấm

Lấy ngẫu nhiên 20 mảng người chấm đã cho đạt từ 2/12 trở đi (cố định seed để ai chạy lại cũng ra đúng mẫu), đưa cho một agent mạnh hơn chấm lại, mỗi ca sai bắt buộc kèm bằng chứng cụ thể (file, dòng, commit sửa lại sau đó).
Kết quả đo tối 7/12: **1/20** ca cho đạt mà lẽ ra sai. Ca đó là lỗi từ khâu *viết mảng*: lời giao đòi sửa một file nằm ngoài phạm vi được giao nên người chấm không đối chiếu từng vế.
Cổng quyết định đặt từ trước: không quá 1/20 thì giữ nguyên người chấm; 3 trở lên thì sửa; đúng 2 thì lấy thêm 20 mẫu. Vậy kết quả rơi vào nhánh **giữ nguyên**.

Nhưng đọc kết quả đúng cỡ, vì có ba giới hạn do chính phép đo ghi lại:
- **1/20 không chứng minh được "dưới 5%".** Khoảng tin 95% của 1/20 rộng từ khoảng 0,1% đến khoảng 25%. Như J07: 20 mẫu đủ *bắt* một người chấm tệ, chưa đủ *chứng minh* người chấm tốt. Cái nó nói được: không thấy lỗi lớn.
- **Người chấm lại cùng "họ" model với người làm,** nên có thể cùng một điểm mù.
- **Nhiều ca chỉ được đọc diff, không chạy lại test Unity**; một phần "chưa nối vào game" có thể lọt. Và cảnh báo thêm đã nêu ở J08: người chấm gốc chỉ thấy tối đa 24.000 ký tự diff, mà vài ca trong mẫu dài hơn.

Tức là: tạm yên tâm, chưa phải yên tâm hẳn. Phép kiểm mẫu cần **lặp**, không làm một lần (bước 3).

### 2b. Giá của việc chạy các điều kiện phát hành

Mục tiêu: chạy một lượt mọi điều kiện do máy chấm, ghi phút chạy và phút Unity, để biết có thể chạy chúng tự động sau mỗi lần gộp không (ngưỡng: dưới khoảng 30 phút mỗi game).
Kết quả: **chưa kết luận được**, và vì lý do đáng giá hơn bản thân con số:
- Một game chạy được 3 trong 6 điều kiện có lệnh: tổng khoảng 15 phút đồng hồ (khoảng 9 phút Unity); một điều kiện không chạy được vì đĩa trống thấp hơn ngưỡng của công cụ, hai điều kiện chưa đo. Game còn lại: 0 trên 5 đo được.
- Quan trọng nhất: **lệnh kiểm viết nguyên văn trong cấu hình các điều kiện nhiều chỗ sai cú pháp** (công cụ không nhận tên game ở vị trí đó, hoặc phải chạy từ đúng thư mục). Nếu máy gọi nguyên văn thì không chạy nổi, và không mở Unity lần nào.
- Môi trường đo cũng nhiễu (máy đang chạy nhiều phiên cùng lúc), nên số phút chỉ là cận trên.

Hệ quả: bước "đồng hồ mốc" (bước 2 dưới đây) có một việc *đi trước nó*: sửa lệnh cho chạy được. Đây là kiểu phát hiện mà chỉ phép đo mới cho; không buổi tranh luận nào đoán ra.

## 3. Sáu bước, và lý do cho từng vị trí

| Bước | Việc | Cổng (máy kiểm) | Nếu trượt |
|---|---|---|---|
| 0 | Hai phép đo ở mục 2 | hai file kết quả hợp lệ, chạy lại cùng seed ra cùng mẫu | — |
| 1 | Sửa người chấm *nếu cần* theo loại lỗi đã thấy | kiểm mẫu lại 20 việc *mới*: không quá 1/20 | quay về lời dặn cũ |
| 2 | Đồng hồ mốc: sau mỗi lần gộp, chạy các điều kiện do máy chấm bị thay đổi đụng tới, ghi xanh/đỏ; báo cáo sáng có dòng "điều kiện xanh: trước → sau" | ba đêm liền có dòng đó và khớp khi chạy tay | nếu quá 30 phút mỗi game: chỉ chạy phần nhanh, phần Unity gom một lượt mỗi tuần |
| 3 | Kiểm mẫu định kỳ: 20 việc mỗi tuần vào báo cáo tuần, cùng tỷ lệ lọt | có mặt trong báo cáo tuần hai tuần liền | — |
| 4 | Bật từng luật kẹt | luật nào cắt nhầm không quá 20% trên ít nhất 10 ca thì đề xuất bật | giữ chỉ ghi |
| 5 | Tìm gốc lỗi dựng chỗ làm (14 việc không chạy được từ 5/12) | 0 việc dừng vì lý do này trong ba đêm | tách phiếu riêng |

**Vì sao kiểm người chấm đi trước đồng hồ mốc?** Đồng hồ mốc đếm "đêm qua thêm mấy điều kiện xanh", mà điều kiện chỉ xanh nếu các mảng liên quan đã *thật sự* xong. Nếu người chấm lọt nhiều, đồng hồ sẽ đếm trên nền cát. Nên đo độ tin của tầng dưới trước, rồi mới gắn đồng hồ lên tầng trên.
**Vì sao đồng hồ mốc đi trước bật luật kẹt?** Đồng hồ cho biết có *tiến* không. Luật kẹt chỉ tiết kiệm token. Có tiến mà tốn token vẫn tốt hơn tiết kiệm token mà không biết có tiến hay không.
**Vì sao lỗi dựng chỗ làm đi cuối, dù 14 việc là đáng kể?** Việc không chạy được thì *không đốt token và không làm sai*, chỉ chậm. Hai lỗi kia làm chữ "xong" sai hoặc không đo được. Tin cậy trước, thông lượng sau. (Đây là lý do của kế hoạch; hoàn toàn có thể xếp ngược nếu bạn thấy 14 việc mất quá đau, và việc này tách ra làm song song được vì nó không đụng ba bước kia.)

**Kiểm mẫu hằng tuần (bước 3)** nghe thừa nếu bước 0 sạch, nhưng có hai lý do: người chấm có thể đổi (cập nhật model, sửa lời dặn); và cỡ mẫu 20 quá nhỏ để chứng minh, nên phải cộng dồn nhiều tuần. Sau ba tuần có 60 mẫu: nếu vẫn không thấy lỗi, tỷ lệ lọt thật mới có thể nói là dưới khoảng 5%.

## 4. Những gì cố ý KHÔNG làm, và điều kiện mở lại

| Không làm | Vì sao | Mở lại khi nào |
|---|---|---|
| Agent tự đổi thước đo qua phép kiểm máy | phép kiểm cần dữ liệu chấm của bạn mà bạn đã thôi chấm; đã có luật một chiều đơn giản hơn (J10) | khi có một nguồn chấm độc lập đều đặn |
| Bộ lập kế hoạch thông minh (bản đồ biết/chưa biết, hợp đồng nghiệm thu dạng tệp mới) | mỗi thứ giải một lỗi chưa đo thấy; thêm thành phần là thêm chỗ sai | khi số đo chỉ ra một loại việc cứ hỏng mà các bước trên không chữa được |
| Phân loại việc theo "kind" và bắt khai 5 trường mỗi nút | khuôn mảng hiện có và mục "cách làm" đã đủ; dễ điền cho đủ khuôn | khi cổng hình thức lọt kế hoạch rỗng |
| Hỏi bạn mỗi tối | tăng số lần bạn bị hỏi (J11) | không mở lại; chuyển sang hỏi theo mốc |
| Chia việc cực nhỏ rồi cho nhiều agent bỏ phiếu | tốn gấp nhiều lần; chỉ hợp việc đặc tả rõ; chưa có lỗi nào đòi tới nó | việc lập trình thuần có tỷ lệ xong ngay lần đầu dưới 50% hai lô liền |
| Bật cắt thật mọi luật kẹt | giết oan khoảng một nửa (J09) | từng luật, đủ ca |

Một đồng hồ cho cả danh sách: **mỗi cái bị loại là một giả thuyết bị hoãn, không phải bị cấm.** Điều kiện mở lại nằm trong bảng để ai đó sau này khỏi tranh luận lại từ đầu.

## 5. Ba cách chọn thứ tự, so với nhau

| Cách | Mạnh | Yếu |
|---|---|---|
| A. Làm hết cùng lúc | nhanh nhất nếu mọi thứ đúng | không biết cái nào có tác dụng; sai thì khó lần |
| B. Sửa theo mức "đau" (lỗi nào gây mất việc nhiều nhất trước) | cảm giác tiến nhanh | đau nhất chưa chắc là nguy hiểm nhất; lỗi làm "xong" sai thường không đau cho tới khi lộ |
| C. Đo, sửa theo số đo, mở rộng sau (đang dùng) | mỗi bước kiểm được; ít sửa thừa | chậm hơn; phụ thuộc phép đo đủ tốt |

## 6. Scale

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ | một phép đo bằng tay (lấy 5 việc, tự chấm) trước khi sửa bất kỳ thứ gì |
| Vừa (hôm nay) | đúng sáu bước trên, mỗi bước một đợt thay đổi riêng và một cổng máy |
| Lớn | thêm kiểm mẫu có phân tầng theo loại việc, đồng hồ mốc chạy sau mỗi lần gộp cho mọi game, và đo định kỳ xem luật nào đang lệch |

## Tự làm thử

1. Với bảng sáu bước, tự đảo bước 5 lên đầu. Viết ra điều gì sẽ thay đổi và điều gì có thể bị che mất.
2. Giả sử lần kiểm mẫu lại cho **3/20**. Theo cổng ở bảng, hệ làm gì? Bạn có đồng ý với ngưỡng 3 không, hay 2? (Cân nhắc: ngưỡng thấp thì sửa nhiều, ngưỡng cao thì lọt nhiều.)
3. Chọn một việc trong danh sách "cố ý không làm". Viết ra *tín hiệu cụ thể* nào, đo ở đâu, sẽ khiến bạn mở lại nó.
