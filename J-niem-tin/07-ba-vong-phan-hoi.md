# J07 — "Đêm qua làm được gì?": đo tiến độ thật của việc chạy đêm

> Cần đọc trước: J01 (vòng lặp, xong = lệnh kiểm qua), J03 (chạy "chỉ ghi" trước khi chặn thật).
> Code và số chi tiết: [bản kỹ thuật](07b-ba-vong-phan-hoi-ky-thuat.md).

## Chuyện mở đầu

Một đêm, việc "cân bằng chỉ số 4 class" chạy lại 5–7 lần, mỗi lần 30–45 phút, sáng ra vẫn chưa đạt.
Báo cáo ghi rất nhiều phiên, nhiều commit. Cảm giác: **bận rộn cả đêm mà không tiến bao nhiêu.**
Phản xạ đầu tiên là "phải có bộ lập kế hoạch thông minh hơn". Bài này giải thích vì sao đó **không** phải chỗ cần sửa trước.

## Dừng 30 giây

Nghĩ về Unity Profiler: CPU bận 100% có nghĩa là game chạy nhanh không?
Giữ ý đó trong đầu: "bận" và "tiến" là hai thứ khác nhau, và hệ chạy đêm dễ đo cái thứ nhất hơn cái thứ hai.

---

## 1. Vấn đề gốc: đo được "bận", chưa đo được "tiến"

Profiler cho bạn thấy CPU bận, nhưng câu bạn thật sự cần là *frame có dưới 16 ms không*.
Hệ chạy đêm cũng thế. Nó đếm rất giỏi những thứ dễ đếm: bao nhiêu phiên, bao nhiêu token, bao nhiêu commit.
Câu bạn cần lại là *game có gần phát hành hơn không*, và câu đó không tự hiện ra từ các con số kia.

Muốn đi từ "bận" tới "tiến", phải qua một **chuỗi người xác nhận**, mỗi người kiểm ở một cấp.
Mỗi người bắt được một loại lỗi và bỏ lọt một loại lỗi khác. Phần 2 đi qua từng người.

## 2. Chuỗi bốn tầng xác nhận

### Tầng 1 — Thợ tự nhận "xong"

Agent làm xong rồi tự báo. Tầng này gần như vô giá trị: agent nghĩ việc mình làm là ổn.
Nghiên cứu đo trên một bộ bài lập trình thật cho thấy agent tự đoán mình làm đúng khoảng 73%, thực tế chỉ khoảng 35%.
**Bỏ lọt:** gần như mọi thứ.

### Tầng 2 — Lệnh kiểm tự động

Xưởng chỉ chấp nhận "xong" khi một lệnh kiểm (test, compile, script đo) chạy qua. Giống CI: test đỏ thì không merge, dù người viết thề là chạy được.

**Bắt được:** code không chạy, test đỏ, compile lỗi.
**Bỏ lọt:** những gì lệnh kiểm không hỏi tới. Lệnh kiểm giống một bài thi 5 câu: thợ có thể "học tủ" đúng 5 câu đó,
sửa test cho khớp thay vì sửa code, hoặc làm đúng chữ trong yêu cầu mà sai ý.
Hiện tượng này có tên: **định luật Goodhart**, khi một con số trở thành mục tiêu thì nó thôi phản ánh đúng thứ nó định đo.

### Tầng 3 — Người chấm độc lập

Sau khi lệnh kiểm qua, một agent **khác** đọc lại thay đổi và trả "đạt" hoặc "trả lại, kèm chỗ sai".
Hai điểm thiết kế quan trọng:
- **Người chấm không thấy thợ đã nghĩ gì**, chỉ thấy yêu cầu, thay đổi và kết quả kiểm. Nếu đọc lời giải thích của thợ, người chấm dễ bị thuyết phục theo.
- **Thợ được biết trước tiêu chí chấm**: mỗi việc ghi sẵn một dòng "chấm cái gì". Không có dòng này, thợ làm theo cách hiểu của mình, người chấm chấm theo cách hiểu khác, và việc bị trả lại vì hai bên hiểu lệch nhau chứ không phải vì làm dở.

Số đo thật:

| Giai đoạn | Người chấm trả lại | Phần token rơi vào việc làm xong |
|---|---|---|
| nửa cuối tháng 11 | 59% | 44% |
| 1–4/12 | 54% | 45% |
| từ 5/12 | 7% | 74% |

Từ 5/12 trông rất tốt, nhưng mới 3 ngày, 67 việc, và có thể việc mấy hôm đó dễ hơn.
Quan trọng hơn: tỷ lệ trả lại rơi từ 54% xuống 7% có **hai cách giải thích ngược nhau**:
- Thợ làm tốt hơn thật, vì giờ được biết trước tiêu chí.
- Người chấm dễ dãi hơn, vì lời dặn của nó vừa được nới thành "nghi ngờ mà không chắc thì cho đạt".

Chỉ nhìn tỷ lệ trả lại thì **không phân biệt được** hai trường hợp. Đây là câu hỏi cổ điển: *ai kiểm người kiểm?*

**Cách trả lời chuẩn: kiểm tra mẫu (sample audit).** Lấy ngẫu nhiên 20 việc người chấm đã cho đạt, đưa một người chấm giỏi hơn chấm lại.
Bắt buộc mỗi ca "lẽ ra phải trượt" phải chỉ ra chỗ sai cụ thể, không chấp nhận "cảm thấy chưa ổn".
Đếm được số **lọt lưới** (cho đạt cái lẽ ra phải trượt).

Một lưu ý về cỡ mẫu. Kiểm 20 bài không thấy lỗi nào **chưa** chứng minh người chấm gần như không sai: tỷ lệ sai thật vẫn có thể tới khoảng 15%.
Giống tung đồng xu: 20 lần không ra sấp chưa đủ để kết luận đồng xu không bao giờ ra sấp.
Quy tắc nhẩm nhanh: kiểm n mẫu mà 0 lỗi thì tỷ lệ lỗi thật vẫn có thể tới khoảng **3/n**. Muốn chứng minh dưới 5% thì cần khoảng 60 mẫu sạch.
20 mẫu đủ để **phát hiện** một người chấm tệ, chưa đủ để **chứng minh** nó tốt.

**Tình trạng:** tầng này có người chấm, nhưng **chưa có ai kiểm người chấm**. Đây là chỗ hở thứ nhất.

### Tầng 4 — Cả đêm có đưa game tới gần mốc phát hành không

Mỗi việc đều đạt vẫn có thể là toàn việc không quan trọng, giống học sinh làm hết bài tập về nhà mà không ôn phần sẽ thi.
Nên phải có tầng nhìn lên mục tiêu lớn. Hệ hiện có hai thứ ở tầng này:

- **Luật theo lô:** chạy thử tối đa 8 việc. Dưới một nửa đạt thì dừng, đọc lý do bị trả lại, sửa cách giao việc, rồi mới chạy tiếp.
  Luật này chặn được kiểu "plan tồi mà cứ chạy cả đêm".
- **Danh sách điều kiện phát hành cho từng mốc** (soft launch, demo, bản 1.0): mỗi điều kiện có cách đo, ngưỡng, và ai chấm (không bao giờ là bạn).
  Kế hoạch được sinh từ chính danh sách này: điều kiện nào còn đỏ thì thành việc.

Chỗ hở: danh sách có rồi, nhưng **trạng thái xanh/đỏ đang ghi tay** và chưa ai chạy các phép đo lần nào.
G04 đang hiện 0/10 điều kiện xanh. Con số đó **không** có nghĩa là trượt, mà nghĩa là chưa đo.
Vì vậy sáng ra không trả lời được "đêm qua làm xanh thêm mấy điều kiện". Đây là chỗ hở thứ hai,
và nhiều khả năng là lý do của cảm giác "làm nhiều mà được ít": có tiến, nhưng không ai thấy, vì không có đồng hồ đo.

## 3. Gộp lại thành một nguyên tắc

> **Mỗi tầng xác nhận cần hai thứ: một con số đo được, và một ai đó kiểm lại con số ấy.
> Tầng nào thiếu một trong hai thì chữ "xong" ở tầng đó chưa đáng tin.**

| Tầng | Con số đo | Ai kiểm lại con số | Tình trạng |
|---|---|---|---|
| Từng việc | lệnh kiểm qua + người chấm cho đạt | kiểm tra mẫu người chấm | **thiếu người kiểm lại** |
| Cả lô | tỷ lệ việc đạt ngay lần đầu, token mỗi việc đạt | luật dừng khi dưới 50% | đủ |
| Mốc phát hành | số điều kiện xanh | QA/GD kiểm mẫu | **thiếu con số** (chưa đo tự động) |

Hai ô "thiếu" là hai việc tiếp theo:
1. Kiểm tra mẫu 20 việc người chấm đã cho đạt.
2. Đo xem chạy hết các phép đo phát hành tốn bao lâu. Nếu dưới khoảng 30 phút mỗi game thì cho chạy tự động sau mỗi đêm.

Nếu cả hai ra kết quả tốt thì **dừng ở đó, không xây thêm gì**.

## 4. Bốn câu hỏi thiết kế, và vì sao chọn phương án hiện tại

### a) Việc chạy mãi không xong thì khi nào dừng?

**Phương án đã xét:** tự động phát hiện thợ bị kẹt (lặp cùng lệnh, đứng im lâu, sửa qua sửa lại về chỗ cũ) rồi cắt phiên.

**Hệ đang làm:** người chấm chỉ cho sửa **một lần**, trượt lần hai thì cất việc sang một bên. Bộ phát hiện kẹt đã viết xong nhưng đang chạy chế độ **chỉ ghi**: nó ghi "lẽ ra tôi cắt ở đây" mà không cắt thật.

**Vì sao chưa bật cắt thật:** đếm lại các lần nó "lẽ ra cắt" thì:
- luật "đứng im lâu": 17/34 việc bị nó đánh dấu về sau vẫn làm xong;
- luật "không tiến": 13/22 việc về sau vẫn làm xong.

Bật lên là giết oan khoảng một nửa. Cách đúng là bật **từng luật một**, khi luật đó cắt nhầm dưới khoảng 20% trên ít nhất 10 ca.
Giống bật một cảnh báo mới trong CI: cho nó chạy chỉ ghi vài ngày, xem báo nhầm bao nhiêu, rồi mới cho chặn merge.

### b) Ai được đổi định nghĩa "xong"?

**Phương án đã xét:** cho agent tự sửa thước đo, miễn qua 5 phép kiểm tự động. Một trong số đó là "thước đo mới phải khớp với các lần bạn đã chấm trước đây".

**Hệ đang làm:** một luật một chiều, gọi là **ratchet** (bánh cóc, chỉ quay một chiều):
- làm thước đo **khó hơn** (thêm điều kiện, siết ngưỡng): ai cũng được làm;
- làm **dễ hơn** (bỏ điều kiện, nới ngưỡng): phải có một **bộ phận khác** đồng ý, máy chặn lúc commit nếu thiếu.

**Vì sao chọn cách đơn giản:** phương án kia cần bạn chấm thường xuyên để có dữ liệu so sánh, mà bạn đã thôi chấm.
Ratchet không cần dữ liệu đó. Nó chỉ dựa vào một ý: **người làm không được tự nới thước đo của chính mình**, giống không ai tự duyệt pull request của mình.
**Cái giá:** đôi khi một thước đo sai thật cần nới mà phải chờ bộ phận khác. Chấp nhận được, vì nới sai nguy hiểm hơn chờ.

### c) Hỏi bạn khi nào, bao nhiêu?

**Phương án đã xét:** mỗi tối bạn dành 10–15 phút trả lời trước các câu dự đoán sẽ kẹt, mỗi sáng 5 phút chọn A/B.

**Hệ đang làm:** đo thành công bằng **số lần bạn bị hỏi cho mỗi việc xong**, càng ít càng tốt.
Bạn chỉ quyết ba loại việc: tiền và xoá dữ liệu; mục tiêu và gu, **một lần cho mỗi mốc hoặc theme**; đổi mốc hay dừng một game. Nghiệm thu hằng ngày giao QA và GD.

**Vì sao:** hỏi mỗi đêm làm tăng đúng con số cần giảm. Phần "trả lời trước câu dự đoán sẽ kẹt" vẫn hay, nhưng nên làm **một lần khi bắt đầu mốc mới**, không phải mỗi tối.

### d) Làm sao biết kế hoạch có thực tế?

**Phương án đã xét:** mỗi việc ghi xác suất thành công, sau đó chấm độ chính xác của dự báo.

**Hệ đang làm:** mỗi việc ghi trước "dự kiến tốn bao nhiêu token", sau lô đặt cạnh số thật.
Lệch gấp đôi trở lên thì xem lại **cách làm** (có đường rẻ hơn không), không chỉ đoán lại con số.

**Vì sao:** như ở tầng 1, agent tự đánh giá quá lạc quan một cách có hệ thống, nên lời tự đoán của nó vô dụng. Thứ đáng tin là **lịch sử thật** của các lô trước, mà hệ đã ghi sẵn.

## 5. Ba kiểu kiến trúc, so với nhau

| Kiểu | Ý tưởng | Mạnh | Yếu |
|---|---|---|---|
| **A. Bộ lập kế hoạch thông minh** | mỗi bước là một câu hỏi cần trả lời; hệ giữ một "bản đồ đã biết / chưa biết" và chọn câu hỏi đáng hỏi nhất | đẹp về lý thuyết, hợp với việc chẩn đoán lỗi | agent điền mẫu rất trơn tru mà rỗng (Goodhart ở cấp kế hoạch); nhiều bộ phận; sửa lỗi chưa ai đo thấy |
| **B. Ba tầng đo** (đang chọn) | giữ máy chạy đơn giản, thêm đo và kiểm lại ở mỗi tầng | dùng lại thứ đã có; mỗi thay đổi đo được trước và sau | cần điều kiện phát hành có cách đo tự động; game nào thiếu thì tầng trên cùng bị mù một phần |
| **C. Chia cực nhỏ + bỏ phiếu** | cắt việc thành bước siêu nhỏ, nhiều agent làm cùng một bước rồi bỏ phiếu | gần như không sai trên việc mô tả rõ ràng | tốn gấp nhiều lần; chỉ hợp việc rõ ràng; chưa có lỗi nào ở xưởng mình đòi tới nó |

A và C đều là **thêm trí khôn vào lúc làm**. B là **thêm đồng hồ đo quanh lúc làm**.
Với một hệ đã có vòng lặp chạy tự động và lệnh kiểm máy, chỗ thiếu thường là đồng hồ đo, không phải trí khôn.
Nhiều nghiên cứu về agent kết luận tương tự: quy trình đơn giản mà đo tốt thường thắng quy trình phức tạp.

**Khi nào mới cần A hoặc C:** khi tầng đo chỉ ra một loại việc cứ hỏng mãi mà B không chữa được.
Ví dụ: việc lập trình thuần mà tỷ lệ đạt ngay lần đầu dưới 50% hai lô liền thì mới thử C.

## 6. Hệ lớn dần thì cần gì

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ: một người, vài việc mỗi đêm | lệnh kiểm tự động; sáng bạn tự đọc qua thay đổi là đủ làm "người kiểm lại" |
| Vừa: hàng chục việc mỗi đêm, như hiện nay | thêm người chấm độc lập, luật theo lô, và **kiểm tra mẫu người chấm định kỳ** |
| Lớn: nhiều game, nhiều bộ phận | thêm đo điều kiện phát hành tự động sau mỗi đêm, luật một chiều giữa các bộ phận, báo cáo tuần theo số điều kiện xanh |

## 7. Còn hai câu bạn cần chốt

1. **Hỏi trước khi chạy:** mỗi tối, hay chỉ khi bắt đầu mốc mới? Mặc định đề xuất: **khi bắt đầu mốc mới**.
2. **Nhiều lô liền không làm xanh thêm điều kiện nào, có dừng lại không?** Mặc định đề xuất: **không dừng**, chỉ báo trong báo cáo tuần và giao GD xem lại kế hoạch.
   Lý do: điều kiện phát hành đổi chậm, một hai đêm không xanh thêm là bình thường.

## 8. Bài học về cách ra quyết định

Buổi debate này lật kết luận hai lần, cả hai lần vì mở số liệu thật:
1. Bản đề xuất đầu viết khi chưa đọc hệ đang có, nên đề xuất xây lại nhiều thứ đã có sẵn.
2. Lần sửa đầu dùng số **gộp cả tháng** ("một nửa bị trả lại"), trong khi tách theo tuần thì tuần gần nhất chỉ 7%.

Số gộp che mất đúng cái thay đổi bạn muốn đánh giá, giống lấy FPS trung bình cả buổi chơi thì không thấy cú tụt FPS ngay sau khi bạn bật một hiệu ứng mới.

> Trước khi xây cái mới: **xem hệ đã có chưa**, và **tách số theo từng giai đoạn quanh mỗi thay đổi**.

## Tự làm thử

1. Lấy 3 việc gần nhất được đánh "xong". Đọc yêu cầu, rồi đọc thay đổi. Ghi cho mỗi việc: đúng ý / sai ý / làm đúng nhưng chưa nối vào game. Đó là kiểm tra mẫu bằng tay.
2. Tính nhẩm: kiểm 20 bài thấy 0 lỗi thì tỷ lệ lỗi thật có thể tới bao nhiêu? (khoảng 3/20 = 15%.) Kiểm 60 bài thì sao?
3. Chọn một luật bạn đổi gần đây trong dự án. So một con số trước và sau ngày đổi, rồi so với con số gộp cả tháng. Xem con số gộp đã che mất bao nhiêu.
