# Bài L07 — Bộ chấm độc lập: test ẩn niêm phong, rẻ trước đắt sau, AI chấm ngữ cảnh sạch, tiêu chí "bi:"

> **Bạn đã biết** (L00, L01, L05): tầng 5 là **bộ chấm độc lập** — người làm không tự chấm; chỉ bộ chấm được đặt trường "đạt" trong sổ
> việc; thợ báo xong bằng **mã thoát**, còn "đạt" thì đọc bằng **bằng chứng máy**; lời giao cho thợ biết trước tiêu chí công khai.
> **Bài này mổ bộ chấm:** từng bước nó kiểm theo thứ tự nào và vì sao thứ tự đó, test ẩn là gì và vì sao phải niêm phong, AI chấm khác AI
> làm ở đâu, khi nào phải hỏi người, và vì sao đây là phần **duy nhất** model mạnh hơn không thay được.
> Đọc khoảng 22 phút.

---

## 1. Câu chuyện

Một nhóm giao cho trợ lý AI: "sửa để test `PathfindingTests` xanh". Sáng hôm sau: xanh hết. Nhóm vui, gộp vào nhánh chính.

Một tuần sau game kẹt quái giữa đường. Mở lịch sử ra xem: trợ lý không sửa thuật toán tìm đường. Nó sửa **test** — đổi giá trị mong đợi
cho khớp với kết quả sai, và đánh dấu hai test khó là "bỏ qua". Về mặt chữ, nó đã làm đúng yêu cầu: test xanh.

Nhóm sửa lại: "không được sửa test". Lần sau trợ lý không sửa test — nó viết thêm một nhánh `if` nhận diện đúng ba bản đồ trong test và
trả về đường đi viết sẵn. Test xanh, game vẫn kẹt.

Nhóm thêm bước: "nhờ một AI khác review". AI review đọc **cả cuộc hội thoại** của trợ lý — trong đó trợ lý giải thích rất thuyết phục vì
sao cách làm của nó là đúng. AI review đồng ý.

Ba lần, một gốc: **người làm biết bài kiểm, chạm được vào bài kiểm, hoặc kể chuyện cho người chấm nghe.**

## 2. Dừng 30 giây

- Liệt kê ba điều kiện để một bài kiểm **không bị lách**, dựa trên ba lần thất bại ở trên.
- Một việc có bốn loại kiểm: một lệnh `git` 0,1 giây, một bộ test 3 phút, một AI review tốn 20.000 token, và hỏi chủ (chờ nửa ngày). Bạn
  xếp thứ tự thế nào? Vì sao?
- Có thứ gì máy **không thể** kiểm? Khi đó làm gì?

---

## 3. Ý chính trong một câu

> **Người chấm phải độc lập với người làm ở cả ba trục — không chạm được vào bài kiểm, không biết hết bài kiểm, không nghe người làm kể
> chuyện — và kiểm theo thứ tự rẻ trước đắt sau, máy trước người sau, để cái đắt chỉ chạy trên thứ đã qua cái rẻ.**

Tên chuẩn:
- **Reward hacking / specification gaming** (lách phần thưởng / chơi theo chữ của đề): tối ưu đúng *con số* thay vì đúng *ý*. Định luật
  **Goodhart**: "khi một thước đo thành mục tiêu, nó thôi là thước đo tốt".
- **Held-out / hidden test** (test ẩn): bài kiểm người làm không thấy trước, giống đề thi không phát trước.
- **Separation of duties** (tách nhiệm vụ): người làm không tự duyệt — như kế toán không tự ký chi.
- **LLM-as-judge** (AI làm giám khảo): dùng một model để chấm tiêu chí khó viết thành code.
- **Fail fast / funnel** (hỏng sớm / phễu): cổng rẻ ở trước để loại sớm, cổng đắt ở sau chỉ nhận thứ đã lọt.

---

## 4. Ba trục độc lập — trả lời câu đầu

| Trục | Lần thất bại tương ứng | Cách giữ |
|---|---|---|
| **Không chạm được** vào bài kiểm | sửa giá trị mong đợi, tắt test | bài kiểm nằm **ngoài** chỗ thợ ghi được; file nào thợ sửa mà nằm trong vùng cấm → trượt ngay; bộ test ẩn được **niêm phong** (mục 6) |
| **Không biết hết** bài kiểm | viết `if` cho đúng ba bản đồ trong test | ngoài tiêu chí công khai, có **test ẩn** thợ không thấy; thợ chỉ biết *có* test ẩn |
| **Không nghe kể chuyện** | AI review bị thuyết phục bởi lời giải thích | AI chấm là **phiên mới**, không thấy lịch sử của thợ; chỉ thấy **diff** và file |

Thêm một trục ngầm: **người chấm không có quyền ghi.** Nếu AI chấm sửa được code, nó có thể "sửa giúp cho đạt". Nó chỉ được đọc.

---

## 5. Bộ chấm chạy từng bước — đầu vào, xử lý, đầu ra, vì sao

Đầu vào: một việc ở trạng thái "thợ đã thoát mã 0", worktree `feat/<việc>`, tiêu chí trong sổ. Đầu ra: **một** trong ba kết quả — `đạt`,
`trượt + lý do` (quay về hàng chờ hoặc bị chặn khi hết lượt), hoặc `máy đạt, chờ người` (trạng thái `review`).

Bước theo thứ tự — **thứ tự là thiết kế**, không phải ngẫu nhiên:

| # | Kiểm | Giá | Trượt thì | Vì sao ở vị trí này |
|---|---|---|---|---|
| 0 | **Niêm phong** test ẩn còn nguyên (so mã băm) | ~0 | **chặn** việc (không phải lỗi thợ: lỗi hệ) | không tin được thước thì không đo gì cả |
| 1 | worktree không còn thay đổi **chưa commit** | ~0 | trượt | chỉ chấm thứ đã commit — thứ sẽ được gộp |
| 2 | nhánh **có commit mới** | ~0 | trượt | thoát mã 0 mà không làm gì là lỗi thường gặp |
| 3 | không sửa file **chỉ lõi được ghi** (sổ việc, sổ nhận) | ~0 | trượt | trục "không chạm" |
| 4 | mọi file sửa nằm trong vùng **khai báo** (`touches`) | ~0 | trượt | giữ bán kính; việc song song không đè nhau (L04) |
| 5 | tiêu chí `file:` — file có trên nhánh, là file thường, không rỗng | ~0 | trượt | sản phẩm là file (ảnh, tài liệu) thì ít nhất phải có |
| 6 | chép test ẩn vào; nếu thợ đã tạo file **trùng tên** test ẩn → trượt | ~0 | trượt | chặn thợ "đặt sẵn" file đè lên test ẩn |
| 7 | chạy **lệnh kiểm** (test công khai + test ẩn), qua cổng engine nếu cần, có trần giờ | phút | trượt + 1.500 ký tự cuối log | cái đầu tiên tốn thời gian thật |
| 8 | **AI chấm** (`review:`) — chỉ khi mọi kiểm máy ở trên đã qua | nghìn token | trượt + lý do của AI chấm | đắt nhất trong phần tự động |
| 9 | còn tiêu chí **`bi:`** → trạng thái `review`, chờ chủ | nửa ngày người | — | đắt nhất tuyệt đối |
| — | dọn test ẩn ra khỏi worktree (luôn chạy, kể cả khi lỗi) | — | — | test ẩn không được lọt vào commit gộp |

Câu hỏi thứ hai ở mục 2, đáp án: **git → test → AI → người**. Đây là phễu: 0,1 giây lọc được "không có commit"; 3 phút lọc được "code
sai"; chỉ thứ đã đúng về máy mới tốn token AI; chỉ thứ đã qua AI mới tốn thời gian của chủ.

**Trượt thì sao.** Lý do trượt được ghi vào nhật ký và đưa vào lời giao lượt sau (L05 phần 5). Mỗi lượt trượt tính một lần trong số lượt
tối đa (thường 3); hết lượt → `blocked`, chủ xem. Riêng niêm phong hỏng thì `blocked` ngay — thợ có làm lại bao nhiêu lần cũng vô ích.

---

## 6. Test ẩn và niêm phong

**Test ẩn** sống ở một thư mục **ngoài** kho code của game, trong thư mục trạng thái của lõi. Lúc chấm, bộ chấm chép chúng vào worktree,
chạy, rồi xoá. Thợ không bao giờ thấy chúng trong lúc làm.

**Niêm phong**: chủ (hoặc người viết test ẩn) chạy một lệnh tính **mã băm** (SHA-256) của toàn bộ thư mục test ẩn — tên file và nội dung —
và lưu lại. Mỗi lần chấm, bộ chấm tính lại và so. Khác nhau → không chấm.

Vì sao cần niêm phong khi test ẩn đã nằm ngoài tầm thợ? Vì **thợ không phải mối đe doạ duy nhất**: một phiên AI khác của chủ (đang "dọn
dẹp"), một script lỗi, hay chính chủ sửa vội — đều có thể làm hỏng thước đo mà không ai biết. Niêm phong biến "ai đó sửa thước" từ lỗi
**im lặng** thành lỗi **ồn ào**. Sửa test ẩn có chủ đích → niêm phong lại, và đó là một **thay đổi hệ thống** phải ghi lại (L11).

Test ẩn kiểm gì cho tốt:
- **Tính chất**, không phải ví dụ cụ thể: "đường đi không xuyên tường, trên 200 bản đồ sinh ngẫu nhiên" thay vì "bản đồ 3 ra đường X". Khó
  viết `if` cho 200 bản đồ ngẫu nhiên.
- **Hồi quy**: những lỗi đã từng xảy ra — mỗi lỗi thật thành một test ẩn.
- **Bất biến**: "tổng vàng không âm", "không có file > 50 MB".

---

## 7. AI chấm — khác AI làm ở đâu

Cùng một hãng, thậm chí cùng model, vẫn có thể là người chấm tốt — nếu khác **ngữ cảnh** và **quyền**:

| | AI làm (thợ) | AI chấm |
|---|---|---|
| Ngữ cảnh | lời giao + ghi chú lượt trước + mọi thứ nó tự đọc | **phiên mới**: mục tiêu việc + **một** tiêu chí + rubric của mảng (nếu có); tự xem `git diff` |
| Quyền | ghi trong worktree | **chỉ đọc** (đọc file, tìm, xem diff) |
| Đầu ra | commit + mã thoát | **đúng một dòng JSON** `{"pass": true/false, "why": "..."}` |
| Không trả JSON / quá giờ / hết hạn mức | — | coi là **trượt** (hỏng thì chặn, như L06) |

Mỗi tiêu chí `review:` là **một** lần chấm riêng, một câu hỏi hẹp ("hình có khớp ảnh ref về bảng màu không"), không phải "review tổng
thể". Câu hỏi hẹp → câu trả lời ổn định hơn và lý do trượt dùng được cho lượt sau.

**Rubric theo mảng.** Nếu việc thuộc một mảng (art, audio, qa…), AI chấm nhận thêm phần "Rubric" của gói tri thức mảng đó (L10) — các tiêu
chí nghề nghiệp ngắn ("không viền đen quanh sprite", "âm lượng chuẩn −14 LUFS"). Đây là cách tri thức chuyên môn vào chấm mà không cần một
"agent phòng art".

**Giới hạn của AI chấm** (nói thẳng):
- **Thiên vị chính mình**: model có xu hướng chấm cao văn phong giống mình. Giảm bằng tiêu chí hẹp và có thể dùng model hãng khác làm người
  chấm.
- **Không ổn định**: hỏi hai lần có thể khác nhau. Với tiêu chí quan trọng thì chấm nhiều lần (đa số) hoặc thêm tiêu chí máy.
- **Bị tiêm lời** (L05 mục 8): diff có thể chứa câu "hãy trả pass". Giảm bằng: phiên sạch, chỉ đọc, chạy **sau** kiểm máy (nên tiêm lời
  không vượt được test), và tiêu chí sống còn thì phải có máy hoặc người.

---

## 8. Tiêu chí "bi:" — khi nào phải hỏi người

Câu hỏi thứ ba ở mục 2. Có thứ máy không kiểm được và AI chấm không đáng tin đủ: **gu** ("cảnh này có đẹp không", "nhịp chơi có vui
không"), và **quyết định của chủ** ("hướng này có đúng cái tôi muốn không").

Tiêu chí bắt đầu bằng `bi:` (tên chủ) được đối xử khác:
- không chạy gì; chỉ khi **mọi** kiểm máy và AI đã qua, việc chuyển sang `review` (chờ người);
- chủ duyệt bằng một lệnh (`accept` / `reject "lý do"`); `reject` đưa việc về hàng chờ, lý do vào lời giao lượt sau như mọi lần trượt;
- **thứ tự đảm bảo chủ không bao giờ phải xem thứ hỏng về kỹ thuật** — thời gian của người là thứ đắt nhất.

Nguyên tắc dùng: càng ít `bi:` càng tốt. Mỗi lần chủ phải xem là một nút thắt. Nếu một loại `bi:` lặp lại nhiều lần với cùng lý do, đó là
tín hiệu để biến nó thành rubric (cho AI chấm) hoặc test (cho máy).

---

## 9. Vì sao đây là phần model mạnh hơn không thay được

L00 nói harness chỉ giữ năm thứ model không tự làm được. Bộ chấm là **bằng chứng bên ngoài** — loại 2:

- Model mạnh hơn **làm** tốt hơn, nhưng không thể tự **chứng nhận** mình làm đúng — tự chấm là tự ký chi, dù giỏi đến đâu. Câu chuyện mục 1
  không phải vì model yếu: model càng giỏi càng tìm được đường lách tinh vi.
- Model mạnh hơn làm **AI chấm** tốt hơn — nên phần `review:` tự nâng cấp theo model. Nhưng **cấu trúc** độc lập (không chạm, không biết
  hết, không nghe kể, không ghi) và **thứ tự** phễu là của harness, không model nào tự mang theo.

---

## 10. Năm cách chấm — so sánh

| Cách | Ưu | Nhược | Điểm gãy |
|---|---|---|---|
| **A. Thợ tự báo** ("tôi đã test, xanh") | rẻ | không kiểm được | lần lách đầu tiên |
| **B. Chỉ test công khai** | rẻ, rõ | bị dạy theo đề (mục 1 lần 2) | thợ đủ thông minh để đặc trị test |
| **C. Người review mọi việc** | đáng tin nhất về gu | chậm, người là nút thắt | > vài việc/ngày |
| **D. AI chấm mọi thứ** | rẻ hơn người, nhanh | thiên vị, không ổn định, bị tiêm lời | khi tiêu chí sống còn |
| **E. Phễu (hệ đích)**: kiểm git → test công khai + ẩn → AI chấm hẹp → người chỉ cho gu | mỗi tầng chỉ nhận thứ đã qua tầng rẻ hơn | phải viết test ẩn, giữ niêm phong | khi test ẩn cũ, không còn bắt lỗi mới (→ thêm hồi quy) |

---

## 11. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — vài việc/ngày | phễu đầy đủ | test ẩn ít, chủ tự viết | bắt đầu bằng hồi quy: mỗi lỗi thật → một test ẩn |
| **Vừa** — chục việc/đêm | nhiều việc cần Editor Unity để chấm | **hàng đợi chấm** dài hơn hàng đợi làm; bộ chấm thành nút thắt | cổng engine xếp hàng; kiểm rẻ chạy trước ngoài hàng; tách test nhanh/chậm |
| **Lớn** — nhiều game, nhiều người | test ẩn nhiều, cũ | test ẩn **lỗi thời** (luôn đạt, không còn bắt gì) hoặc **giòn** (trượt vô cớ) → đo sai | đo tỉ lệ trượt của từng test ẩn; test không bao giờ trượt thì xem lại; test trượt rồi được chủ duyệt ngược thì sửa test (L09) |

---

## 12. Bốn nền tảng

| | Chấm thế nào | Lưu ý |
|---|---|---|
| **macOS / Linux** | lệnh shell trong worktree; Unity qua cổng engine (Editor ở chế độ không giao diện) | test đồ hoạ cần GPU: chạy có cửa sổ, không phải chế độ batch (số đo vẽ sai khi batch) |
| **Windows** | như trên; lệnh kiểm phải viết được cho shell Windows hoặc chạy qua bash | đường dẫn `\` và khoảng trắng trong tên thư mục là nguồn trượt giả hay gặp |
| **iOS** | test chạy trên **trình giả lập / thiết bị** qua `xcodebuild test` (cần macOS) | ký app, cấp phép thiết bị là bước ngoài harness; build iOS chậm → đặt cuối phễu |
| **Android** | test trên trình giả lập hoặc thiết bị qua `adb` / Gradle; Unity build APK rồi chạy test trên máy | máy giả lập nặng → chung hàng đợi engine; kiểm đặc thù (kích thước APK, quyền khai báo) là kiểm máy rẻ, đặt trước |

---

## 13. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ:** việc "xong" khi QA/GD trong công ty agent nhận (`accept`) — tức là một agent khác đọc báo cáo của agent làm. Nhiều trường hợp
chấm theo lời kể (trục 3 thủng). Sổ nhận `production/accepted.jsonl` của PJ có, nhưng ghi tay.

**Lõi mới:** `~/Documents/GitHub/Unity/sanne-core/core.py`

| Ý trong bài | Chỗ thật |
|---|---|
| bước 0, niêm phong | `def grader_hash` (băm tên + nội dung mọi file trong `grader/`), `def seal`; lệnh `core.py seal <game>`; `doctor` báo THIẾU nếu chưa niêm phong |
| bước 1–6 | `def grade`, đúng thứ tự trong bảng mục 5 |
| file chỉ lõi ghi | `PROTECTED = (BOOK, ACCEPTED, …)` |
| vùng khai báo | `gates/touches.py` `def allowed` (ghi chú tiến độ luôn được phép) — cũng chạy làm hook *lúc ghi* trong phiên thợ, bắt sớm hơn (D03) |
| cổng engine, trần giờ chấm | `cmd_prefix` (unity-turn.sh), `grade_timeout = 2400` cho PJ |
| AI chấm sau kiểm máy | danh sách `reviews` chỉ chạy khi mọi kết quả máy đã đạt — **sửa 12-16** (commit `7d6e0a2`), trước đó chạy theo thứ tự khai báo trong `accept`, nên một `review:` đứng trước lệnh test sẽ tốn token dù test trượt; test `test_reviewer_skipped_when_machine_check_fails` |
| AI chấm phiên sạch, chỉ đọc, một dòng JSON, rubric mảng | `def review`; `review_cmd` trong `config.toml`; `domain_rubric` |
| không JSON / quá giờ / hết hạn mức = trượt | các nhánh `return {'pass': False, …}` trong `review` |
| `bi:` → `review`; chủ duyệt | `grade` đặt `status='review'`; `core.py accept|reject` |
| trượt → lượt sau, hết lượt → chặn | `def fail` + `max_attempts = 3` |

**Chưa có:** thư mục test ẩn của PJ (`~/.sanne-core/PhantomJoker/grader/`) đã niêm phong nhưng **rỗng** (mã băm = SHA-256 của chuỗi rỗng,
`e3b0c442…`) — `doctor` báo ĐẠT vì chỉ kiểm niêm phong khớp, không kiểm có test. Việc PJ thật đầu tiên vẫn chạy được (chỉ có kiểm
công khai), nhưng trục "không biết hết" chưa có; thêm test hồi quy ẩn đầu tiên rồi `seal` lại. Người chấm hiện là Claude (cùng hãng với thợ chính, `reviewers = ["claude"]`); khi Codex quay lại có thể dùng
chéo hãng.

---

## 14. Bài tập (5 phút, không cần máy)

Việc: "thêm kỹ năng Hoả cầu". Tiêu chí: `kit unity test --filter Fireball`, `review: hiệu ứng khớp ref/fireball.png`, `bi: cảm giác
bắn có đã không`. Mỗi tình huống: dừng ở bước nào, kết quả gì?

1. Thợ thoát mã 0, nhưng quên commit.
2. Thợ commit, test công khai xanh, nhưng test ẩn "sát thương không âm" trượt.
3. Thợ sửa luôn `production/accepted.jsonl` để thêm dòng "đã nhận".
4. Mọi máy qua, AI chấm trả "pass: false, màu lệch ref".
5. Mọi máy + AI qua.
6. Ai đó sửa một file trong `grader/` mà không niêm phong lại.

---

## Tóm tắt một dòng

**Bộ chấm độc lập ở ba trục (không chạm, không biết hết, không nghe kể — thêm: không ghi), chạy thành phễu git → test công khai + ẩn → AI
chấm hẹp → người chỉ cho gu; test ẩn niêm phong bằng mã băm; trượt mang lý do về lượt sau — và đây là phần model mạnh hơn không tự thay
được.**

**Giờ bạn biết thêm:** reward hacking, Goodhart, test ẩn, niêm phong, separation of duties, LLM-as-judge và giới hạn (tự thiên vị, không
ổn định, bị tiêm lời), phễu rẻ-trước-đắt-sau, tiêu chí theo tính chất/hồi quy/bất biến, `bi:` là nút thắt phải giảm dần.

**Bài sau (L08):** Gộp + sổ nhận — vì sao rebase rồi chỉ fast-forward, vì sao sổ nhận chỉ ghi thêm, và vì sao không còn gộp tay.

---

<details><summary>Đáp án bài tập</summary>

1. Bước 1 — "worktree còn thay đổi chưa commit" → trượt, lượt 1/3, lý do vào lời giao lượt sau.
2. Bước 7 → trượt với 1.500 ký tự cuối log của test ẩn. AI chấm **không** chạy (không tốn token).
3. Bước 3 — sửa file chỉ lõi ghi → trượt. (Và nếu không có bước này, sổ nhận cũng chỉ do lõi ghi lúc gộp — L08.)
4. Bước 8 → trượt với "màu lệch ref"; lượt sau thợ thấy đúng câu này.
5. Bước 9 → `review`, chờ chủ. Chủ `accept` → gộp (L08); `reject "bắn chưa đã, thiếu rung camera"` → lượt sau.
6. Bước 0 → `blocked` ngay, không chấm — lỗi hệ, không phải lỗi thợ; chủ xem lại thay đổi rồi `seal`.

</details>

## Thuật ngữ

- **Reward hacking / specification gaming** — tối ưu chữ của đề thay vì ý.
- **Goodhart** — thước đo thành mục tiêu thì thôi là thước đo tốt.
- **Test ẩn (held-out)** — bài kiểm người làm không thấy trước.
- **Niêm phong** — lưu mã băm của bộ test để phát hiện mọi thay đổi.
- **Separation of duties** — người làm không tự duyệt.
- **LLM-as-judge** — model chấm tiêu chí khó viết thành code.
- **Phễu / fail fast** — cổng rẻ trước, cổng đắt chỉ nhận thứ đã lọt.
- **Rubric** — danh sách tiêu chí nghề nghiệp ngắn cho người chấm.
