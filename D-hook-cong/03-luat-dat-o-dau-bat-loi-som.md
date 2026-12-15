# Bài D03 — Luật đặt ở đâu: nhét vào ngữ cảnh, chặn lúc làm, hay chấm lúc cuối

> **Bạn đã biết** (A01d, D01): hook là đoạn mã chạy ở một điểm của vòng lặp agent, có thể *nhắc* hoặc *chặn*; cổng gồm phần logic và
> phần nối dây. (A02): mỗi chữ trong ngữ cảnh đều tốn tiền ở *mọi* lượt gọi model.
> **Bài này trả lời hai câu Bi hỏi ngày 12-15:** (1) agent làm tới cuối mới biết mình phạm luật rồi làm lại, hệ thống xử lý sao khi
> scale? (2) vậy policy có phải lúc nào cũng nhét vào ngữ cảnh như RAG không?
> Đọc khoảng 20 phút. Dài hơn bài thường vì Bi yêu cầu kỹ.

---

## 1. Câu chuyện

Một trợ lý AI nhận việc "làm biển hiệu góc phố". Ở **phút thứ 5** nó tiện tay sửa luôn file cấu hình ánh sáng chung của cả game, vì thấy
biển hiệu hơi tối. Nó làm tiếp 2 tiếng: dựng mô hình, chạy test, chụp ảnh. **Phút 120**, bộ chấm cuối nói: "trượt — sửa file ngoài
phạm vi được giao". Toàn bộ 2 tiếng bị bỏ, lượt sau làm lại từ đầu.

Lỗi xảy ra ở phút 5. Bị phát hiện ở phút 120. **115 phút ở giữa là tiền đốt cho một kết quả chắc chắn bị vứt.**

## 2. Dừng 30 giây

- Tự vẽ một trục thời gian từ lúc nhận việc tới lúc chấm. Đánh dấu ít nhất **4 thời điểm khác nhau** mà lỗi "sửa file ngoài phạm vi"
  *có thể* bị phát hiện.
- Nghĩ ra một luật mà **không thể** kiểm trước khi làm xong, dù muốn tới đâu.
- Giả sử ta cứ ghi hết mọi luật vào đầu lời giao cho chắc. Đoán xem chuyện gì xảy ra khi số luật từ 10 lên 300.

---

## 3. Ý chính trong một câu

> **Chi phí của một lỗi ≈ khoảng thời gian từ lúc phạm tới lúc bị phát hiện × tốc độ đốt tài nguyên.**
> Nên mỗi luật phải được kiểm ở **điểm sớm nhất mà nó có thể kiểm được** — và không sớm hơn mức đó.

Tên chuẩn trong ngành:
- **Shift-left** (dời việc kiểm sang trái trên trục thời gian): kiểm càng gần lúc phạm càng rẻ.
- **Fail fast** (hỏng sớm): thấy sai là dừng ngay, không chạy tiếp trên nền sai.
- **Poka-yoke** (Toyota, "chống sai sót"): thiết kế sao cho làm sai *không thể xảy ra* hoặc bị chặn ngay tại chỗ — ổ cắm chỉ cắm được
  một chiều. Cùng nhà máy đó có **jidoka / andon**: công nhân thấy lỗi thì kéo dây dừng cả dây chuyền *ngay*, không để xe lỗi chạy
  tới cuối xưởng.

So với Unity, thứ Bi đã quen:

| Lỗi | Phát hiện lúc gõ (IDE gạch đỏ) | Lúc compile | Lúc build | Lúc QA chơi thử |
|---|---|---|---|---|
| Sai kiểu dữ liệu C# | ✔ mất 1 giây | | | |
| Texture import sai định dạng | | | AssetPostprocessor báo ngay lúc import: vài giây | nếu không có thì QA thấy mờ sau 1 ngày |
| Gameplay sai cảm giác | không thể | không thể | không thể | ✔ chỉ biết được ở đây |

Dòng cuối là điểm mấu chốt: **có luật chỉ kiểm được ở cuối.** Shift-left không có nghĩa là dời *mọi thứ* lên đầu.

---

## 4. Ba loại luật theo "khi nào biết được"

Trước khi chọn chỗ đặt, phân loại luật theo **thời điểm sớm nhất mà máy có đủ thông tin để phán**:

| Loại | Biết được khi nào | Ví dụ |
|---|---|---|
| **Tĩnh** | trước khi bắt đầu | agent này có được dùng mạng không; có được tiêu tiền không |
| **Theo hành động** | ngay lúc agent định làm một việc | lệnh này có xoá dữ liệu không; file sắp ghi có nằm trong phạm vi không |
| **Theo kết quả** | chỉ khi việc xong | test có qua không; ảnh có giống ảnh mẫu không; tính năng có vui không |

Lỗi trong câu chuyện ở mục 1 là luật **theo hành động** (đường dẫn file đã biết ngay lúc ghi) nhưng lại bị kiểm như luật **theo kết
quả**. Đó là toàn bộ nguyên nhân của 115 phút lãng phí: **luật bị đặt muộn hơn thời điểm nó có thể biết.**

---

## 5. Năm chỗ có thể đặt một luật — thử cùng một tình huống

Tình huống chung: luật "chỉ được sửa file trong thư mục biển hiệu".

### Cách A — Ghi luật vào ngữ cảnh (lời giao, file hướng dẫn, RAG)

Ghi câu "chỉ sửa trong thư mục biển hiệu" vào đầu lời giao. Hoặc rộng hơn: nạp sẵn cả tài liệu policy vào mỗi phiên, kiểu RAG
(**R**etrieval-**A**ugmented **G**eneration: tìm đoạn văn liên quan rồi dán vào ngữ cảnh trước khi model trả lời).

- **Ưu:** model biết luật *trước khi lên kế hoạch*, nên thường không phạm ngay từ đầu. Rẻ để viết.
- **Nhược:** đây là **lời khuyên, không phải bảo đảm**. Model làm theo *phần lớn* thời gian, không phải mọi lúc. Mỗi dòng tốn token ở
  *mọi* lượt gọi, kể cả khi không liên quan.
- **Điểm gãy:** khi số luật tăng. Model phải giữ 300 luật trong đầu cùng lúc; luật quan trọng bị loãng giữa luật vặt (hiện tượng đã
  được đo, thường gọi là *lost in the middle*: thông tin nằm giữa ngữ cảnh dài bị bỏ sót nhiều hơn). Chi phí tăng tuyến tính với số luật ×
  số lượt gọi.

### Cách B — Quyền tĩnh (không trao công cụ, sandbox)

Agent không *có* quyền ghi ngoài thư mục được giao: hệ điều hành / sandbox chặn ở tầng file.
Tên chuẩn: **least privilege** (quyền tối thiểu), **capability-based security** (không có chìa thì không mở được cửa, khỏi cần dặn).

- **Ưu:** mạnh nhất. Không cần model hiểu luật. Chi phí kiểm gần 0.
- **Nhược:** thô. Quyền đặt *trước* khi biết việc cần gì; đặt chặt quá thì việc hợp lệ cũng bị chặn.
- **Điểm gãy:** việc cần quyền khác nhau từng việc một → phải sinh cấu hình quyền riêng cho mỗi việc, nếu không sẽ bị nới rộng "cho
  tiện" và mất tác dụng.

### Cách C — Cổng lúc hành động (hook chặn trước khi lệnh chạy)

Mỗi lần agent định ghi file, một đoạn mã nhỏ (hook) xem đường dẫn: ngoài phạm vi → chặn, trả lời một câu.
Tên chuẩn: **admission controller** (Kubernetes gọi đúng tên này: cổng duyệt từng yêu cầu trước khi vào hệ thống), **policy as code**.

- **Ưu:** bắt đúng lúc phạm (phút 5, không phải phút 120). Bảo đảm, không phụ thuộc model nhớ luật. **Chỉ tốn khi bị phạm**: model
  không phải đọc luật trước, chỉ gặp luật khi đụng vào nó.
- **Nhược:** chỉ kiểm được luật **theo hành động**. Mỗi lệnh đều đi qua cổng → cổng phải rất nhanh (mili-giây).
- **Điểm gãy:** câu trả lời khi chặn quá cụt ("denied"). Model không hiểu vì sao, thử đường vòng, lại bị chặn, vòng lặp tốn kém. Cổng
  tốt phải trả về **3 thứ: phạm luật gì · vì sao · nên làm gì thay thế**. Khi đó một lần chặn = một lần *dạy*, đúng lúc cần.

### Cách D — Tự kiểm giữa chừng (agent tự chạy bài kiểm trước khi nộp)

Lời giao ghi sẵn lệnh kiểm. Agent chạy nó trong lúc làm, sửa tới khi qua, rồi mới báo xong.

- **Ưu:** lỗi theo kết quả cũng được bắt sớm hơn chấm cuối. Agent tự sửa trong cùng phiên, không mất ngữ cảnh.
- **Nhược:** agent có thể quên chạy, hoặc chạy bản nhẹ. Và nếu agent thấy hết bài kiểm, nó có thể **làm cho qua bài kiểm** thay vì làm
  đúng việc (định luật **Goodhart**: thước đo bị nhắm tới thì không còn đo đúng nữa).
- **Điểm gãy:** dùng nó làm chốt duy nhất.

### Cách E — Bộ chấm cuối (độc lập, ngoài tầm tay agent)

Sau khi agent nộp, một chương trình riêng chạy lại mọi bài kiểm, kể cả **bài kiểm ẩn** mà agent không được thấy.

- **Ưu:** chốt chặn cuối đáng tin nhất: agent không sửa được bộ chấm, không thấy test ẩn.
- **Nhược:** muộn nhất. Mọi lỗi lọt tới đây đều mất trọn lượt.
- **Điểm gãy:** dùng nó cho cả những luật lẽ ra kiểm sớm được — đúng như câu chuyện mục 1.

---

## 6. Bảng so sánh

| | Kiểm khi nào | Bảo đảm? | Tốn khi *không* phạm | Tốn khi phạm | Hợp với loại luật |
|---|---|---|---|---|---|
| A. Ngữ cảnh / RAG | trước khi lên kế hoạch | không (xác suất) | token ở mọi lượt | có thể mất cả lượt | luật ảnh hưởng *cách lên kế hoạch* |
| B. Quyền tĩnh / sandbox | trước khi bắt đầu | có | ~0 | 1 lệnh | tĩnh |
| C. Cổng lúc hành động | đúng lúc phạm | có | vài ms / lệnh | 1 lệnh | theo hành động |
| D. Tự kiểm | giữa chừng | không | thời gian chạy test | vài phút sửa | theo kết quả (phần công khai) |
| E. Bộ chấm cuối | sau khi nộp | có | 1 lần chạy / việc | cả lượt | theo kết quả (phần ẩn, phần cần mắt) |

**Quy luật rút ra:**
1. **Luật nào máy kiểm được thì phải có máy kiểm (B, C hoặc E)** — chữ trong ngữ cảnh không bao giờ là chốt.
2. **Đặt chốt ở cột sớm nhất mà loại luật cho phép.** Tĩnh → B. Theo hành động → C. Theo kết quả → D rồi E.
3. **Chỉ ghi luật vào ngữ cảnh khi nó đổi cách agent lên kế hoạch**, và ghi ngắn. Ví dụ "được sửa thư mục nào" nên có *cả* trong lời giao
   (để agent lên kế hoạch đúng) *và* ở cổng C (để bảo đảm). "Không được tiêu tiền" thì không cần ghi: agent bình thường không định tiêu
   tiền; nếu có, cổng chặn kèm lời giải thích.

Về câu hỏi của Bi: **không, policy không nạp sẵn như RAG.** Phần lớn policy nằm ở B và C — model *gặp* luật đúng lúc đụng vào nó, qua
câu trả lời của cổng. Có thể gọi đây là **just-in-time policy** (luật tới đúng lúc), đối lập với **nạp sẵn**.

---

## 7. Chi phí của chính cổng — sớm quá cũng hỏng

Shift-left có hai cái bẫy ngược chiều:

**Bẫy 1 — chặn nhầm (false positive).** Cổng sớm mà sai sẽ chặn việc hợp lệ. Agent đi đường vòng hoặc kẹt. Một cổng chặn nhầm 5% có thể
tốn hơn lỗi nó định ngăn. → Mỗi cổng cần **test của chính nó** và một con số đo: chặn bao nhiêu lần, bao nhiêu lần là đúng.

**Bẫy 2 — cổng đắt chạy quá dày.** Bài kiểm 40 phút (ví dụ chạy test Unity) không thể chạy ở mỗi lần ghi file. → Xếp bước kiểm từ
**rẻ tới đắt**: cái rẻ chạy trước, hỏng là dừng, cái đắt chỉ chạy khi mọi cái rẻ đã qua. Đây là cách CI tốt xếp thứ tự: lint (giây) →
unit test (phút) → test tích hợp (chục phút) → test trên thiết bị thật (giờ).

Công thức chọn chỗ đặt, viết bằng lời:

> Tổng chi phí = (chi phí một lần kiểm × số lần kiểm) + (xác suất phạm × thời gian lãng phí nếu bắt muộn × tốc độ đốt).
> Dời cổng lên sớm khi vế sau lớn hơn vế trước.

---

## 8. Vòng bảo trì: hệ thống tự biết chỗ nào đang bắt muộn

Bi hỏi: hay là coi lãng phí là cái giá phải trả rồi không làm gì? Không. Nhưng cũng **không đoán trước rồi thêm luật** — hệ cũ làm vậy
và phình lên rất lớn. Thay vào đó là một vòng có số đo:

```
mỗi lần chấm trượt → ghi LÝ DO (dạng chuẩn, không văn tự do)
        │
mỗi tuần → đếm số lần trượt theo lý do  +  token đã đốt cho các lượt trượt đó
        │
lý do đứng đầu (thường 2–3 lý do chiếm phần lớn: quy luật Pareto 80/20)
        │
hỏi: lý do này thuộc loại luật nào (mục 4)? nó đang bị kiểm ở cột nào (mục 6)? cột sớm nhất có thể là cột nào?
        │
dời chốt sang cột sớm hơn  →  tuần sau đo lại: lý do đó có giảm không?
        │
luật/cổng nào cả tháng không chặn lần nào → ứng viên để bỏ (thử tắt, không tụt chất lượng thì xoá)
```

Đây là cách các đội vận hành hệ thống lớn làm (SRE gọi là **postmortem → hành động sửa gốc**: mỗi sự cố lặp lại phải biến thành tự động
hoá hoặc cổng, không phải thành một dòng nhắc nhở).

Hai con số giữ vòng này trung thực:
- **c — tỉ lệ bị trả lại**: bao nhiêu % lượt chấm trượt. Dời chốt đúng thì c giảm.
- **d — phần token tiêu cho chính hệ thống**: nếu dời chốt bằng cách nhét thêm chữ vào ngữ cảnh, d tăng. Đó là tín hiệu làm sai cách.

---

## 9. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 agent, vài việc/ngày, ~10 luật | ghi luật vào lời giao là đủ | gần như không gì | A + một chấm cuối E |
| **Vừa** — vài agent song song, vài chục việc/ngày | hai agent sửa trùng file; việc này phá việc kia | luật phạm vi file; lỗi bị phát hiện muộn bắt đầu tốn rõ | mỗi việc một bản sao riêng (worktree) + cổng C cho phạm vi + chấm rẻ-trước-đắt-sau |
| **Lớn** — hàng trăm việc/ngày, hàng trăm luật | ai cũng thêm luật, không ai bỏ | **chất lượng của bộ luật**: luật mâu thuẫn, luật chết, chặn nhầm, ngữ cảnh phình | luật là code có test; mỗi luật có người giữ + ngày hết hạn; số đo chặn đúng/chặn nhầm; vòng mục 8 chạy hằng tuần |

Điều đáng chú ý: thứ vỡ khi lớn **không phải là dung lượng** mà là **chất lượng bộ luật**. Đây là lý do không được "thêm cho chắc".

---

## 10. Bốn nền tảng — hệ điều hành làm đúng mô hình này

Hệ điều hành đã giải bài toán "cho chương trình lạ chạy mà không phá máy" từ lâu, và họ dùng đủ cả năm chỗ đặt:

| | Quyền tĩnh (B) | Cổng lúc hành động (C) | Chấm cuối (E) |
|---|---|---|---|
| **iOS** | entitlements + sandbox ghi lúc cài; app không có quyền thì không có API | hộp thoại xin quyền camera/vị trí đúng lúc app định dùng | App Review của Apple: muộn nhất, bị từ chối = sửa và nộp lại cả bản |
| **Android** | quyền khai trong manifest | quyền runtime: hỏi lúc dùng lần đầu | Play pre-launch report / review |
| **macOS** | sandbox app, notarization | TCC: hỏi khi app đọc Desktop/Documents (chính TCC đã chặn job launchd đọc `~/Documents` của Bi tối 12-15) | Gatekeeper kiểm chữ ký lúc mở |
| **Windows** | quyền tài khoản, AppContainer | UAC: hỏi khi chương trình xin quyền admin | SmartScreen / kiểm chữ ký |

Bài học từ Apple: App Review là "chấm cuối", rất đắt cho người làm app (đợi ngày, bị từ chối là nộp lại). Nên Apple dời phần lớn luật
lên sớm: Xcode cảnh báo lúc build, công cụ kiểm trước khi nộp. **Chấm cuối chỉ còn giữ những gì không kiểm sớm được** (nội dung, trải
nghiệm). Đúng nguyên tắc của bài này.

---

## 11. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ — nhiều luật bị đặt ở cuối.** Luật nằm trong file hướng dẫn nạp sẵn vào mỗi phiên (cách A) và trong cổng trước khi commit/push
(cách E). Ví dụ có thật ngay tối 12-15: commit đã xong, tới lúc `git push` thì cổng chạy bộ 2128 test và báo 2 test đỏ → push bị chặn,
phải quay lại tìm. Tuần W48 có 138 lần việc bị trả lại hoặc kẹt; phần token tiêu cho chính hệ thống (d) tuần W51 là 0.92, trần đặt ra
là 0.2 — một phần lớn đến từ việc nạp sẵn tài liệu vào ngữ cảnh.

**Lõi mới — mỗi loại luật một chỗ:**

| Luật | Loại | Đặt ở | Trạng thái |
|---|---|---|---|
| tiêu tiền, xoá dữ liệu, push force, sửa sổ việc | theo hành động | khoá W0 (cổng C + quyền B) | **đã chạy** từ 12-15 |
| hết hạn mức tài khoản | theo hành động | lõi nhận ra, không tính là trượt, đổi tài khoản/chờ | **đã chạy** |
| test nghiệm thu công khai | theo kết quả | ghi trong lời giao (D) + chấm lại (E) | **đã chạy** |
| test ẩn, việc cần mắt Bi | theo kết quả | chỉ ở bộ chấm (E), cố ý giấu | **đã chạy** |
| **chỉ sửa file trong phạm vi** | **theo hành động** | **hiện ở E (muộn!)** → phải dời sang C | **chưa**: việc kế tiếp sau đêm 12-15 |

Bộ chấm cuối của lõi đã xếp rẻ trước đắt sau — đọc thứ tự trong hàm chấm:

```text
1. niêm phong bộ test ẩn có bị đổi không      (so một mã băm — mili-giây)
2. còn thay đổi chưa commit không               (một lệnh git — mili-giây)
3. có commit mới không
4. có sửa file chỉ lõi được ghi không
5. có sửa ngoài phạm vi không                    ← dòng này sẽ được dời lên cổng C
6. có tạo file trùng tên test ẩn không (gian lận)
7. chép test ẩn vào, chạy lệnh nghiệm thu        (có thể 40 phút — chỉ chạy khi 1–6 đã qua)
8. AI chấm sạch (không thấy lịch sử thợ) nếu có tiêu chí cần đánh giá
9. tiêu chí "bi:" → chờ Bi xem
```

Cùng một luật "phạm vi" xuất hiện ở hai chỗ: một dòng trong lời giao (để thợ lên kế hoạch đúng — cách A, đúng quy luật 3 ở mục 6) và
một chốt máy. Việc còn thiếu chỉ là đưa chốt máy từ bước 5 của bộ chấm lên cổng lúc ghi file.

Tự mở kiểm chứng: hàm chấm trong `sanne-core/core.py` (tìm `def grade`), phần dựng lời giao (tìm `def prompt_for`), cổng W0 trong
`Seriously/tools/w0/w0_trust.py`, số đo tuần trong `Seriously/tools/w1/w1_measure.py`.

---

## 12. Bài tập (5 phút, không cần máy)

Xếp từng luật vào loại (tĩnh / theo hành động / theo kết quả) và chỗ đặt sớm nhất (B / C / D / E). Đáp án ở cuối.

1. Không được gọi API trả tiền.
2. Mỗi hàm C# mới phải có test.
3. Không sửa file của tính năng khác đang chạy song song.
4. Biển hiệu phải đọc được ở khoảng cách 10 mét trong game.
5. Không commit file lớn hơn 50 MB.
6. Không được đọc file mật khẩu.
7. Build Android không vượt 150 MB.
8. Màu biển hiệu hợp tông với ảnh mẫu.

---

## Tóm tắt một dòng

**Luật nào máy kiểm được thì máy kiểm, ở điểm sớm nhất mà luật đó có thể biết; ngữ cảnh chỉ giữ những gì đổi cách lên kế hoạch; và
một vòng đo lý do trượt mỗi tuần cho biết chốt nào đang đặt muộn.**

**Giờ bạn biết thêm:** shift-left, fail fast, poka-yoke/andon, least privilege, admission controller, policy as code, just-in-time policy,
Goodhart, false positive của cổng, xếp kiểm rẻ-trước-đắt-sau, vòng postmortem → dời chốt.

**Bài sau (D04):** viết câu trả lời của cổng sao cho một lần chặn = một lần dạy (thông điệp chặn tốt vs tệ, đo bằng số lần agent thử
đường vòng sau khi bị chặn).

---

<details><summary>Đáp án bài tập</summary>

1. theo hành động → **B** (không cấp khoá API) + **C** (cổng chặn lệnh gọi billing).
2. theo kết quả → **D** + **E**.
3. theo hành động → **C** (phạm vi file) + worktree riêng để không đụng nhau vật lý.
4. theo kết quả, cần mắt → **E** (bi: hoặc AI chấm bằng ảnh).
5. theo hành động → **C** (lúc `git add`/commit), không đợi tới push.
6. tĩnh → **B** (sandbox không cho đọc) + **C**.
7. theo kết quả (chỉ biết sau build) → **D** nếu build nhanh, không thì **E**.
8. theo kết quả, cần mắt → **E**.

</details>

## Thuật ngữ

- **Shift-left** — dời việc kiểm về phía sớm hơn trên trục thời gian.
- **Fail fast** — thấy sai thì dừng ngay, không làm tiếp trên nền sai.
- **Poka-yoke / andon** — chống sai từ thiết kế / dừng dây chuyền ngay tại chỗ lỗi (Toyota).
- **Least privilege** — chỉ trao đúng quyền cần cho việc đó.
- **Admission controller** — cổng duyệt từng yêu cầu trước khi nó được thực hiện.
- **Policy as code** — luật viết thành mã chạy được, có test, thay vì văn bản.
- **Just-in-time policy** — model gặp luật đúng lúc đụng vào, thay vì đọc trước toàn bộ.
- **RAG** — tìm đoạn tài liệu liên quan rồi dán vào ngữ cảnh trước khi model trả lời.
- **Goodhart** — thước đo bị nhắm tới thì thôi đo đúng.
- **False positive** — cổng chặn nhầm việc hợp lệ.
- **Pareto 80/20** — vài nguyên nhân chiếm phần lớn sự cố.
