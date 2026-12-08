# J09 — Việc không tiến thì khi nào dừng?

> Cần đọc trước: J03 (chạy "chỉ ghi" trước khi chặn thật), J08 (bản đồ bảy chặng).
> Số đo lấy từ sổ chạy đêm của một monorepo game không công khai, đo lại ngày 2026-12-07; mẫu nhỏ thì ghi rõ.
> **Cập nhật 2026-12-08:** trần cố định token, lượt, giờ, số phiên, số việc mỗi đêm đã bị bỏ và đã vào nhánh chính.

## Chuyện mở đầu

Một mảng chạy đến phiên thứ ba. Log vẫn chạy, token vẫn cháy, nhưng cây code không đổi gì từ nửa giờ.
Bạn muốn cắt ngay cho đỡ tốn. Nhưng tuần trước có một mảng cũng "im lặng" như vậy hoá ra đang chờ Unity compile và sau đó xong ngon.
Cắt sớm thì giết nhầm việc sắp xong; cắt muộn thì đốt tiền. Bài này nói hệ đang cân hai phía đó thế nào.

## Dừng 30 giây

Bạn đang nhìn một lần build Unity, log đứng im 10 phút. Bạn kill hay chờ?
Nghĩ xem bạn dựa vào *tín hiệu* nào để quyết (đĩa còn chạy? CPU còn bận? lần trước build này mất bao lâu?), và với tín hiệu đó lần nào bạn đã từng đoán sai.

---

## 1. Thực ra có bảy lớp dừng, và chỉ một lớp đang "chỉ ghi"

Câu hỏi "khi nào dừng" thường nghe như một luật. Thực tế hệ có nhiều lớp, từ thô tới tinh:

| Lớp | Dừng khi nào | Trạng thái |
|---|---|---|
| Phiên im lặng hẳn | không một dòng nào ra trong hơn một giờ | **đang cắt thật** |
| Giới hạn thật | hết hạn mức (chờ tới giờ hồi), thiếu đĩa, bạn ra lệnh dừng | cắt hoặc chờ thật |
| Phiên sau không hơn phiên trước | cây sửa và kết quả lệnh kiểm y hệt phiên trước | cắt thật (có nới tay: khi phiên chỉ đang đọc thêm tài liệu mới thì cho tối đa hai lần) |
| Người chấm cho sửa một lần | lần chấm thứ hai vẫn trượt | cắt thật |
| Làn hỏng liên tiếp | ba mảng cất sang bên liền nhau thì dừng cả làn | cắt thật |
| Lô dưới một nửa | lô trước dưới 50% mảng xong thì không gửi tiếp như cũ | chặn lúc *gửi*, không ngắt lô đang chạy |
| **Bộ phát hiện kẹt trong phiên** | lặp lệnh, đứng log, quay lại trạng thái cũ… | **chỉ ghi, không cắt** |

Nên câu hỏi đúng không phải "hệ có biết dừng không" (có, chủ yếu bằng so sánh giữa các phiên) mà là: **có nên cắt một phiên đang chạy giữa chừng, chỉ vì nó trông kẹt?** Đó là lớp cuối, và là lớp bài này xoay quanh.

### Vì sao không còn trần cố định

**Phương án đã xét:** giữ trần chung (3 giờ, 3 phiên…) · đặt trần bằng vài lần ước tính của từng mảng · bỏ trần, chỉ dừng theo tiến độ và giới hạn thật.
**Chọn:** bỏ trần.
**Vì sao:** trần là con số tự đặt, không đến từ dữ liệu nào, và cắt cả việc đang tiến. Chủ dự án quyết: "trần hạn chế rất nhiều khả năng làm việc". Bằng chứng sống: mảng "bỏ trần" bị chính trần 3 giờ cắt, kéo theo ba mảng chờ sau nó không chạy.
**Cái giá:** một chuỗi phiên cứ đổi code mà không bao giờ đạt thì chỉ dừng khi hết hạn mức thật hoặc bạn dừng tay. Luật "đốt nửa ngân sách chưa compile" ở mục 2 cũng im, vì không còn ngân sách để tính nửa. Vẫn đặt trần được nếu ghi rõ cho một hàng việc, nhưng mặc định không có.

Một chi tiết vận hành: luật mới chỉ có hiệu lực từ lúc vào nhánh chính. Một lô khởi động trước đó vài giờ vẫn bị cắt vì trần cũ.

## 2. Bộ phát hiện kẹt làm gì, và vì sao chưa bật

Nó là một hàm thuần, không tốn token, nhìn một phiên đang chạy và hỏi năm câu:

1. Cùng một lệnh, cùng một lỗi, đã lặp từ ba lần trở lên?
2. Mười lăm lượt liên tiếp mà cây sửa lẫn kết quả kiểm đều không đổi?
3. Cây sửa quay về một trạng thái đã từng thấy (sửa qua sửa lại)?
4. Đã đốt hơn nửa ngân sách token mà chưa compile hay commit nổi một lần (chỉ với mảng cần compile)?
5. Log đứng im hơn 10 phút?

Chế độ hiện tại là **shadow** (chạy bóng; ngoại lệ duy nhất là phiên im lặng hẳn quá một giờ thì cắt thật): luật nào cháy, nó ghi một dòng "lẽ ra tôi cắt ở đây" vào sổ, nhưng phiên vẫn chạy tiếp. Giống bật một cảnh báo mới trong CI ở mức "chỉ báo, không chặn merge" vài ngày để xem nó báo nhầm bao nhiêu.

Vì phiên vẫn chạy, ta **biết kết cục của những ca nó lẽ ra cắt**. Đếm lại trên sổ:

| Luật | Số việc bị đánh dấu | Sau đó vẫn xong | Tỷ lệ "cắt nhầm" |
|---|---|---|---|
| Log đứng im | 34 | 17 | 50% |
| 15 lượt không đổi | 22 | 13 | 59% |
| Sửa qua sửa lại | 4 | 1 | 25% (chỉ 4 ca) |
| Đốt ngân sách chưa compile | 9 | 2 | 22% (chỉ 9 ca) |
| Lặp lệnh lỗi | 0 | — | chưa có ca nào |

Bật hai luật đầu lên là giết oan khoảng một nửa. Lý do nhiều khả năng (đây là suy luận, chưa đo): Unity compile và chạy test rất lâu mà im lặng, còn agent đang khảo sát code lớn thì nhiều lượt liền không sửa gì; trông như kẹt nhưng là đang làm.

**"Cắt nhầm" ở đây là cận trên có điều kiện.** Một việc bị đánh dấu rồi vẫn xong *có thể* đã tốn thêm quá nhiều so với giá trị nó mang lại; ta mới đo nửa "mất việc xong", chưa đo nửa "đỡ được bao nhiêu token". Muốn bật thật phải đo cả hai nửa.

## 3. Ngưỡng bật từng luật

**Phương án đã xét:** bật cả năm luật cùng lúc khi "đủ dữ liệu".
**Hệ đang làm (đề xuất của buổi debate):** bật **từng luật một**, và chỉ khi luật đó cắt nhầm không quá khoảng 20% trên ít nhất 10 ca.
**Vì sao:** các luật rất khác nhau về độ chính xác (50% so với 22%), gộp lại thì luật tốt bị luật dở kéo xuống, hoặc luật dở được luật tốt che.
**Cái giá:** chậm, và phải chờ đủ ca. Hai luật có tỷ lệ cắt nhầm thấp nhất mới có 4 và 9 ca nên chưa đủ 10; luật lặp lệnh có 0 ca nên chưa có gì để chỉnh (ngưỡng "ba lần" cứ giữ).

Hệ cũng đã có một cổng riêng: chỉ cân nhắc chuyển sang cắt thật khi có ít nhất 20 việc thật và 5 lần "lẽ ra cắt". Cổng đó chỉ kiểm *đủ mẫu để nhìn*, không kiểm *đủ tốt để cắt*. Ngưỡng 20%/10 ca của buổi debate chặt hơn, và cả hai cần có.

Cỡ mẫu: 10 ca với tỷ lệ cắt nhầm quan sát 20% (2/10) vẫn có thể ứng với tỷ lệ thật tới khoảng 50%. Đây là lý do quy tắc là "bật một luật rồi **theo dõi tiếp**", không phải "bật rồi quên".

## 4. Vì sao chỉ cho sửa một lần

**Phương án đã xét:** cho người chấm trả lại tối đa hai lần (đây cũng là mặc định trong cấu hình gốc của vòng điều phối).
**Hệ đang làm:** với các hàng việc dài, một lần trả lại → một phiên sửa → chấm lại; lần hai trượt thì cất sang bên.
**Vì sao:** lần chấm lại được ép chỉ xét "điểm lần trước đã sửa chưa, có hỏng thứ khác rõ ràng không", không được nêu điểm mới. Nếu cho hai vòng trả lại, vòng thứ hai thường là cả hai bên cãi nhau về những điểm mà vòng đầu lẽ ra đã nêu, tốn token mà không thêm tin cậy.
**Cái giá:** một số mảng cần hai lần sửa chính đáng sẽ bị cất. Hệ có sẵn dây an toàn: cất sang bên chứ không xoá, và nhánh làm dở được giữ lại.
Luật xem lại: nếu tỷ lệ mảng xong giảm quá 10 điểm mà token mỗi mảng xong không giảm ít nhất 20%, thì giới hạn một lần này đang hại nhiều hơn lợi.

Vì sao không phải "không cho sửa lần nào": từ 5/12 người chấm chỉ trả lại 3 trên 45 lượt chấm, nên hầu hết mảng không bao giờ chạm tới luật này. Nó là dây an toàn cho đuôi hiếm, và rẻ.

## 5. Bốn cách quyết "dừng", so với nhau

| Cách | Mạnh | Yếu |
|---|---|---|
| Trần cứng (token, giờ; **đã bỏ**) | không bao giờ để chạy vô hạn; đơn giản | không phân biệt việc đang tiến với việc đang kẹt: cắt cả hai khi chạm trần |
| So sánh giữa các phiên | rẻ, ít báo nhầm vì quan sát cả một phiên dài | chỉ biết khi phiên kết thúc, chưa cứu được phiên đang đốt |
| Phát hiện kẹt trong phiên, cắt thật | cứu được token sớm nhất | hiện giết oan nửa số ca; cần hiệu chuẩn từng luật |
| Người đọc log giữa đêm | chính xác nhất | không có ai thức; đúng thứ hệ muốn tránh |

Thứ tự "rẻ, ít báo nhầm trước; tinh, dễ báo nhầm sau" là thứ tự nên đi. Bộ phát hiện kẹt ở cuối chỉ cần nếu các lớp trên để lọt nhiều tiền bạc. Từ ngày bỏ trần, câu đó chưa có số mới: cần đo lại token rơi vào các chuỗi dài không đạt.

## 6. Scale

| Cỡ | Đủ dùng |
|---|---|
| Nhỏ | một trần cứng thô vẫn hợp lý nếu bạn trả tiền theo token và không ai canh; bạn tự nhìn thấy mảng nào kẹt |
| Vừa (hôm nay) | so giữa các phiên + một lần sửa + giới hạn thật; bộ phát hiện kẹt ở chế độ chỉ ghi để tích mẫu |
| Lớn | từng luật kẹt bật dần khi đủ ca, kèm đo lại tỷ lệ cắt nhầm hằng tuần (phòng khi mô hình agent đổi và luật lệch) |

## Tự làm thử

1. Trong dự án của bạn có "cảnh báo" nào đang chặn mà bạn nghi nó báo nhầm? Lập bảng 10 ca gần nhất: báo đúng / báo nhầm.
2. Tính: nếu cắt thật luật "log đứng im" trên 34 ca đó thì mất bao nhiêu việc xong? Cần tiết kiệm trung bình bao nhiêu token mỗi ca *thật sự kẹt* để bù lại?
3. Bỏ trần rồi, hãy tả một kiểu hỏng mà không lớp nào ở mục 1 bắt được trước khi hết hạn mức. Bạn sẽ đo gì để thấy nó?
