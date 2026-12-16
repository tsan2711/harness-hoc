# Bài L10 — Tri thức: gói mảng thay phòng ban, AI tự tìm khi cần — và khi nào mới dựng RAG, embedding, graph, bộ nhớ

> **Bạn đã biết** (L00, L05, L07): harness chỉ giữ năm thứ model không tự làm được; lời giao chỉ có **con trỏ** tới gói mảng, không dán nội
> dung; AI chấm nhận phần "Rubric" của gói mảng; thợ có ô trí nhớ là ghi chú tiến độ.
> **Bài này trả lời một câu hỏi thật của chủ:** *"Sao memory và knowledge base làm đơn giản vậy, không triển khai graph theo nhu cầu sử
> dụng, embedding…?"* — bằng cách mổ từng kỹ thuật (RAG, embedding, graph, bộ nhớ), nói rõ chúng **giỏi ở đâu**, **hỏng ở đâu**, harness
> phải giữ phần nào của tri thức, và **điều kiện đo được** để dựng từng cái — tức "theo nhu cầu" nghĩa là gì, cụ thể.
> Đọc khoảng 30 phút. Bài dài nhất chặng.

---

## 1. Câu chuyện

Một nhóm làm game muốn trợ lý AI "nhớ mọi thứ". Họ dựng đủ bộ:

- mọi hội thoại, mọi tài liệu cắt thành mảnh, biến thành **vector** (embedding), cất vào kho vector;
- một **đồ thị tri thức**: AI đọc mỗi tài liệu, rút ra "thực thể" và "quan hệ";
- đầu mỗi phiên, hệ tự tìm 20 mảnh "liên quan nhất" và **chèn** vào lời mở đầu.

Một năm sau: kho 474 MB, 83% là hội thoại cũ. Câu "dùng hàm nào để bật đổ bóng" trả về cách làm của **bản Unity năm ngoái** — đúng về chữ,
sai về sự thật, vì engine đã đổi. Đồ thị có 350 "sự thật", **350 cái vẫn đánh dấu còn đúng** — không cái nào từng bị xét lại. Mỗi phiên
mở đầu bằng vài nghìn token tài liệu "liên quan", phần lớn không dùng tới.

Nhóm thử tắt hết, cho AI tự `grep` (tìm theo chữ) và đọc file. Kết quả công việc **không tụt**. Chi phí giảm.

Câu hỏi không phải "RAG tốt hay xấu". Câu hỏi là: **cái nào giải bài toán nào, và bài toán đó có đang xảy ra không?**

## 2. Dừng 30 giây

- Tri thức của một dự án game gồm những **loại** nào? (gợi ý: có loại máy kiểm được, có loại chỉ người biết, có loại hết hạn)
- Câu trả lời "đúng về chữ, sai về sự thật" ở trên — lỗi nằm ở khâu **tìm**, hay ở khâu **lưu**?
- Nếu AI đã tự `grep` và đọc file rất giỏi, thì harness còn phải làm gì với tri thức?

---

## 3. Ý chính trong một câu

> **Tri thức là file thường do người/AI viết, có nguồn gốc và phạm vi hiệu lực; AI tự tìm bằng công cụ khi cần (không tự chèn); harness
> chỉ giữ phần AI không tự biết — nguồn gốc bất biến, phạm vi phiên bản, hết hạn theo sự kiện, chỉ ghi thêm; mọi chỉ mục (vector, full-text,
> graph) chỉ là bản dẫn xuất xoá được — và chỉ dựng khi một phép đo chỉ ra khâu tìm đang trượt vì đúng lý do chỉ mục đó chữa.**

Câu hỏi thứ hai mục 2: lỗi "đúng chữ, sai sự thật" nằm ở khâu **lưu** — tri thức không mang phạm vi phiên bản, không ai đánh dấu nó cũ.
Một bộ tìm giỏi hơn (vector tốt hơn, graph đẹp hơn) **tìm ra cái sai nhanh hơn**. Đó là lý do bài này bắt đầu từ lưu, không từ tìm.

---

## 4. Các loại tri thức — trả lời câu đầu

| Loại | Ví dụ | Đặc tính | Ai nên giữ |
|---|---|---|---|
| **Tri thức chung** | C# là gì, Unity dùng hệ toạ độ tay trái | model đã biết từ huấn luyện | model; đừng viết lại |
| **Quy ước không chuẩn** của dự án | "mọi sự kiện đi qua EventBus, không dùng UnityEvent"; "không viền đen quanh sprite" | model **không** tự đoán được; nghiên cứu cho thấy đây là loại file ngữ cảnh *có* giúp | file ngắn trong kho, nạp đúng lúc |
| **Bẫy (gotcha)** gắn phiên bản | "Unity 7000.0 a23: `X.Bake()` treo nếu gọi trong `OnValidate`" | **hết hạn theo sự kiện** (nâng engine), không theo thời gian | file có phạm vi phiên bản + lệnh kiểm |
| **Quyết định** | "chọn VFX Graph, bỏ RenderMeshInstanced — vì quá chậm" | cần **lý do + ai quyết + lúc nào**; có thể bị thay | file chỉ ghi thêm (ADR), không sửa đè |
| **Trạng thái** | việc nào đang làm, đạt chưa | đổi liên tục | **sổ việc + nhật ký** (L01), không phải "tri thức" |
| **Gu / sở thích** của chủ | "ghét bảng điều khiển 40 biểu đồ" | chỉ chủ biết; ít đổi | bộ nhớ về con người (mục 9) |
| **Ảnh tham chiếu, rubric** của một mảng | ảnh ref art, chuẩn âm lượng | theo mảng nghề | **gói mảng** (mục 6) |

Không có loại nào ở trên cần "nhớ mọi hội thoại". Hội thoại là **nguồn thô**; tri thức là thứ được rút ra, có nguồn, có phạm vi.

---

## 5. Từng kỹ thuật — nó là gì, chạy thế nào, giỏi ở đâu, hỏng ở đâu

### 5a. Tìm theo chữ — `grep`, ripgrep

**Là gì:** quét file tìm đúng chuỗi hoặc mẫu (regex). Không cần dựng gì trước.

**Chạy:** đầu vào là mẫu (`"EventBus"`), xử lý là đọc mọi file, đầu ra là danh sách dòng khớp. ripgrep quét vài trăm MB mã trong dưới 1
giây.

- **Giỏi:** code và tài liệu kỹ thuật dùng **tên chính xác** (tên hàm, tên lớp, mã lỗi). Luôn **mới** — đọc file hiện tại, không có chỉ mục
  cũ. Không lộ dữ liệu ra dịch vụ ngoài. AI dùng được **lặp lại**: tìm → đọc → nghĩ ra từ mới → tìm tiếp (*agentic search*).
- **Hỏng:** khi không biết từ chính xác — hỏi "cách làm nhân vật chớp sáng khi trúng đòn" mà code gọi là `HitFlash`. (AI giỏi thì thử vài
  từ: "flash", "hit", "blink" — thường vẫn tìm ra.) Hỏng thật khi kho **rất lớn** (hàng chục GB) hoặc **không phải chữ** (ảnh, âm thanh).

### 5b. Tìm toàn văn có xếp hạng — BM25 / FTS

**Là gì:** dựng trước một **chỉ mục đảo** (từ → danh sách tài liệu chứa từ đó) và xếp hạng theo độ hiếm của từ (BM25). SQLite FTS5,
Elasticsearch.

- **Giỏi:** kho lớn (nhanh hơn quét), câu hỏi nhiều từ, cần xếp hạng "tài liệu nào khớp nhất".
- **Hỏng:** vẫn là khớp chữ (cùng điểm yếu với grep về từ đồng nghĩa); chỉ mục **cũ** khi file đổi mà chưa dựng lại.

### 5c. Embedding và tìm theo nghĩa (vector search)

**Là gì:** một model nhỏ biến mỗi đoạn văn thành một **dãy số** (vector, ví dụ 1.024 số). Hai đoạn **nghĩa gần nhau** → hai vector gần nhau
(đo bằng *cosine similarity* — góc giữa hai vector). "Nhân vật chớp sáng khi trúng đòn" và `HitFlash: tint sprite white on damage` có thể
gần nhau dù không chung từ nào.

**Chạy (pipeline):**

```
LÚC GHI:  tài liệu → cắt mảnh (chunk, ~300–800 từ) → model embedding → vector → kho vector (+ con trỏ về mảnh gốc)
LÚC TÌM:  câu hỏi → model embedding → vector → tìm k vector gần nhất (ANN: HNSW…) → trả k mảnh
```

- **Giỏi:** ngôn ngữ tự nhiên, **từ đồng nghĩa**, đa ngôn ngữ (hỏi tiếng Việt, tài liệu tiếng Anh), kho lớn văn xuôi (biên bản, tài liệu
  thiết kế, ticket hỗ trợ), câu hỏi mơ hồ khi người hỏi không biết thuật ngữ.
- **Hỏng:**
  - **tên chính xác** — vector của `GetComponentInChildren` và `GetComponentsInChildren` gần như trùng; grep phân biệt ngay;
  - **cắt mảnh** làm đứt ngữ cảnh (định nghĩa ở mảnh 3, cảnh báo ở mảnh 4);
  - **cũ**: code đổi mà vector không dựng lại → trả về code không còn tồn tại;
  - **không có khái niệm đúng/sai, mới/cũ**: mảnh "bản Unity năm ngoái" gần nghĩa y như mảnh mới — vector không biết phiên bản;
  - tốn: model embedding, kho vector, dựng lại khi đổi; và dữ liệu thường đi qua dịch vụ ngoài.

### 5d. RAG — Retrieval-Augmented Generation

**Là gì:** không phải một kỹ thuật tìm — là **cách dùng** kết quả tìm: *hệ thống* tìm trước rồi **chèn** k mảnh vào ngữ cảnh model, model
trả lời dựa trên đó. Thường dùng 5c (hoặc 5b, hoặc lai cả hai — *hybrid* + *rerank*).

- **Giỏi:** model **không có công cụ** (chatbot hỏi đáp một lượt), cần trả lời nhanh, một lần, trên kho tài liệu riêng. Đây là bài toán RAG
  sinh ra để giải — năm 2020, khi model chưa tự gọi công cụ được.
- **Hỏng với agent:** **hệ thống** quyết định model thấy gì, trước khi model biết mình cần gì. Chèn sai thì model bị dẫn sai; chèn thừa thì
  tốn token mỗi lượt (câu chuyện mục 1). Agent tự tìm thì **model** quyết định, và tìm lại được khi lần đầu sai.

Phân biệt quan trọng nhất của bài: **chỉ mục** (5b, 5c) là công cụ — có thể đưa cho agent dùng như grep. **RAG tự chèn** là chính sách —
hệ đích bỏ chính sách, giữ quyền dùng công cụ.

### 5e. Đồ thị tri thức (knowledge graph)

**Là gì:** **nút** (thực thể: hệ thống `Combat`, file `Damage.cs`, quyết định ADR-7) và **cạnh** (quan hệ: `Combat --phụ thuộc--> EventBus`,
`ADR-7 --thay thế--> ADR-3`). Lưu trong graph DB (Neo4j) hoặc đơn giản là file danh sách cạnh.

Hai cách dựng, khác nhau một trời một vực:

| | Dựng **tất định** từ cấu trúc có sẵn | Dựng bằng **AI rút trích** từ văn xuôi |
|---|---|---|
| Ví dụ | phân tích code (tree-sitter): ai gọi ai, file nào import gì; `.meta` Unity: prefab nào dùng asset nào; khai báo tay `depends_on` | AI đọc tài liệu, đoán "thực thể" và "quan hệ" |
| Cùng đầu vào → | **cùng kết quả** | kết quả khác mỗi lần |
| Chi phí | ~0 token | token cho mỗi lần ghi |
| Sai thì | là bug, sửa được | khó biết sai |

- **Giỏi:** câu hỏi **nhiều bước theo quan hệ** (*multi-hop*): "đổi `EventBus` thì những hệ nào, test nào bị ảnh hưởng?", "quyết định nào
  đang dựa trên giả định đã bị thay?". Grep phải lặp nhiều vòng; graph trả lời một truy vấn. Và **lan truyền**: một nút đổi → đánh dấu mọi
  nút phụ thuộc là "nghi cũ".
- **Hỏng:** graph AI rút trích thì **đắt và không ổn định**; graph nào cũng **cũ** nếu không dựng lại khi nguồn đổi; và câu hỏi một bước
  ("hàm X ở đâu") thì grep nhanh hơn.

### 5f. "Bộ nhớ" cho agent (memory)

Ba loại, theo khoa học nhận thức:

| Loại | Nghĩa | Ví dụ | Hệ đích giữ ở |
|---|---|---|---|
| **Episodic** (sự kiện) | đã xảy ra gì | "lượt 2 thử Shader Graph và hỏng" | ghi chú tiến độ của việc + nhật ký (L01) |
| **Semantic** (sự thật) | điều gì đúng | "bản này `X.Bake()` treo trong `OnValidate`" | file tri thức có phạm vi (mục 7) |
| **Procedural** (cách làm) | làm thế nào | "quy trình xuất model sang Unity" | skill / gói mảng (mục 6) |

Các sản phẩm bộ nhớ (mem0, Zep, Letta…) cố giải cả ba bằng một hệ. Điều đáng học là **chỗ chúng hội tụ** (mục 8), không phải cài nguyên
một sản phẩm.

---

## 6. Gói mảng — tri thức nghề thay cho phòng ban

Hệ cũ có "phòng art", "phòng QA"… là **agent** chạy liên tục, gửi phiếu cho nhau. Hệ đích giữ **tri thức** của nghề, bỏ **tiến trình**:

```
domains/<mảng>/README.md
  ## Tri thức cục bộ   ← con trỏ tới tài liệu nghề trong kho game (art-bible, quy ước, skill)
  ## Ảnh ref / Nguồn tham khảo
  ## Rubric            ← tiêu chí nghề, ngắn, cho AI chấm
```

Đường đi của gói mảng — **ba tầng tiết lộ dần** (*progressive disclosure*, cách Anthropic thiết kế Skills):

| Tầng | Ai thấy | Khi nào | Kích thước |
|---|---|---|---|
| 1. **tên + đường dẫn** gói | thợ | luôn, trong lời giao (một dòng) | vài chục token |
| 2. **README** gói | thợ | khi thợ tự mở | ~20 dòng |
| 3. **tài liệu nghề** README trỏ tới | thợ | khi thợ cần chi tiết | tuỳ |
| — **Rubric** | AI chấm | luôn, dán vào lời chấm | vài dòng |

Vì sao không còn phòng ban dạng agent: nghiên cứu của Google (2025) cho thấy nhiều agent phối hợp làm **tụt 39–70%** ở việc tuần tự; Cognition
(Devin) rút ra "một luồng ghi + người chấm sạch" chạy tốt hơn "quản lý ra lệnh cho nhân viên". Nghề vẫn cần — ở dạng **dữ liệu** mà thợ đọc
và người chấm dùng.

---

## 7. Phần harness phải giữ — trả lời câu thứ ba

AI tự tìm giỏi. Nhưng có những thứ về tri thức mà **model mạnh hơn cũng không tự biết**, vì chúng là **sự kiện bên ngoài** trọng số:

| Harness giữ | Vì sao model không tự làm được | Cơ chế |
|---|---|---|
| **Nguồn gốc bất biến** | model không biết câu này do ai nói, trong commit nào | mỗi mục có `origin`: kênh (chủ / agent / công cụ / nguồn ngoài), tham chiếu (commit, URL), **trích nguyên văn** — máy kiểm trích có thật trong nguồn bằng so chuỗi |
| **Phạm vi hiệu lực** | model không biết dự án đang ở bản Unity nào khi đọc một ghi chú cũ | `scope`: mảng, **bản engine**, thư mục áp dụng |
| **Hết hạn theo sự kiện** | model không thấy sự kiện "vừa nâng Unity" | file phiên bản engine đổi → mọi mục lệch phạm vi chuyển **`suspect`** (nghi cũ), **không xoá** |
| **Chỉ ghi thêm** | sửa đè thì mất "lúc đó ta tin gì" — cần để hiểu vì sao đã quyết như vậy | mục mới **thay thế** mục cũ (`superseded_by`), mục cũ vẫn còn |
| **Kiểm lại bằng máy** | model "nhớ" không phải bằng chứng | mục có `check` (lệnh) → chạy lại khi `suspect`; đỏ → rút (`retracted`) |
| **Ngân sách ngữ cảnh** | model không chặn được thứ bị chèn vào nó | file nạp sẵn có trần (CLAUDE.md ≤ 150–200 dòng); còn lại nạp khi cần (luật theo đường dẫn, skill, gói mảng) |

**Hết hạn theo sự kiện, không theo thời gian.** Một số hệ bộ nhớ cho tri thức "phai" theo ngày (đường cong quên Ebbinghaus). Tri thức kỹ
thuật không phai theo ngày: một bẫy của Unity 6 đúng mãi với Unity 6, và sai ngay hôm nâng lên Unity 7. Thứ làm nó cũ là **sự kiện**.

**Bộ đếm có ích / có hại** (từ nghiên cứu ACE): mỗi mục tri thức đếm số lần việc dùng nó **đạt** / **trượt** — đếm từ **kết quả bộ chấm**,
không từ AI tự đánh giá. Mục hay đi cùng trượt là mục cần xem lại.

---

## 8. Bằng chứng bên ngoài — vì sao chọn đơn giản

| Nguồn | Nói gì | Độ tin |
|---|---|---|
| Sen et al. 2026, "Is Grep All You Need?" | grep thường **chính xác hơn** truy xuất vector; điểm phụ thuộc vào harness và cách gọi công cụ nhiều hơn vào kho | vừa (bộ câu hội thoại, không phải code) |
| Letta, "Is a filesystem all you need?" | agent chỉ dùng công cụ file đạt ~74% trên LoCoMo, hơn hệ graph của mem0 (~68%) | vừa (tự đo) |
| Gloaguen et al. 2026 (ICLR workshop) | file ngữ cảnh **không** tăng tỉ lệ thành công nói chung, **tăng chi phí >20%**; tổng quan repo vô ích; **quy ước không chuẩn thì có ích** | cao (ablation độc lập) |
| Đội Claude Code (Boris Cherny) | tìm kiểu agent "thắng mọi thứ, cách xa"; bỏ chỉ mục vì **cũ khi code đổi** và **riêng tư** | thứ cấp |
| ACE (2025) | để AI **tóm tắt lại toàn bộ** kho tri thức làm sụp: 18.282 → 122 token một bước, độ chính xác tụt dưới mức không có kho | vừa |
| Zep, mem0, agentmemory | **không ai còn ghi đè/xoá** — đánh dấu hết hiệu lực, giữ lịch sử | hội tụ nhiều nguồn |
| Zep (tự đo) | thắng ngữ cảnh đầy đủ nói chung, nhưng **tụt** đúng ở loại câu "tri thức đã đổi" | vừa — phản chứng trong chính bài |
| Audit LoCoMo | 6,4% đáp án sai; giám khảo AI nhận cả câu cố tình sai → benchmark bộ nhớ phổ biến **không phân biệt** được hệ đơn giản và hệ phức tạp | cảnh báo: đừng chọn kiến trúc theo điểm LoCoMo |
| Số đo nội bộ (hệ cũ) | thêm vector **không chữa** được lỗi tìm; pilot 865 thẻ chắt lọc (4,4M token) **không đạt cổng** | cao với chính dự án này |

Tóm lại hội tụ: (1) không ghi đè, (2) tìm tinh xảo không thắng rõ grep khi model mạnh và có công cụ, (3) chỉ quy ước không chuẩn đáng nạp
sẵn, (4) để AI viết lại toàn bộ kho là phá kho.

---

## 9. Năm cách giữ tri thức — so sánh

| Cách | Giỏi | Hỏng | Điểm gãy |
|---|---|---|---|
| **A. Không giữ gì**, model tự biết | rẻ | quy ước riêng, bẫy phiên bản, quyết định cũ đều mất | lần thứ hai lặp cùng lỗi |
| **B. Một file khổng lồ nạp sẵn** | đơn giản | tốn token mỗi lượt; Gloaguen: tổng quan vô ích | khi file > vài trăm dòng |
| **C. RAG tự chèn + vector + graph AI rút trích** (mục 1) | trả lời câu mơ hồ trên kho văn xuôi lớn | cũ, không phạm vi, tốn, model không quyết được mình thấy gì | khi engine nâng bản; khi đo thấy không giúp |
| **D. Sản phẩm bộ nhớ** (mem0, Zep, Letta server) | đóng gói sẵn | thêm dịch vụ; số liệu tự đo, tranh cãi; không biết phạm vi phiên bản engine | khi sản phẩm đổi API / ngừng (Letta V1 đã ngừng) |
| **E. File thường có nguồn gốc + phạm vi + hết hạn theo sự kiện; nạp dần; AI tự tìm; chỉ mục là dẫn xuất, dựng khi đo thấy cần** (hệ đích) | rẻ, mới, kiểm được, xoá chỉ mục không mất gì | kho văn xuôi rất lớn mà người hỏi không biết từ | → bật chỉ mục theo mục 10 |

---

## 10. "Theo nhu cầu" nghĩa là gì — điều kiện bật từng thứ

Đây là phần trả lời trực tiếp câu của chủ. Hệ đích **không cấm** embedding hay graph. Nó đặt **điều kiện đo được** để bật, và luật: **chỉ
mục luôn là bản dẫn xuất từ file, xoá đi dựng lại được, không bao giờ là nguồn thật** — nên bật hay tắt đều rẻ, không có di cư dữ liệu.

**Cách đo:** một **bộ ca tri thức** — 30–50 câu hỏi có đáp án biết trước, lấy từ việc thật, gồm ba loại:
1. câu thường ("quy ước sự kiện là gì");
2. câu **tri thức đã đổi** (đáp án cũ đã bị thay — đúng là phải trả lời theo cái mới);
3. câu **phải trả lời "không biết"** (không có trong kho — bịa là sai).

Chạy agent trên bộ ca, ghi **vì sao** trả lời sai. Lý do trượt quyết định bật gì:

| Đo thấy trượt vì | Bật | Không bật |
|---|---|---|
| **Không biết từ đúng** (code gọi `HitFlash`, hỏi "chớp sáng") lặp lại ≥ 20% ca trượt | chỉ mục **BM25 + embedding** dạng **công cụ** cho agent gọi (ví dụ `qmd`, MIT, có sẵn) — không tự chèn | không tự viết hệ RAG |
| **Kho quá lớn** để quét (grep > vài giây; hàng chục GB, nhiều kho) | chỉ mục toàn văn (FTS) | — |
| **Câu nhiều bước theo quan hệ** ("đổi X ảnh hưởng gì") chiếm phần lớn ca trượt, hoặc cần **lan `suspect`** | **graph tất định** từ code / `.meta` / khai báo `depends_on` | không dùng AI rút trích quan hệ |
| **Trả lời theo tri thức cũ** (loại 2) | **không phải** chỉ mục — sửa khâu **lưu**: phạm vi phiên bản, hết hạn theo sự kiện (mục 7) | vector/graph đẹp hơn không chữa được |
| **Bịa** thay vì "không biết" (loại 3) | sửa lời giao / tiêu chí chấm; tri thức có nguồn để kiểm | — |
| **Tài liệu không phải chữ** (tìm ảnh ref "giống cái này") | embedding **ảnh** cho thư viện ref | — |

Và **điều kiện tắt** (đo ngược — *ablation*): mỗi quý tắt từng chỉ mục / từng phần kho; kết quả bộ ca và số a/c (L09) **không tụt** → bỏ.

---

## 11. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 game, vài nghìn file | grep đủ | quy ước nằm rải rác | gói mảng + luật theo đường dẫn |
| **Vừa** — vài game + thư viện chung | tri thức trùng giữa game | bẫy của thư viện chung bị ghi ở 3 game, lệch nhau | tri thức chung ở **kho thư viện**, game trỏ tới; phạm vi có trường "kho" |
| **Lớn** — nhiều kho, nhiều năm, nhiều người | quét toàn bộ chậm; nhiều tài liệu văn xuôi; người mới không biết từ | tìm theo chữ trượt vì từ vựng; graph phụ thuộc cần cho phân tích ảnh hưởng | đây là lúc mục 10 bật chỉ mục và graph tất định — **như công cụ**, vẫn là dẫn xuất; tri thức có chủ sở hữu (mảng) để không ai sửa của ai |

---

## 12. Bốn nền tảng

| | Lưu ý |
|---|---|
| **macOS / Linux** | ripgrep, SQLite FTS5 có sẵn hoặc cài một lệnh; embedding chạy được tại chỗ (model nhỏ trên CPU / Apple Silicon) — dữ liệu không rời máy |
| **Windows** | như trên; chú ý đường dẫn `\` trong trường `scope.paths` — lưu dạng `/` và chuẩn hoá khi so; mã hoá file UTF-8 |
| **iOS / Android** | không chạy thợ; nhưng nếu **game** cần tìm theo nghĩa trên máy người chơi (ví dụ trợ lý trong game), cả hai có thư viện embedding tại chỗ (Core ML / NNAPI-LiteRT) — đó là bài toán **sản phẩm**, tách khỏi tri thức của hệ làm game |

---

## 13. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ** (`company/research/l10/03-tri-thuc-va-bo-nho.md` §0, `15-tong-quat-he-moi.md` §3):

| Thành phần | Quy mô | Bài học |
|---|---|---|
| `recall*`, `memhub`, `claims`, `distill`, `memory_*`, `kg`, `kb*` | ~6.000 dòng Python tự viết | câu chuyện mục 1 là chuyện thật |
| `company/state/recall.sqlite` (FTS5 + vector) | 474 MB, 22k mảnh, **83% là hội thoại** | lưu nguồn thô, không lưu tri thức |
| `kg/claims/*.jsonl` | 355 claim, **350/355 vẫn `live`**, không có phạm vi phiên bản | có khuôn hai mốc thời gian, cơ chế xét lại không chạy |
| recall tự chèn đầu phiên | token mỗi phiên dù không dùng | một phần của d = 0,92 (L09) |
| pilot 865 thẻ chắt lọc | 4,4M token, **không đạt cổng** | AI viết lại kho không thắng |

**Hệ đích:**

| Ý trong bài | Chỗ thật | Trạng thái |
|---|---|---|
| gói mảng 3 phần | `sanne-core/domains/{art,audio,design,engineering,governance,growth,intel,kit,platform,qa,release}/README.md` (11 gói, ~180 dòng tổng) | **có** |
| tầng 1 trong lời giao, tầng 2–3 thợ tự mở | `prompt_for` chỉ ghi đường dẫn tuyệt đối README (`domain_readme`) | **có** |
| Rubric cho AI chấm | `review` dán `domain_rubric(...)` | **có** |
| `lint` từ chối mảng lạ | `validate`: `domain` phải có README | **có** |
| file nạp sẵn có trần; luật theo đường dẫn | CLAUDE.md từng game, `.claude/rules/*.md` có `paths:` | **có** (từ hệ cũ, giữ) |
| bộ nhớ về con người | thư mục memory của Claude: chỉ điều về Bi + cách làm việc, không trạng thái | **có** |
| graph tất định + lan `suspect` | `tools/harness/kg.py suspect` (cạnh phụ thuộc, nút đổi sau nút phụ thuộc → nghi cũ) | **có** ở hệ cũ, giữ phần tất định |
| claim có `scope.engine`, `origin.quote`, `status=suspect` khi `ProjectVersion.txt` đổi, `check`, bộ đếm có ích/có hại | lược đồ trong `03` §3 | **chưa dựng** — thiết kế; `claims.py` chưa có trường `suspect` |
| bộ ca tri thức (3 loại câu) | `sanne-core/eval/search/` — 52 câu vi/en, loại `fact` / `decision` / `superseded` (tri thức đã đổi) / `abstain` (nguồn không đủ), mỗi câu có tệp đích + trích nguyên văn (bộ đo kiểm trích còn khớp trước khi chạy) | **có** (đêm 12-15, `f5be029`) |
| chỉ mục tìm toàn văn / embedding nếu đo thấy cần | `tobi/qmd` (MIT) thay ~2k dòng recall tự viết; `run.py --method qmd` đã có chỗ cắm | **có tín hiệu bật** — xem dưới |
| `recall.sqlite` + vector/router/distill | giữ nguyên tới W3, rồi chuyển ra kho lưu trữ ngoài repo, **không xoá** (xoá hẳn cần Bi duyệt) | chờ W3 |

**Số đo thật 12-16** (`python3 eval/search/run.py --method grep`, recall@5 = tệp đích nằm trong 5 kết quả đầu):

```
en  all  11/16  68.8%      vi  all  7/29  24.1%
en  superseded 0/2          vi  fact 2/13 15.4%
```

Đọc theo mục 10: câu **tiếng Việt diễn đạt lại** trượt vì từ vựng (tài liệu viết một kiểu, câu hỏi nói kiểu khác) — đúng dòng 1 của bảng
điều kiện, và đúng chỗ embedding giỏi (5c: đồng nghĩa, diễn đạt lại). Hai lưu ý trước khi bật: (1) bộ đo `grep` là tìm **máy móc** (tách từ
trong câu hỏi), không phải agent tự đổi từ và tìm lại — phải đo thêm cách agent tự tìm trên cùng bộ câu; (2) `superseded` en 0/2 là lỗi
**lưu** (mục 7), không chỉ mục nào chữa. Bước kế: chạy `--method qmd` (toàn văn + embedding) trên cùng bộ, bật làm **công cụ** nếu vi
tăng rõ mà en không tụt.

Nói thẳng câu trả lời cho chủ: **đơn giản là vì đã đo** — hệ phức tạp đã dựng, đã chạy một năm, đã không thắng tìm theo chữ trên chính dự án
này; còn bài toán thật (tri thức cũ theo phiên bản engine) nằm ở khâu lưu, mà hệ phức tạp không giải. Embedding và graph **chưa bị loại**: chúng
có điều kiện bật ở mục 10 — và embedding cho câu tiếng Việt đã chạm điều kiện đó, và vì chỉ là dẫn xuất nên bật lúc nào cũng được, không cần dọn đường trước.

---

## 14. Bài tập (5 phút, không cần máy)

Mỗi đề xuất: làm hay không, nếu làm thì ở dạng nào? Đáp án ở cuối.

1. "Chèn 10 mảnh liên quan nhất vào đầu mỗi lượt thợ cho chắc."
2. "Dùng AI đọc toàn bộ tài liệu design, rút thành đồ thị nhân vật–kỹ năng–hệ thống."
3. "Đổi bẫy `X.Bake()` thành nội dung mới khi Unity sửa lỗi, xoá dòng cũ."
4. "Người mới hỏi 'cái hiệu ứng chớp trắng' mãi không tìm ra — 30% ca trượt bộ ca vì từ vựng."
5. "Câu hỏi 'đổi `DamageCalc` thì test nào phải chạy' lặp lại mỗi tuần."
6. "Mỗi tối cho AI tóm tắt lại toàn bộ kho tri thức cho gọn."

---

## Tóm tắt một dòng

**Tri thức là file thường có nguồn gốc, phạm vi phiên bản, hết hạn theo sự kiện và chỉ ghi thêm; nghề sống trong gói mảng nạp dần; AI tự
tìm bằng công cụ; vector / full-text / graph chỉ là bản dẫn xuất, bật khi bộ ca tri thức chỉ ra đúng lý do trượt mà chúng chữa — và lỗi "đúng
chữ, sai sự thật" là lỗi lưu, không chỉ mục nào chữa được.**

**Giờ bạn biết thêm:** các loại tri thức, grep/agentic search, BM25 và chỉ mục đảo, embedding và cosine, chunking, ANN, RAG là chính sách
chèn chứ không phải kỹ thuật tìm, graph tất định vs AI rút trích, multi-hop và lan `suspect`, episodic/semantic/procedural, progressive
disclosure, hết hạn theo sự kiện, bộ đếm có ích/có hại, bộ ca tri thức 3 loại, ablation, chỉ mục là dẫn xuất.

**Bài sau (L11):** Đổi hệ thống = thí nghiệm — bộ việc chuẩn, việc cất riêng (holdout), chạy A/A, khoảng tin cậy, tắt thử từng thành phần,
và luật nhận thành phần mới.

---

<details><summary>Đáp án bài tập</summary>

1. **Không** — RAG tự chèn (5d): tốn mỗi lượt, model không chọn được. Muốn thì đưa chỉ mục làm **công cụ** — và chỉ khi bộ ca chỉ ra cần.
2. **Không** dạng AI rút trích (đắt, không ổn định). Nếu câu nhiều bước về quan hệ nhân vật–kỹ năng thật sự hay trượt → dựng graph
   **tất định** từ dữ liệu game (bảng ScriptableObject / JSON cấu hình đã có cấu trúc).
3. **Không xoá** — thêm mục mới có phạm vi bản mới, mục cũ `superseded_by` mục mới (chỉ ghi thêm). Ai đang ở bản cũ vẫn đọc đúng.
4. **Bật** chỉ mục BM25 + embedding (ví dụ `qmd`) **dạng công cụ** — đúng điều kiện mục 10 dòng 1.
5. **Graph tất định** từ code (ai gọi `DamageCalc`, test nào chạm file nào) — dòng 3 mục 10. Kiểm tra trước: `kg.py` hệ cũ đã có cạnh
   `tests`/`depends_on` chưa.
6. **Không** — ACE: tóm tắt lại toàn bộ làm sụp kho. Sửa theo **mục riêng lẻ** (delta), có nguồn.

</details>

## Thuật ngữ

- **Agentic search** — model tự tìm nhiều vòng bằng công cụ (grep, đọc file).
- **BM25 / chỉ mục đảo** — xếp hạng tài liệu theo từ khớp và độ hiếm của từ.
- **Embedding** — dãy số biểu diễn nghĩa; gần nghĩa → gần nhau (cosine).
- **Chunking** — cắt tài liệu thành mảnh trước khi embedding.
- **RAG** — hệ thống tìm trước rồi chèn vào ngữ cảnh model.
- **Knowledge graph** — nút + cạnh quan hệ; tất định (từ cấu trúc) hoặc AI rút trích.
- **Multi-hop** — câu hỏi phải đi qua nhiều quan hệ.
- **Episodic / semantic / procedural** — nhớ sự kiện / sự thật / cách làm.
- **Progressive disclosure** — nạp dần: tên → tóm tắt → chi tiết, khi cần.
- **Hết hạn theo sự kiện** — tri thức thành nghi cũ khi một sự kiện (nâng engine) xảy ra, không theo ngày.
- **Ablation** — tắt thử một thành phần, xem kết quả có tụt không.
- **Bản dẫn xuất** — dữ liệu dựng lại được từ nguồn, xoá không mất gì.
