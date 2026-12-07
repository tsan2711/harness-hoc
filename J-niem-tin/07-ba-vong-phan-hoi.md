# J07 — "Đêm qua làm được gì?" (bản dễ đọc)

## Hình dung một xưởng game làm ca đêm

Bạn đi ngủ. Trong xưởng có mấy **thợ** (agent) làm việc cả đêm. Bạn không có mặt.
Sáng dậy, bạn chỉ muốn biết một điều: **đêm qua game có tiến thêm không?**

Nghe thì đơn giản, nhưng "tiến thêm" phải có người xác nhận. Và ai xác nhận cũng có thể nhầm.

## Bốn người nói "xong" — và cách mỗi người nói sai

**1. Thợ tự nói "em làm xong rồi".**
Không tin được. Thợ nào cũng nghĩ việc mình làm là ổn.

**2. Máy chạy thử nói "chạy được".**
Tốt hơn, vì máy không nịnh. Nhưng máy chỉ kiểm đúng cái nó được dặn kiểm.
Giống bài kiểm tra chỉ có 5 câu: làm đúng 5 câu đó, chưa chắc đã hiểu bài.
Thợ có thể "học tủ": sửa cho đúng 5 câu mà làm hỏng chỗ khác.

**3. Một thợ khác đọc lại bài, nói "đạt".**
Giống giáo viên chấm bài. Xưởng mình có người chấm này rồi.
Hồi tháng 11, người chấm trả lại hơn một nửa số bài. Từ 5/12, chỉ trả lại 3 trên 44 bài.

Tin tốt hay xấu? **Không biết.** Có hai khả năng:
- Thợ làm tốt hơn thật, vì giờ được biết trước bài sẽ chấm theo tiêu chí nào.
- Người chấm dễ dãi hơn, vì mình vừa dặn "nghi ngờ thì cứ cho qua".

Nhìn con số thì không phân biệt được. Muốn biết, phải **chấm lại người chấm**:
lấy 20 bài người chấm đã cho đạt, đưa một người giỏi hơn chấm lại, xem có bao nhiêu bài lẽ ra phải trượt.
Việc này **chưa ai làm**. Đây là chỗ hở thứ nhất.

**4. Kết quả cả đêm, nói "game gần phát hành hơn".**
Mỗi bài đều đạt, nhưng có thể toàn là việc không quan trọng.
Giống học sinh làm hết bài tập về nhà mà không ôn đúng phần sẽ thi.

Xưởng mình đã có **danh sách điều kiện để phát hành** từng game (game chạy hết màn, không lag, có trang store…).
Nhưng chưa ai **tự động kiểm danh sách đó** sau mỗi đêm. Nên sáng ra không trả lời được "đêm qua tick thêm được mấy ô".
Đây là chỗ hở thứ hai, và cũng là lý do bạn có cảm giác *"làm nhiều mà được ít"*.

## Gói lại thành một ý

> **Mỗi người nói "xong" đều cần có người kiểm lại họ.**

| Ai nói "xong" | Đã có người kiểm lại chưa? |
|---|---|
| Máy chạy thử | có: người chấm |
| Người chấm | **chưa**: cần chấm lại 20 bài |
| Cả đêm | có: đêm nào dưới một nửa việc đạt thì dừng, sửa cách giao việc |
| "Gần phát hành" | **chưa**: cần tự kiểm danh sách phát hành sau mỗi đêm |

Hai ô "chưa" là hai việc nên làm. Ngoài ra **không cần xây thêm gì.**

## Những câu hỏi lúc trước, giờ trả lời ra sao

**"Việc chạy mãi không xong thì khi nào dừng?"**
Người chấm chỉ cho thợ sửa **một lần**. Trượt lần hai thì cất việc đó sang một bên.
Còn "tự phát hiện thợ bị kẹt rồi đuổi về" thì **chưa bật**: thử trên số liệu cũ, nó sẽ đuổi nhầm khoảng một nửa số thợ mà về sau làm xong.

**"Ai được đổi định nghĩa 'xong'?"**
Làm **khó hơn** thì ai cũng được. Làm **dễ hơn** thì phải có một bộ phận khác đồng ý.
Giống không ai được tự chấm điểm bài của mình.

**"Có cần hỏi bạn mỗi tối, mỗi sáng không?"**
Không. Bạn chỉ chốt mục tiêu và gu **một lần mỗi giai đoạn** của game. Việc nghiệm thu hằng ngày giao cho QA và GD.

**"Làm sao biết kế hoạch đêm có thực tế không?"**
Mỗi việc ghi trước "dự kiến tốn bao nhiêu". Sáng ra đặt cạnh số thật.
Lệch gấp đôi trở lên thì đổi cách làm, không chỉ đoán lại con số.
Không tin lời thợ tự đánh giá: nghiên cứu cho thấy agent tự đoán mình làm được 73%, thực tế chỉ 35%.

## Bài học lớn nhất của buổi debate

Lúc đầu mình định xây một "bộ não lập kế hoạch" rất phức tạp. Mở số liệu thật ra thì:
- Phần lớn thứ định xây **đã có sẵn** trong xưởng.
- Con số mình dùng để lo lắng là số **gộp cả tháng**. Tách theo tuần mới thấy tình hình đã tốt lên nhiều.

> Trước khi xây cái mới: **xem đã có chưa**, và **xem số theo từng giai đoạn**, đừng xem số gộp.

---

Muốn xem code, số đo chi tiết và so sánh các kiến trúc: [bản kỹ thuật](07b-ba-vong-phan-hoi-ky-thuat.md).
