# Bài L01 — Sổ việc là sự thật duy nhất: trạng thái, ai được ghi, nhật ký chỉ-thêm

> **Bạn đã biết** (L00): hệ đích có 5 tầng; tầng 3 (ranh giới kiểm soát) gồm khoá an toàn, controller và **sổ trạng thái**; một trong bốn
> cơ chế làm hệ cũ phình là **nhiều đường cùng ghi trạng thái**; harness phải giữ **trạng thái bền** vì AI quên sạch khi phiên kết thúc.
> **Bài này mổ cái sổ:** nó có những ô nào, mỗi ô ai được ghi, việc đi qua những trạng thái nào, vì sao tách "sổ hiện tại" với "nhật ký
> chỉ-thêm", và làm sao để hai bên không ghi đè lên nhau.
> Đọc khoảng 20 phút.

---

## 1. Câu chuyện

Một nhóm có hai chương trình tự động cùng theo dõi việc: **Giao việc** (thấy việc mới thì gọi AI) và **Nghiệm thu** (thấy AI báo xong
thì kiểm). Mỗi bên giữ **danh sách riêng** của mình.

9 giờ tối: AI làm xong việc "biển hiệu", ghi vào file ghi chú "xong rồi". Nghiệm thu đọc, chạy kiểm, thấy đỏ, ghi vào danh sách của
mình: *"biển hiệu — trượt, trả lại"*. Nhưng danh sách của Giao việc vẫn ghi *"đang chạy"*. 11 giờ, Giao việc thấy "đang chạy" đã 2 tiếng,
nghĩ AI bị treo, **giao lại từ đầu** cho một AI khác. Cùng lúc, một người trong nhóm đọc file ghi chú, thấy chữ "xong rồi", đánh dấu xong
trên bảng tổng.

Sáng hôm sau có **ba câu trả lời khác nhau** cho câu hỏi đơn giản nhất: *việc biển hiệu đang ở đâu?* Hai AI đã làm cùng một việc. Một việc
trượt được đánh dấu xong. Không ai sai một cách riêng lẻ — mỗi bên đọc *nguồn của mình*.

## 2. Dừng 30 giây

- Trong câu chuyện có bao nhiêu **chỗ ghi** trạng thái của việc "biển hiệu"? Mỗi chỗ do ai ghi?
- Nghĩ một quy tắc **duy nhất** mà nếu áp từ đầu thì cả ba sai lệch trên đều không xảy ra.
- Giả sử chỉ được giữ *một* trong hai thứ: (a) "việc đang ở trạng thái gì" hoặc (b) "danh sách mọi chuyện đã xảy ra với việc, theo thứ tự".
  Giữ cái nào thì dựng lại được cái kia?

---

## 3. Ý chính trong một câu

> **Mỗi mẩu trạng thái có đúng một chỗ ở, và mỗi ô trong chỗ đó có đúng một bên được ghi. Mọi chuyện đã xảy ra thì ghi nối đuôi vào một
> nhật ký không bao giờ sửa.**

Ba tên chuẩn trong ngành:
- **Single source of truth** (nguồn sự thật duy nhất): một câu hỏi, một chỗ để tra.
- **Single writer** (một người ghi): mỗi ô chỉ một bên được ghi; bên khác chỉ đọc, muốn đổi thì *yêu cầu* bên ghi.
- **Append-only log** (nhật ký chỉ-thêm): chỉ nối thêm dòng mới, không sửa, không xoá dòng cũ. Jay Kreps (người làm Kafka) gọi nó là
  "cấu trúc dữ liệu đơn giản nhất và quan trọng nhất của hệ phân tán".

So với Unity, thứ Bi đã quen: một `ScriptableObject` cấu hình mà ba script cùng sửa lúc chạy → không ai biết giá trị cuối từ đâu ra. Cách
chữa quen thuộc cũng chính là bài này: một script **sở hữu** giá trị, các script khác gửi sự kiện xin đổi, và (nếu cần gỡ lỗi) ghi lại
chuỗi sự kiện.

---

## 4. Hai thứ, hai vai: sổ hiện tại và nhật ký

Hệ đích giữ **hai** file, có vai khác nhau:

| | Sổ việc | Nhật ký lượt chạy |
|---|---|---|
| Trả lời câu | "bây giờ việc X ở đâu?" | "chuyện gì đã xảy ra với việc X, theo thứ tự?" |
| Kiểu ghi | **ghi đè** cả file (thay bằng bản mới) | **chỉ nối thêm** một dòng |
| Hình dạng | một tài liệu JSON: danh sách việc | mỗi dòng một sự kiện JSON (định dạng JSONL) |
| Ai đọc | controller, bộ chấm, người, AI ở bước giao việc | controller (tìm lượt đang chạy), bộ đo hằng tuần, người gỡ lỗi |
| Mất thì sao | dựng lại gần đủ từ nhật ký | **không dựng lại được** — đây là thứ quý nhất |

Trả lời câu thứ ba ở mục 2: **giữ nhật ký thì dựng lại được trạng thái** (đọc từ đầu tới cuối, áp từng sự kiện). Ngược lại thì không: biết
"bây giờ trượt" không cho biết đã thử mấy lần, trượt vì gì. Cách thiết kế lấy nhật ký làm gốc, trạng thái là bản tính ra, gọi là **event
sourcing**. Hệ đích dùng bản *nhẹ*: vẫn giữ sổ hiện tại để đọc nhanh và để người đọc bằng mắt, nhưng nhật ký là bằng chứng.

Một dòng sổ việc:

```json
{
  "id": "kit-sign",
  "goal": "Biển hiệu góc phố, đèn neon, cạnh facade",
  "accept": [
    "kit unity test --game . --filter KitSign",
    "review: so với ảnh tham chiếu ref/kit-sign.png",
    "bi: nhìn có hợp tông phố không"
  ],
  "touches": ["Assets/Kit/Sign/**"],
  "domain": "art",
  "status": "todo",
  "passes": false,
  "attempts": 0
}
```

Vài dòng nhật ký cho cùng việc đó (mỗi dòng một sự kiện):

```json
{"t":"2026-12-20T09:00:04","feature":"kit-sign","event":"start","agent":"claude","attempt":1,"pid":4123,"log":".../kit-sign-1.log"}
{"t":"2026-12-20T10:12:40","feature":"kit-sign","event":"exit","code":0,"agent":"claude","tokens":182000}
{"t":"2026-12-20T10:17:02","feature":"kit-sign","event":"grade","passes":false,"why":"sửa ngoài vùng khai báo touches: ['ProjectSettings/Graphics.asset']"}
{"t":"2026-12-20T10:20:01","feature":"kit-sign","event":"start","agent":"claude","attempt":2,"pid":4388,"log":".../kit-sign-2.log"}
```

---

## 5. Mỗi ô ai được ghi

Đây là phần quan trọng nhất của bài. Một bảng, không ngoại lệ:

| Ô | Ý nghĩa | Ai được ghi | Vì sao người khác không được |
|---|---|---|---|
| `id`, `goal`, `accept`, `touches`, `domain` | việc là gì, thế nào là xong, được đụng file nào | **người chủ** (qua lệnh thêm việc; AI ở bước 1 soạn, máy kiểm khuôn) | tiêu chí mà bên làm sửa được thì không còn là tiêu chí |
| `status` | đang ở đâu | **controller** (và bộ chấm ở bước chấm; người chủ qua lệnh duyệt / trả lại / thử lại) | trạng thái do nhiều bên tự ý ghi chính là câu chuyện mục 1 |
| `passes` | đã đạt chưa | **chỉ bộ chấm** (và lệnh duyệt của chủ cho tiêu chí cần mắt) | thợ tự đặt `passes = true` = tự chấm bài mình |
| `attempts` | đã thử mấy lần | **controller** (tăng khi một lượt kết thúc) | để giới hạn số lần thử không bị vượt |
| ghi chú tiến độ (`progress/<id>.md`) | đã thử gì, kẹt ở đâu, lần sau nên làm gì | **thợ AI** — đây là ô duy nhất của thợ | trí nhớ qua lượt *của chính thợ*, nội dung tự do |
| nhật ký | mọi sự kiện | controller + bộ chấm, **chỉ nối thêm** | sửa nhật ký = sửa bằng chứng |

Hai điều rút ra:

1. **Thợ AI không ghi sổ.** Thợ chỉ ghi code trên nhánh của mình và ghi chú tiến độ. Muốn "báo xong" thì thợ chỉ cần **dừng** — tiến
   trình thoát là tín hiệu. Controller thấy tiến trình thoát thì chuyển sang chấm. Nhờ vậy không có câu "AI tự nói xong" ở bất kỳ đâu.
2. **Người chủ cũng không sửa tay vào file.** Chủ dùng lệnh (`thêm việc`, `duyệt`, `trả lại`, `thử lại`). Lệnh đi qua cùng cửa với controller
   (cùng khoá, cùng kiểm khuôn, cùng ghi nhật ký). Sửa tay thì bỏ qua cả ba.

---

## 6. Trạng thái đi qua những bước nào — máy trạng thái

Ô `status` chỉ nhận **bảy** giá trị. Không có giá trị thứ tám, không có chữ tự do như "gần xong", "chờ anh A xem":

```
                 ┌────────────────── trượt, còn lượt thử ─────────────────┐
                 ▼                                                        │
 [thêm việc] → todo ──giao──► running ──tiến trình thoát──► grading ──────┤
                 ▲               │                             │          │
                 │   hết hạn mức │ (không tính là trượt)        │ máy đạt, │ trượt, hết lượt thử
                 └───────────────┘                             │ có "bi:" ▼
                                                               │        blocked ──[chủ: thử lại]──► todo
                                                   máy đạt,    │
                                                   không "bi:" ▼
                                                  passed ◄── review ──[chủ: trả lại]──► todo / blocked
                                                    │    [chủ: duyệt]
                                                    ▼
                                         gộp vào bản chính → done
```

| Từ | Sang | Ai làm | Khi nào |
|---|---|---|---|
| todo | running | controller | có chỗ trống, không trùng `touches` với việc đang chạy, có hãng còn hạn mức |
| running | grading | controller | tiến trình thợ thoát bình thường (`attempts + 1`) |
| running | todo | controller | thợ thoát vì **hết hạn mức tài khoản** — không tính là trượt, không tăng `attempts` |
| running | todo / blocked | controller | quá trần giờ → giết tiến trình → tính là một lần trượt |
| grading | passed | bộ chấm | mọi tiêu chí máy đạt, không có tiêu chí `bi:` |
| grading | review | bộ chấm | máy đạt, còn tiêu chí cần mắt chủ |
| grading | todo / blocked | bộ chấm | trượt; `blocked` khi đã hết số lần thử (mặc định 3) |
| review | passed / todo | người chủ | lệnh duyệt / trả lại kèm lý do |
| passed | done | controller | gộp vào bản chính thành công + ghi sổ nhận |
| blocked | todo | người chủ | lệnh thử lại (đặt `attempts = 0`) |

Vì sao **cố định** bảy giá trị (một danh sách liệt kê — **enum**) thay vì cho ghi tự do:
- Controller là chương trình thường, không phải AI: nó chỉ hiểu được những giá trị biết trước.
- "Xong" có **đúng một nghĩa**. Ở hệ cũ, "xong" có thể là "thợ nói xong", "QA nhận", "đã commit", "đã push" tuỳ chỗ đọc.
- Máy kiểm được: sổ có giá trị lạ → từ chối đọc, báo lỗi ngay (đây là luật **tĩnh** theo D03 — kiểm trước khi làm gì khác).

Kiểu thiết kế này gọi là **máy trạng thái hữu hạn** (finite state machine): tập trạng thái cố định + tập chuyển đổi cố định + ai được kích
hoạt từng chuyển đổi.

---

## 7. Năm cách giữ trạng thái việc — thử trên cùng câu chuyện

### Cách A — Lời văn tự do (phiếu, hộp thư, ghi chú)

Mỗi việc là một file chữ; trạng thái nằm trong câu chữ ("đã làm xong phần mô hình, còn chờ chụp ảnh").

- **Ưu:** người đọc thoải mái; AI viết dễ.
- **Nhược:** máy không đọc được nếu không gọi AI đọc hộ → tốn token, có thể hiểu sai. Mỗi người viết một kiểu.
- **Điểm gãy:** khi cần trả lời "có bao nhiêu việc đang chạy" mà không gọi AI.

### Cách B — Mỗi bên một sổ riêng

Giao việc có sổ của Giao việc, Nghiệm thu có sổ của Nghiệm thu. Đúng câu chuyện mục 1.

- **Ưu:** mỗi bên tự chủ, không phải chờ khoá của ai.
- **Nhược:** các sổ lệch nhau và không có cách nói sổ nào đúng.
- **Điểm gãy:** ngay lần đầu có hai bên cùng chạm một việc.

### Cách C — Cơ sở dữ liệu chạy thường trực (PostgreSQL, Redis…)

- **Ưu:** khoá, giao dịch, truy vấn có sẵn. Nhiều máy cùng ghi được.
- **Nhược:** thêm một dịch vụ phải chạy, sao lưu, nâng cấp. Người không đọc bằng mắt được. Lịch sử thay đổi phải tự dựng.
- **Điểm gãy:** quy mô nhỏ — chi phí vận hành lớn hơn lợi ích.

### Cách D — Một file JSON có khuôn + một nhật ký chỉ-thêm (hệ đích)

- **Ưu:** đọc bằng mắt được; sổ việc nằm trong kho git của dự án nên có lịch sử miễn phí; không có dịch vụ nào phải chạy; khuôn kiểm bằng
  máy. Anthropic mô tả đúng mẫu này cho agent chạy dài: một danh sách tính năng JSON (mỗi mục có cờ đạt/chưa) + một file ghi tiến độ.
- **Nhược:** phải tự lo khoá và ghi an toàn (mục 8). Không có truy vấn phức tạp.
- **Điểm gãy:** nhiều **máy** cùng ghi một sổ (khoá file chỉ có tác dụng trong một máy) → lúc đó chuyển sang C, hoặc chia sổ theo máy.

### Cách E — Event sourcing thuần: chỉ có nhật ký, trạng thái luôn tính lại

- **Ưu:** một nguồn duy nhất tuyệt đối; tua lại được tới bất kỳ thời điểm nào.
- **Nhược:** muốn biết "bây giờ" phải đọc cả nhật ký; người không mở một file ra là thấy được. Sửa logic tính trạng thái = mọi lịch sử
  bị diễn giải lại.
- **Điểm gãy:** nhật ký dài (hàng triệu dòng) → phải chụp ảnh trạng thái định kỳ (snapshot), tức là quay về gần cách D.

## 8. Bảng so sánh

| | Máy đọc không cần AI | Người đọc bằng mắt | Lịch sử | Nhiều bên ghi an toàn | Chi phí vận hành | Hợp quy mô |
|---|---|---|---|---|---|---|
| A. Lời văn | không | có | tuỳ | không | thấp, nhưng token cao | không hợp |
| B. Mỗi bên một sổ | có | có | không | **không** | thấp | không hợp |
| C. Database | có | không | tự dựng | có, nhiều máy | cao | lớn, nhiều máy |
| **D. JSON + nhật ký** | **có** | **có** | **git + nhật ký** | **có, một máy** | **~0** | **nhỏ → vừa** |
| E. Chỉ nhật ký | có | khó | tuyệt đối | có | thấp | vừa, cần snapshot |

**Quy luật rút ra:** chọn chỗ giữ trạng thái **rẻ nhất mà vẫn có một người ghi cho mỗi ô**. Chuyển lên database khi (và chỉ khi) có nhiều
máy cùng ghi — không phải vì "cho chuyên nghiệp".

---

## 9. Ghi an toàn: hai bên cùng lúc, và máy sập giữa chừng

Single writer giải quyết "ai được ghi". Còn hai tai nạn vật lý:

**Tai nạn 1 — hai tiến trình cùng đọc-sửa-ghi.** Controller (chạy mỗi 5 phút) và lệnh "duyệt" của chủ cùng lúc đọc sổ, mỗi bên sửa một
việc, bên nào ghi sau thì **xoá mất** thay đổi của bên kia (gọi là **lost update**).
→ Cả hai đi qua **cùng một khoá file**: muốn đọc-sửa-ghi thì phải giữ khoá. Controller dùng khoá **không chờ**: đang có người giữ thì bỏ
lượt này, 5 phút sau thử lại (vòng reconcile chịu được bỏ lượt — L02). Lệnh của chủ thì **chờ** khoá, vì người đang đợi kết quả.

**Tai nạn 2 — máy sập giữa lúc ghi file.** File sổ ghi được một nửa → JSON hỏng → sáng ra không đọc được gì.
→ **Ghi ra file tạm rồi đổi tên** đè lên file thật. Trên macOS/Linux, đổi tên trong cùng một ổ đĩa là **nguyên tử** (atomic: hoặc xảy ra
trọn vẹn, hoặc không xảy ra): người đọc luôn thấy bản cũ nguyên vẹn hoặc bản mới nguyên vẹn, không bao giờ thấy nửa vời.

Nhật ký thì không cần đổi tên: mỗi lần chỉ **nối thêm một dòng**. Nếu sập giữa dòng, chỉ dòng cuối hỏng — bỏ dòng đó, mọi dòng trước vẫn
đúng. Đây là một lý do nữa để nhật ký chỉ-thêm: **hỏng thì hỏng ít**.

**Tai nạn 3 (đặc thù của AI) — thợ sửa sổ.** Thợ làm trong bản sao riêng của dự án, mà sổ việc lại nằm trong dự án → về lý thuyết thợ
sửa được bản sổ trong nhánh của mình. Hai lớp chặn:
- Bộ chấm có danh sách **file chỉ lõi được ghi** (sổ việc, sổ nhận…). Nhánh nào đụng vào → trượt ngay ở bước rẻ, trước khi chạy test.
- Controller không bao giờ đọc sổ từ nhánh của thợ; nó đọc sổ ở bản chính.

---

## 10. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 dự án, vài việc/tuần | một sổ, một controller | gần như không | cách D như trên |
| **Vừa** — nhiều dự án, chục việc/ngày | mỗi dự án một sổ; nhật ký lớn dần | nhật ký đọc chậm (mỗi lần tìm "lượt chạy gần nhất" phải đọc cả file); việc định kỳ sinh hàng trăm dòng | cắt nhật ký theo tháng; việc lặp lại sinh **một dòng mới cho mỗi lần đến hạn** (mã việc + ngày), không sửa dòng gốc |
| **Lớn** — nhiều máy cùng nhận việc | khoá file chỉ có tác dụng trong một máy | hai máy cùng giao một việc | chuyển sổ sang database có giao dịch, **hoặc** mỗi việc có "hợp đồng thuê" có hạn giờ (lease): máy nào giữ lease thì máy đó làm, hết giờ không gia hạn thì máy khác nhận |

Ở cả ba quy mô, **luật một người ghi cho mỗi ô không đổi**. Thứ đổi chỉ là *cơ chế* khoá.

Điều thường bị bỏ quên khi lớn: **khuôn của sổ cũng phải có phiên bản** (ô `version`). Thêm một ô mới mà controller cũ chưa hiểu → nó phải
từ chối đọc chứ không được đoán.

---

## 11. Bốn nền tảng — ghi an toàn và khoá file khác nhau thế nào

| | Đổi tên nguyên tử | Khoá file | Ghi chú |
|---|---|---|---|
| **macOS** | `rename()` nguyên tử trong cùng ổ | `flock` — **khoá tự nguyện** (advisory): chỉ chặn ai cũng xin khoá; chương trình không xin thì vẫn ghi được | ổ mạng (SMB) và thư mục đồng bộ iCloud có thể phá cả hai bảo đảm → để sổ trạng thái **ngoài** thư mục đồng bộ |
| **Linux** | như macOS | `flock` / `fcntl`, cũng tự nguyện | giống macOS |
| **Windows** | đổi tên đè file đang mở thường **lỗi**; dùng `ReplaceFile`/`MoveFileEx` (Python: `os.replace`) | `LockFileEx` — **khoá bắt buộc**: tiến trình khác bị chặn đọc/ghi thật | phần mềm diệt virus hay giữ file vài mili-giây → cần thử lại khi đổi tên |
| **iOS / Android** | app không tự chạy nền 5 phút, nên không làm controller | — | nhưng chính app di động giữ trạng thái đúng mẫu này: **SQLite chế độ WAL** (Core Data trên iOS, Room trên Android) = một nhật ký ghi-trước + bảng trạng thái, sập giữa chừng vẫn khôi phục được |

Điểm đáng nhớ: SQLite trong mọi điện thoại chạy đúng ý tưởng của bài — **ghi vào nhật ký trước, rồi mới đổi bảng**; sập thì đọc nhật ký để
khôi phục. Cơ sở dữ liệu lớn (PostgreSQL) cũng vậy (WAL: write-ahead log).

---

## 12. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ là cách A + B.** Trạng thái một việc nằm rải ở ít nhất năm chỗ, mỗi chỗ một khuôn, nhiều bên cùng ghi:

| Chỗ | Ai ghi |
|---|---|
| phiếu `inbox/*.md` mỗi phòng (trạng thái nằm trong câu chữ + dòng trạng thái cuối file) | phòng gửi, phòng nhận, bộ định tuyến |
| `company/records/tasks.jsonl` | `kit company send`, dispatch tick, conductor đêm |
| `docs/ai/WORKBOARD.md` (ai đang giữ mảng nào) | mọi phiên Claude bằng tay |
| `HANDOFF.md` mỗi dự án | phiên sắp hết ngữ cảnh |
| sổ nghiệm thu từng phòng, claim trong `kg/claims/` | QA, GD, phiên nền |

Tuần W48 có **138 lần** việc bị trả lại hoặc kẹt — phần lớn là các sổ này lệch nhau, đúng câu chuyện mục 1. Hệ cũ còn phải có luật "không
`git stash`" vì nhiều phiên làm chung một cây thư mục.

**Lõi mới là cách D.** Mở `~/Documents/GitHub/Unity/sanne-core/core.py`:

| Ý trong bài | Chỗ trong code |
|---|---|
| bảy trạng thái cố định | dòng đầu file: `STATUS = ('todo', 'running', 'grading', 'review', 'passed', 'done', 'blocked')` |
| sổ nằm trong dự án, nhật ký nằm ngoài | `BOOK = 'production/features.json'` trong repo game; `runs.jsonl` ở `~/.sanne-core/<game>/` |
| file chỉ lõi được ghi | `PROTECTED = (BOOK, ACCEPTED, …)`; bộ chấm trượt nếu nhánh đụng vào (`def grade`) |
| kiểm khuôn, giá trị lạ → từ chối | `def validate` (dùng cho cả đọc sổ lẫn kiểm sổ nháp `core.py lint`) |
| ghi tạm rồi đổi tên | `Game.save`: ghi `.tmp` rồi `replace` |
| nhật ký chỉ nối thêm | `Game.log`: mở file chế độ `'a'`, ghi một dòng |
| khoá không chờ cho controller, có chờ cho lệnh của chủ | `def tick_game`: `flock(... LOCK_NB)`, bỏ lượt nếu bận; `main()` các lệnh `add/accept/reject/retry`: `flock(LOCK_EX)` chờ |
| `passes = true` chỉ ở bộ chấm và lệnh duyệt | cuối `def grade`; nhánh `accept` trong `main()` (chỉ khi đang `review`) |
| hết hạn mức không tính là trượt | `def watch`: thấy lỗi hạn mức → `status = 'todo'`, không tăng `attempts` |
| việc định kỳ sinh dòng mới theo ngày | `def dispatch` + `def occurrences`: mã `<việc>-YYYYMMDD` |
| ghi chú tiến độ của thợ | thư mục `production/progress/` — thợ được ghi dù nằm ngoài `touches` (`gates/touches.py`) |

Sổ nhận `docs/production/accepted.jsonl` của PhantomJoker là một nhật ký chỉ-thêm thứ hai: mỗi việc đạt một dòng (ngày, việc, ai nhận,
commit). Đây là thước đo đầu ra chính (L09).

---

## 13. Bài tập (5 phút, không cần máy)

Với mỗi tình huống, nói: có vi phạm "một người ghi" không? Nếu có, sửa thế nào? Đáp án ở cuối.

1. Thợ AI làm xong, ghi `"status": "done"` vào sổ trong nhánh của mình rồi dừng.
2. Người chủ mở `features.json` bằng trình soạn thảo, đổi một việc từ `blocked` sang `todo`.
3. Bộ đo hằng tuần đọc nhật ký để đếm số lượt trượt.
4. Controller thấy nhật ký có một dòng sai (ghi nhầm mã việc), mở file xoá dòng đó.
5. Hai controller trên hai máy Mac khác nhau cùng trỏ vào một sổ trong thư mục đồng bộ iCloud.
6. AI ở bước giao việc (bước 1, L00) viết thêm một tiêu chí vào việc đang `running` vì "chợt nghĩ ra".

---

## Tóm tắt một dòng

**Một câu hỏi một chỗ tra, mỗi ô một người ghi, trạng thái là danh sách cố định với chuyển đổi cố định, và mọi chuyện đã xảy ra nằm
trong nhật ký chỉ-thêm — thợ AI chỉ có code của mình và ghi chú tiến độ, không bao giờ ghi sổ.**

**Giờ bạn biết thêm:** single source of truth, single writer, append-only log, event sourcing, máy trạng thái hữu hạn, enum, lost update,
khoá tự nguyện / bắt buộc, ghi nguyên tử (ghi tạm rồi đổi tên), WAL, version của khuôn.

**Bài sau (L02):** Controller không dùng AI — vòng reconcile chạy thế nào mỗi 5 phút, vì sao cùng đầu vào phải ra cùng quyết định, chống
giao trùng ra sao, và vì sao nó *không* cố đoán "AI đang kẹt".

---

<details><summary>Đáp án bài tập</summary>

1. **Vi phạm** — `status` không phải ô của thợ. Không cần sửa luật: bộ chấm thấy nhánh đụng file chỉ lõi được ghi → trượt. Thợ chỉ cần
   dừng; tiến trình thoát là tín hiệu.
2. **Vi phạm cách ghi** (không phải vi phạm quyền — chủ có quyền). Sửa tay bỏ qua khoá, kiểm khuôn và nhật ký. Dùng lệnh "thử lại".
3. Không vi phạm — chỉ đọc.
4. **Vi phạm chỉ-thêm.** Thêm một dòng sự kiện "đính chính" trỏ tới dòng sai; không xoá. Lịch sử phải còn "lúc đó đã ghi gì".
5. **Vi phạm thực tế**: khoá file không có tác dụng giữa hai máy, iCloud còn có thể tạo bản xung đột. Một máy một sổ, hoặc lease / database.
6. **Vi phạm** — tiêu chí chỉ đổi qua người chủ, và không đổi giữa lượt đang chạy (thợ đang làm theo tiêu chí cũ). Trả việc về `todo` bằng
   lệnh, sửa tiêu chí, rồi giao lại.

</details>

## Thuật ngữ

- **Single source of truth** — mỗi câu hỏi chỉ có một chỗ để tra.
- **Single writer** — mỗi ô dữ liệu chỉ một bên được ghi.
- **Append-only log / JSONL** — nhật ký chỉ nối thêm; mỗi dòng một bản ghi JSON.
- **Event sourcing** — lấy chuỗi sự kiện làm gốc, trạng thái hiện tại là thứ tính ra.
- **Máy trạng thái hữu hạn** — tập trạng thái cố định + chuyển đổi cố định + ai được kích hoạt.
- **Enum** — danh sách giá trị cho phép, ngoài danh sách là lỗi.
- **Lost update** — hai bên cùng đọc-sửa-ghi, bên ghi sau xoá thay đổi của bên trước.
- **Khoá tự nguyện / bắt buộc** — chỉ chặn ai cũng xin khoá / hệ điều hành chặn thật.
- **Ghi nguyên tử** — hoặc xảy ra trọn vẹn hoặc không; ở đây: ghi file tạm rồi đổi tên.
- **WAL** (write-ahead log) — ghi nhật ký trước, đổi dữ liệu sau; sập thì khôi phục từ nhật ký.
- **Lease** — quyền giữ việc có hạn giờ, hết hạn thì bên khác nhận được.
