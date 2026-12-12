# J14 — Một kế hoạch đi trọn đường: từ ý của bạn tới con số chấm lại

> Cần đọc trước: J08 (một việc đi qua hệ chạy đêm), J10 (ai định nghĩa "xong"), J12 (kế hoạch là dự báo).
> J08 đi theo một **việc đang chạy**. Bài này đi theo một **kế hoạch**: nó đổi hình mấy lần, và ở mỗi lần đổi, máy giữ được gì.
> Đối chiếu với code và sổ chạy của một monorepo game không công khai, 2026-12-08.

## Chuyện mở đầu

Tối 7/12, năm mảng sửa chính hệ chạy đêm được xếp hàng; mảng thứ hai là "bỏ trần 3 giờ".
Mảng đó chạy tới giờ thứ ba thì bị chính cái trần 3 giờ cắt.
Ba mảng sau được ghi là phải chờ nó, nên không mảng nào chạy.
Kế hoạch ấy qua hết cổng máy, đủ tiêu chí, đủ ước tính.

## Dừng 30 giây, tự nghĩ

Phác trên giấy đường đi của một tính năng trong dự án Unity của bạn, từ lúc còn là một câu nói tới lúc vào nhánh chính.
Ở mỗi mũi tên, đánh dấu một trong hai: **máy chặn** (không đạt thì không đi tiếp được) hay **luật chữ** (đã viết ra, đã thống nhất, nhưng làm sai vẫn đi tiếp).
Giữ tờ giấy đó. Mục 1 là bản của một hệ thật để so.

---

## 1. Tám chặng

Hai từ dùng suốt bài:
- **Cổng** (gate): một bước máy kiểm, trượt thì dừng tại đó.
- **Mảng**: một đơn vị việc trong kế hoạch, đủ nhỏ để một phiên agent làm và để một lệnh nói được "xong" hay "chưa".

| # | Chặng | Kế hoạch lúc này là | Cái gì đi tiếp sang chặng sau |
|---|---|---|---|
| 1 | Ý của bạn | vài câu về mốc đích, phạm vi, gu | danh sách điều kiện của mốc |
| 2 | Chia mảng | một trang kế hoạch | danh sách mảng có thứ tự |
| 3 | Hợp đồng mỗi mảng | lời giao + lệnh kiểm + tiêu chí chấm | một tệp mảng |
| 4 | Cổng gửi | tệp mảng bị soi trước khi nhận | hàng việc |
| 5 | Chạy | từng mảng trong một bản làm việc riêng | thay đổi trong code |
| 6 | Người kiểm độc lập | lời giao + phần thay đổi | đạt / trả lại / cất sang bên |
| 7 | Gộp | thay đổi áp lên nhánh chính | commit |
| 8 | Chấm lại | số đo của cả lô | đầu vào cho kế hoạch sau |

## 2. Từng chặng: máy chặn gì, luật chữ gì, lọt gì

### Chặng 1 — Ý của bạn

Bạn chốt rất ít thứ (J10, J11): mốc đích, đường cắt phạm vi, gu, nền tảng, điều kiện dừng. Từ đó văn phòng viết **điều kiện phát hành** cho từng mốc: mỗi điều kiện có lệnh đo, ngưỡng và người chấm.

- **Máy chặn:** đổi hoặc bỏ một điều kiện đã chốt mà không có bộ phận khác nhận thì commit bị từ chối. Cơ chế này gọi là **ratchet** (bánh cóc, chỉ quay một chiều, J10).
- **Luật chữ:** kế hoạch nên trỏ về gói ý định; chỗ còn trống thì đi hỏi, không tự đoán.
- **Lọt:** từ 8/12 điều kiện *mới* phải trích nguyên văn một dòng "mục đích" hoặc "điều cấm" trong gói ý định, nhưng máy chỉ kiểm câu trích **có thật trong gói**, không kiểm điều kiện đó có thật sự phục vụ dòng ấy. Game chưa có danh sách điều kiện thì cổng ở chặng 4 dựa trên danh sách đó tự tắt.

### Chặng 2 — Chia mảng

Kế hoạch phải trả lời "mốc kế cần gì", không phải "còn làm được gì". Luật này sinh ra từ một đêm thật: kế hoạch 157 mảng xếp theo danh sách tính năng, và 25 trên 31 lượt kiểm bị trả lại.

- **Máy chặn (game):** kế hoạch phải có mốc đích kèm điều kiện đạt, phạm vi kèm phần hoãn, hiện trạng đo trong vòng 3 ngày kèm mã commit, và thứ tự. Tối đa 40 mảng một hàng. Mảng ghi "chờ mảng X" thì X phải đứng trước.
- **Luật chữ:** hỏng trước, đo sau, rồi mới tính năng theo rủi ro. **Lát dọc** (vertical slice: logic, nối vào game và màn hình tối thiểu trong *cùng* một mảng). Mỗi mảng 20–40 phút. Chỉ ghi "chờ" khi thật sự cần đầu ra của nhau.
- **Lọt:** mọi điều ở dòng luật chữ. Chuyện mở đầu là ví dụ: mảng "kiểm cú pháp lệnh" bị ghi chờ mảng "bỏ trần" dù hai việc không cần đầu ra của nhau. Máy chỉ kiểm thứ tự có hợp lệ, không kiểm phụ thuộc có thật. Bản gửi lại sáng hôm sau đã gỡ dây chờ đó.

### Chặng 3 — Hợp đồng của một mảng

Đây là chỗ kế hoạch biến từ văn xuôi thành thứ máy đọc được. Một mảng (ví dụ minh hoạ):

```
Thêm nút Chơi lại ở màn thua
  | Vào: thua rồi bấm Chơi lại thì vào ván mới
  | Chấm: 3 bài test đi qua nút thật đều xanh
  | Ước: 90k token
  :: <lệnh chạy đúng nhóm test đó>
```

Hai thứ nghe giống nhau nhưng làm việc khác nhau:
- **Lệnh kiểm** là thứ máy chạy. Mã thoát 0 là đạt.
- **Tiêu chí chấm** là câu cho người làm và người kiểm cùng đọc. Người làm biết trước mình bị chấm gì. Thuật ngữ chuẩn là **acceptance criteria** (tiêu chí nghiệm thu).

| Máy chặn | Không chặn |
|---|---|
| thiếu lệnh kiểm; lệnh luôn đạt (kiểu chỉ in một dòng); lệnh kiểm kiểu "chờ người duyệt" | lệnh kiểm chạy được nhưng **đo sai thứ** |
| thiếu tiêu chí chấm, hoặc hai mảng dán cùng một câu | tiêu chí đó có đáng đo không |
| game: mảng làm tính năng thiếu "điểm vào" (người chơi làm gì thì thấy) | test có thật sự đi qua điểm vào đó không |
| tiêu chí không có đúng một ngưỡng số (khi có đính kế hoạch) | ngưỡng đặt quá dễ |
| phạm vi mơ hồ kiểu "mọi thứ" | **không khai phạm vi** thì mặc định là cả thư mục game |
| lệnh kiểm trỏ tới script không tồn tại | lệnh có thật nhưng **sai tham số** |
| | thiếu ước tính của mảng: chỉ nhắc |

Nguyên tắc đằng sau cột phải: máy kiểm được **hình thức**, không kiểm được **ý nghĩa**. Khi người làm tối ưu đúng cái hình thức đó, ta gặp **định luật Goodhart** (J02): con số thành mục tiêu thì thôi đo đúng thứ nó định đo.

### Chặng 4 — Cổng gửi

Ngoài các kiểm ở chặng 2 và 3, lúc gửi còn bốn lớp:

1. **Không điều kiện, không việc.** Mảng làm tính năng phải nêu mã một điều kiện phát hành còn đỏ.
   *Lọt:* loại mảng do người lập tự khai; khai là "sửa lỗi" thì được miễn. Màu đỏ/xanh lấy từ bảng ghi tay (J10).
2. **Lô trước dưới một nửa.** Không được gửi lại nguyên văn mảng đã trượt; game phải ghi đã xử lý thế nào.
   *Lọt:* sửa một chữ là hết "nguyên văn".
3. **Chặn việc không được chạy đêm:** đụng tiền hoặc xoá dữ liệu, đẩy ép lịch sử git, việc cần mắt người.
   *Lọt:* nhận diện bằng từ khoá trong lời giao; lời giao né từ khoá thì qua. Lúc chạy còn lớp soi lệnh và chặn ghi ngoài phạm vi, nhưng soi lệnh bằng mẫu chữ không phải hàng rào thật (J06).
4. **Người phản biện kế hoạch** (một agent khác, một lượt), chỉ khi lô trên 5 mảng.
   *Lọt:* bị chê "sửa đi" rồi, bất kỳ bản sửa nào qua được kiểm hình thức đều được đóng dấu đạt, không ai đọc lại. Dấu đạt gắn với **trang kế hoạch**, không gắn với tệp mảng. Phản biện hết hạn mức hoặc lỗi thì lô vẫn đi, chỉ thiếu dấu.

Một giới hạn chung: lớp kiểm hình thức và người phản biện **chỉ chạy khi lúc gửi có đính trang kế hoạch**. Game bắt buộc đính; việc của các phòng khác thì không bắt buộc.

### Chặng 5 — Chạy

Bộ điều phối là một chương trình thường, không dùng LLM. Nó mở cho mỗi làn một **worktree** (bản làm việc git tách riêng), mở phiên agent, canh điều kiện dừng. Từ sáng 8/12 **không còn trần** token, lượt, giờ, số phiên hay số việc mỗi đêm (J09 nói đủ).

- **Máy chặn:** lệnh kiểm phải xanh; file bị sửa ngoài phạm vi thì cất mảng; mảng chờ một mảng đã hỏng thì không chạy; phiên sau không hơn phiên trước thì cất; ba mảng hỏng liền thì dừng cả làn.
- **Luật chữ:** làm đúng ý lời giao, không sửa test cho khớp.
- **Lọt:** mọi thứ lệnh kiểm không hỏi tới.

### Chặng 6 — Người kiểm độc lập

Lệnh kiểm xanh rồi, một agent khác (model rẻ, chỉ đọc) đọc lời giao và phần thay đổi. Chi tiết ở J08; ở đây chỉ nhắc ba điều ảnh hưởng tới cách **viết kế hoạch**:

- Nó chỉ chấm cái nằm **trong lời giao**. Điều bạn không viết ra thì không ai chấm.
- Nó được dặn "nghi ngờ mà không chắc thì cho đạt".
- Trả lại một lần; lần hai trượt thì cất mảng. Không có kết luận (mạng, hạn mức) thì **không** tính là đạt.

Phép kiểm mẫu duy nhất tới nay: 20 mảng đã cho đạt, 1 mảng lẽ ra trượt, đúng vì lời giao đòi sửa một file nằm ngoài phạm vi (J13). Lỗi sinh ra từ chặng 3, lộ ra ở chặng 6.

### Chặng 7 — Gộp

- **Máy chặn:** chỉ gộp khi các file đó đang sạch trên cây chung; chạy lại lệnh kiểm của các mảng đạt **trên nhánh chính**; commit còn qua cổng của kho. Trượt bước nào thì gỡ ra, giữ nguyên nhánh làm dở.
- **Lọt:** chạy lại *cùng* lệnh kiểm nên lệnh yếu thì vẫn yếu. Người kiểm độc lập không chấm lại sau khi gộp.

### Chặng 8 — Chấm lại ước tính

Máy ghi cho mỗi lô: số mảng đã chạy, số xong, số qua kiểm ngay lần đầu (**first-pass yield**), token mỗi mảng xong, lý do dừng, và tổng ước tính. Mảng chết vì hạ tầng không tính là "đã chạy".

Từ sáng 8/12 ước tính của mảng đã tới được sổ: 3 trên 55 lô có số. Nhưng đọc số đó phải cẩn thận. Lô trong chuyện mở đầu:

| | Con số |
|---|---|
| Tổng ước trong sổ (cả 5 mảng) | 1.500k token |
| Token mỗi mảng xong (1 xong, nên cũng là tổng đã tiêu) | khoảng 742k |
| So thẳng hai số | 0,5×, trông như **tiết kiệm một nửa** |
| Chỉ lấy ước của 2 mảng thực sự chạy (600k) | khoảng 1,2×, mà một mảng còn **chưa xong** |

Tổng ước cộng cả mảng chưa chạy, còn token thật chỉ có ở mảng đã chạy. Thêm hai điểm:
- Lô không có mảng nào xong thì sổ không giữ tổng token đã tiêu.
- Sổ lô được ghi **trước** khi gộp. Gộp trượt thì sổ vẫn đếm mảng đó là xong.

Từ 8/12 có thêm hai thứ, cả hai chỉ ghi chứ không cắt việc: mảng dùng quá 3 lần ước thì sổ ghi một sự kiện vượt dự báo và phiên được nhắc cứ làm tiếp, bàn giao ghi vì sao lệch; sổ lô tính hệ số thật/ước theo loại việc, và một loại lệch quá 2 lần ở hai lô liền thì lần gửi sau bị chặn cho tới khi trang kế hoạch có một dòng nói đổi cách làm ở đâu. Cái cổng đó chỉ kiểm có dòng đó, không kiểm cách mới có khác thật (J12). Lúc viết, mới 3 lô có ước nên chưa loại nào đủ hai lô để chạm cổng.

## 3. Sổ tổng: ba mức cưỡng chế

| Mức | Nghĩa | Ví dụ trong đường đi này |
|---|---|---|
| **Máy chặn** | không qua thì không đi tiếp | thiếu lệnh kiểm; thiếu tiêu chí; sửa ngoài phạm vi; lệnh kiểm đỏ; gộp mà trượt trên nhánh chính; nới điều kiện phát hành |
| **Chặn một phần** | có cổng nhưng có cửa vòng | câu trích gói ý định chỉ kiểm có thật, không kiểm liên quan; dòng "đổi cách làm" chỉ kiểm có mặt; loại mảng tự khai; dấu đạt của người phản biện; kiểm tiền/xoá bằng từ khoá; nhắc thiếu ước tính; cổng chỉ chạy khi có đính kế hoạch |
| **Luật chữ** | dựa vào người lập và người đọc | lát dọc; cỡ 20–40 phút; thứ tự theo rủi ro; phụ thuộc có thật; chọn cách rẻ; cách làm mới thật sự khác cách cũ |

Cách dùng bảng này: **mỗi lần một lỗi lọt, hỏi nó thuộc mức nào.** Lỗi ở mức luật chữ mà lặp lại hai ba lần là ứng viên nâng lên cổng (J03). Lỗi mới xảy ra một lần thì chưa đáng thêm cổng, vì cổng nào cũng có giá.

## 4. Bốn quyết định đáng nhớ

| Quyết định | Phương án đã xét | Chọn | Vì sao | Cái giá |
|---|---|---|---|---|
| Kiểm kế hoạch lúc nào | soi liên tục trong khi chạy · soi một lần lúc gửi | một lần lúc gửi | rẻ, không tốn token, lỗi lộ trước khi đốt tiền | đã gửi rồi thì kế hoạch sai vẫn chạy tiếp |
| Dùng ước tính làm gì | trần = vài lần ước · chỉ để so và hiệu chỉnh | chỉ để so | trần cắt nhầm việc đang tiến; ước tính chưa được hiệu chỉnh | không có phanh theo chi phí; việc đổi cây hoài mà không đạt chỉ dừng khi hết hạn mức hoặc bạn dừng tay |
| Phụ thuộc giữa mảng | chạy bừa rồi sửa xung đột · mảng sau chờ mảng trước | chờ, khi đã khai | không xây trên nền hỏng | khai thừa một dây thì một mảng hỏng kéo cả chuỗi |
| Lập lại kế hoạch giữa đêm | cho một LLM chia lại phần còn lại · giữ nguyên | giữ nguyên (mặc định tắt) | đo được chỉ 8/64 mảng do bước lập lại sinh ra là xong | mảng bất khả thi nằm đó tới sáng |

## 5. Bốn cách tổ chức việc lập kế hoạch

**A. Danh sách việc, agent tự báo xong.** Viết nhanh nhất.
*Gãy khi:* số việc nhiều hơn số diff bạn đọc nổi. "Xong" chỉ là lời tự khai.

**B. Hợp đồng từng mảng + cổng lúc gửi.** Mỗi mảng có lệnh kiểm và tiêu chí; người kiểm tách riêng.
*Mạnh:* rẻ, đo được, lỗi hình thức không lọt vào đêm.
*Gãy khi:* lệnh kiểm yếu. Mọi chặng sau đều đứng trên nó.

**C. Kế hoạch sinh từ khoảng cách tới đích.** Điều kiện phát hành nào đỏ thì thành mảng.
*Mạnh:* khó làm việc vô ích vì mỗi mảng phải kéo một điều kiện.
*Gãy khi:* điều kiện không đo chạy được, hoặc trạng thái ghi tay. Ngày 7/12 tám lệnh đo viết sai cú pháp; từ 8/12 lệnh đo mới hoặc đổi phải qua bộ kiểm cú pháp lúc commit và tám lệnh đó đã được sửa. Còn hai lệnh trỏ vào một script chưa tồn tại: cú pháp đúng, nhưng chưa chạy được.

**D. Agent lập kế hoạch lại trong lúc chạy.**
*Mạnh:* phản ứng được với điều chỉ lộ ra khi làm.
*Gãy khi:* người lập lại không có thêm thông tin gì tốt hơn lời báo lỗi; kế hoạch trôi dần mà không ai thấy.

| | A | B | C | D |
|---|---|---|---|---|
| Công dựng | gần 0 | vừa | cao (phải viết được lệnh đo) | cao |
| "Xong" đáng tin tới đâu | thấp | theo độ mạnh của lệnh kiểm | gắn với mốc, nếu đo chạy được | không tự tăng |
| Chống trôi mục tiêu | không | không | có, trừ khi thêm điều kiện lạc đề | dễ trôi nhất |
| Điểm gãy đầu tiên | niềm tin | lệnh kiểm yếu | eval không chạy | chất lượng lập lại |

Hệ đang dùng **B làm xương, C làm hướng**, và đã thử D rồi tắt.

## 6. Scale

| Cỡ | Đủ dùng |
|---|---|
| **Nhỏ:** một người, một game, vài việc mỗi đêm | mỗi việc một lệnh kiểm và một dòng tiêu chí; sáng tự đọc diff. Chưa cần phản biện, chưa cần sổ lô |
| **Vừa:** vài game, hàng chục mảng mỗi đêm (hôm nay) | cổng gửi, người kiểm độc lập, chạy lại trên nhánh chính, sổ lô, danh sách điều kiện theo mốc |
| **Lớn:** nhiều game, nhiều người lập kế hoạch | điều kiện đo tự động sau mỗi lần gộp; ước tính hiệu chỉnh theo loại việc; kiểm mẫu người kiểm định kỳ; dấu phản biện phải phủ cả tệp mảng |

## 7. Liên hệ dự án của bạn

Bạn đã có sẵn nhiều mảnh nếu có CI cho Unity:
- **Lệnh kiểm** = một lệnh chạy EditMode test có lọc nhóm. Đừng cho một mảng nhỏ chạy cả bộ: ca đỏ không liên quan sẽ chặn nó.
- **Điểm vào** = test PlayMode bấm đúng cái nút người chơi bấm. Test gọi thẳng hàm lõi vẫn xanh khi nút chưa được nối.
- **Phạm vi** = ví dụ chỉ một thư mục feature trong dự án. Không khai thì một mảng sửa shader có thể đụng cả hệ save.
- **Chạy lại trên main** = prefab và scene gộp êm về mặt git vẫn có thể gãy tham chiếu; chỉ chạy trên cây đã gộp mới thấy.

## Tự làm thử

1. Viết một mảng thật theo khuôn ở chặng 3. Rồi thử nghĩ cách làm lệnh kiểm xanh mà **không** làm đúng việc. Tìm được cách nào thì sửa lệnh hoặc tiêu chí.
2. Lấy tờ giấy ở đầu bài. Đếm số mũi tên "luật chữ". Cái nào đã bị vi phạm ít nhất hai lần?
3. Lô 6 mảng, mỗi mảng ước 100k; chạy 3, xong 2, tiêu 450k. Tính hệ số thật/ước theo hai cách ở chặng 8.

---

Chi tiết code, từng cổng nằm ở đâu và cách tự kiểm lại: [bản kỹ thuật](14b-plan-di-tron-duong-ky-thuat.md).
