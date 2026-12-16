# Bài L02 — Controller không dùng AI: vòng reconcile, cùng đầu vào cùng quyết định, chống chạy trùng

> **Bạn đã biết** (L00, L01): tầng 3 có một **controller** giao việc; sổ việc có bảy trạng thái cố định và mỗi ô có đúng một người ghi;
> nhật ký chỉ-thêm ghi mọi sự kiện; khoá file chống hai bên cùng đọc-sửa-ghi.
> **Bài này mổ controller:** nó thức dậy làm gì, theo thứ tự nào, vì sao không dùng AI, vì sao "so muốn với có rồi bù" bền hơn "nhận sự
> kiện rồi phản ứng", chống giao trùng thế nào, và vì sao nó *không* cố đoán "AI đang kẹt".
> Đọc khoảng 20 phút.

---

## 1. Câu chuyện

Một nhóm cho một **AI quản lý** chạy qua đêm: nó đọc danh sách việc, giao cho các AI thợ, nhận báo cáo, giao việc kế.

**1 giờ sáng** máy Mac tự cập nhật hệ điều hành và khởi động lại. AI quản lý chết giữa câu. Kế hoạch "việc A đang chạy ở thợ 1, việc B
chờ A xong" nằm **trong đầu nó** — tức là trong ngữ cảnh của phiên vừa chết.

**1 giờ 10** một script tự mở lại AI quản lý. Phiên mới không nhớ gì, đọc danh sách việc, thấy A chưa xong → giao A lần nữa. Thợ 1 cũ
(vẫn sống sót vì chạy ở tiến trình riêng) và thợ mới **cùng sửa** một thư mục. Việc B bị quên vì phiên mới đọc tài liệu theo thứ tự khác
và cho rằng B "chưa cần làm ngay".

Sáng ra: A hỏng vì hai thợ ghi đè nhau, B không ai làm, và khi hỏi "vì sao giao như vậy" thì **không có câu trả lời lặp lại được** — hỏi lại
AI quản lý, nó đưa ra một lý do khác.

## 2. Dừng 30 giây

- Liệt kê những thứ AI quản lý *phải nhớ* để làm đúng. Cái nào trong đó thật ra **không cần nhớ**, vì nhìn sổ và nhìn máy là biết?
- Nếu thay AI quản lý bằng một chương trình chỉ biết làm đúng một phép tính, phép tính đó là gì?
- Nghĩ một cách để biết "thợ 1 còn sống không" **mà không hỏi thợ 1**.

---

## 3. Ý chính trong một câu

> **Controller không nhớ gì giữa hai lần thức. Mỗi lần thức dậy nó nhìn "cái muốn có" (sổ) và "cái đang có" (nhật ký + tiến trình thật),
> rồi làm bước nhỏ nhất để kéo cái đang có về gần cái muốn có. Chết lúc nào cũng được: lần sau nhìn lại và làm tiếp.**

Tên chuẩn:
- **Reconcile loop** (vòng đối chiếu / vòng hoà giải): Kubernetes dùng đúng mẫu này để giữ hàng triệu máy chủ — bạn khai "muốn 3 bản",
  controller thấy đang có 2 thì tạo thêm 1, thấy 4 thì tắt bớt 1. Không ai ra lệnh "tạo thêm"; chỉ có **khai báo** và **đối chiếu**.
- **Level-triggered** (phản ứng theo *mức*) đối lập **edge-triggered** (phản ứng theo *sự kiện*). Theo sự kiện: "khi thợ báo xong thì
  chấm" — lỡ mất tín hiệu báo xong là việc kẹt mãi. Theo mức: "việc nào đang ở trạng thái thợ đã thoát thì chấm" — lỡ lần này thì lần sau
  vẫn thấy.
- **Idempotent** (làm lại không sao): chạy một lần hay mười lần liền, kết quả như nhau. Vòng reconcile phải idempotent, vì nó *sẽ* bị chạy
  lại sau mỗi lần chết.
- **Tất định** (deterministic): cùng đầu vào → cùng quyết định. Muốn biết "vì sao giao việc A" thì đọc sổ + nhật ký lúc đó, chạy lại, ra
  đúng quyết định cũ.

So với Unity, thứ Bi đã quen: hàm `Update()` không nhớ "frame trước tôi đã làm gì" mà nhìn trạng thái hiện tại (vị trí, máu, input) rồi
quyết định frame này. Một coroutine dài chạy qua nhiều frame thì *nhớ* (biến cục bộ) — và đó đúng là chỗ hay hỏng khi object bị tắt giữa
chừng. Controller là `Update()`, không phải coroutine.

---

## 4. Một lần thức dậy — từng bước, theo đúng thứ tự

Hệ đích: hệ điều hành gọi controller dậy **mỗi 5 phút**. Với mỗi dự án:

```
① xin khoá sổ (không chờ) ── có ai đang giữ? ──► bỏ lượt này, 5 phút sau thử lại
② đọc sổ, kiểm khuôn; nhớ bản sao để lát so có đổi không
③ có cờ "tạm dừng"?  ──► có: không làm gì thêm (chỉ lưu nếu có đổi)
④ THEO DÕI việc đang chạy
     • tiến trình thợ còn sống, và đúng là thợ đó?
         – còn sống, chưa quá trần giờ → để yên
         – còn sống, quá trần giờ      → giết cả nhóm tiến trình, tính một lần trượt
     • đã thoát vì HẾT HẠN MỨC tài khoản → khoá tài khoản đó 1 giờ, việc về todo, KHÔNG tính trượt
     • đã thoát bình thường → số lần thử +1, chuyển sang "đang chấm"
⑤ CHẤM việc đang chấm (L07)  → đạt / chờ chủ xem / trượt (+ lý do)
⑥ GỘP việc đã đạt (L08)      → bản chính + sổ nhận → xong
⑦ GIAO việc mới
     • việc định kỳ tới hạn → sinh một dòng mới cho lần này
     • còn chỗ trống (số việc chạy song song tối đa)?
     • việc todo, tới ngày, không đụng file trùng với việc đang chạy?
     • có tài khoản/hãng còn hạn mức?  ──► không có: dừng giao, đợi lượt sau
     • tạo bản sao riêng → dựng lời giao → khởi chạy thợ ở tiến trình riêng → đánh dấu running + ghi nhật ký
⑧ sổ có đổi? → ghi sổ (ghi tạm rồi đổi tên, L01) → nhả khoá
```

Vì sao **thứ tự** này, không phải thứ tự khác:

| Thứ tự | Lý do |
|---|---|
| ④ trước ⑦ | phải **giải phóng chỗ** (việc vừa xong, việc vừa bị giết) trước khi đếm chỗ trống để giao |
| ⑤ trước ⑦ | việc trượt quay về todo ngay trong lượt này, và lời giao lượt sau mang theo **lý do trượt mới nhất** |
| ⑥ sau ⑤ | việc vừa đạt được gộp luôn, không chờ thêm 5 phút |
| ③ trước tất cả | cờ tạm dừng là **dây dừng khẩn** (andon, D03): kéo là mọi việc đứng, kể cả chấm và gộp |
| ① không chờ | controller lượt trước chưa xong (ví dụ đang chấm test 40 phút) thì lượt này **nhường**, không xếp hàng chồng lên |

Chú ý bước ④: controller không hỏi thợ "anh xong chưa". Nó nhìn **hai bằng chứng vật lý**: tiến trình còn tồn tại không, và có file "mã
thoát" mà lệnh khởi chạy ghi ra khi thợ kết thúc không. Đây là câu trả lời cho câu hỏi thứ ba ở mục 2.

---

## 5. Năm cách điều phối — thử trên cùng câu chuyện

### Cách A — AI quản lý (câu chuyện mục 1)

- **Ưu:** linh hoạt; hiểu được việc mơ hồ, tự chia việc lớn.
- **Nhược:** kế hoạch nằm trong ngữ cảnh → chết là mất. Mỗi quyết định tốn token. Không tất định: hỏi hai lần ra hai câu. Có thể **bịa**
  trạng thái ("tôi nghĩ thợ 1 đã xong").
- **Điểm gãy:** lần khởi động lại đầu tiên.

### Cách B — Theo sự kiện (callback): thợ xong thì gọi controller

- **Ưu:** phản ứng tức thì, không chờ tới lần thức kế.
- **Nhược:** tín hiệu có thể **lạc**: thợ chết trước khi kịp báo, máy ngủ đúng lúc, controller đang khởi động lại. Lạc một tín hiệu là
  một việc kẹt mãi, vì không ai nhìn lại.
- **Điểm gãy:** việc chạy qua đêm trên một máy cá nhân (ngủ, cập nhật, mất mạng).

### Cách C — Script mệnh lệnh theo giờ: "9 giờ tối giao 5 việc, 7 giờ sáng chấm hết"

- **Ưu:** dễ viết, dễ hiểu.
- **Nhược:** không tự sửa: 9 giờ giao lỗi thì tới sáng mới biết; việc xong lúc 10 giờ phải đợi tới 7 giờ sáng mới được chấm. Chạy lại
  script hai lần thì **giao hai lần** (không idempotent).
- **Điểm gãy:** bất kỳ lần chạy lại nào.

### Cách D — Vòng reconcile tất định (hệ đích)

- **Ưu:** chết không sao, lạc tín hiệu không sao (lần sau vẫn thấy), chạy lại không sao. Không tốn token. Giải thích được mọi quyết định
  bằng sổ + nhật ký.
- **Nhược:** trễ tới một chu kỳ (5 phút) mới phản ứng. Không tự "thông minh": không chia việc, không đổi thứ tự ưu tiên theo cảm nhận.
- **Điểm gãy:** khi một lần thức dậy làm việc **quá lâu** (chấm 40 phút chạy *bên trong* lượt) → các lượt sau bị nhường liên tục; cần đưa
  việc chậm ra tiến trình riêng như cách đã làm với thợ.

### Cách E — Động cơ quy trình bền (durable workflow: Temporal, Airflow, AWS Step Functions)

Mỗi việc là một "quy trình" mà động cơ ghi lại từng bước; chết thì phát lại từ bước cuối.

- **Ưu:** mạnh, chịu lỗi tốt, có giao diện xem; hợp nhiều máy.
- **Nhược:** thêm một hệ thống lớn phải chạy và hiểu; quy trình phải viết theo luật riêng của động cơ (code phải tất định theo cách của nó).
- **Điểm gãy:** quy mô một người — chi phí học và vận hành lớn hơn bài toán.

## 6. Bảng so sánh

| | Nhớ ở đâu | Chết giữa chừng | Lạc tín hiệu | Chạy lại 2 lần | Token | Giải thích quyết định |
|---|---|---|---|---|---|---|
| A. AI quản lý | ngữ cảnh | mất kế hoạch | tuỳ AI | có thể giao trùng | cao | không lặp lại được |
| B. Theo sự kiện | hàng đợi tin | tuỳ | **kẹt mãi** | thường an toàn | 0 | được |
| C. Script theo giờ | không | làm lại từ đầu | — | **giao trùng** | 0 | được |
| **D. Reconcile** | **sổ + nhật ký** | **tiếp được** | **tự lành** | **an toàn** | **0** | **chạy lại ra y hệt** |
| E. Durable workflow | động cơ | tiếp được | tự lành | an toàn | 0 | được, có giao diện |

**Quy luật rút ra:** thứ gì nhìn sổ và nhìn máy là biết thì **đừng bắt ai nhớ**. Điều phối là phép so sánh; để AI làm phép so sánh là trả
tiền để nhận thêm rủi ro.

---

## 7. Chống chạy trùng — bốn lớp

"Hai thợ cùng làm một việc" hoặc "hai việc cùng sửa một file" là lỗi đắt nhất của điều phối. Hệ đích chặn bằng bốn lớp, mỗi lớp một
nguyên nhân:

| Nguyên nhân | Lớp chặn |
|---|---|
| hai controller cùng chạy (lượt trước chưa xong, lượt sau đã tới) | **khoá file không chờ**: lượt sau thấy khoá → nhường |
| giao một việc đang chạy | trạng thái `running` được ghi **trong cùng lượt** khởi chạy thợ; lượt sau chỉ giao việc `todo` |
| hai việc khác nhau cùng sửa một vùng file | mỗi việc khai `touches` (vùng file sẽ đụng); việc nào trùng vùng với việc đang chạy thì **chờ**, không chạy song song |
| tưởng thợ đã chết rồi giao lại, trong khi thợ vẫn sống | chỉ coi thợ đã thoát khi có **file mã thoát** hoặc tiến trình **không còn**; và tiến trình đó phải đúng là thợ (xem dưới) |

**Một cái bẫy thật, sửa ngày 12-16.** Để biết thợ còn sống, controller hỏi hệ điều hành "tiến trình số 4123 còn không". Nhưng sau khi máy
khởi động lại, **số tiến trình được dùng lại**: số 4123 lúc này có thể là một chương trình hoàn toàn khác. Controller sẽ tưởng thợ còn
chạy, đợi tới quá trần giờ, rồi **giết nhầm** chương trình kia. Cách chữa: ngoài "số còn tồn tại", kiểm thêm **dòng lệnh** của tiến trình
đó có chứa đường dẫn file log của đúng lượt này không. Đây là ví dụ của nguyên tắc ở mục 3: chỉ tin **bằng chứng vật lý đủ cụ thể**.

**Khe hở còn biết.** Giữa lúc khởi chạy thợ và lúc ghi sổ `running` có một khoảng rất ngắn. Nếu máy sập đúng khoảng đó, lần thức sau sẽ
thấy việc vẫn `todo` và giao lại, trong khi thợ cũ (nếu sống sót) vẫn chạy. Hiếm, chấp nhận ở quy mô một máy; khi lớn thì giải bằng
**ghi ý định trước** ("sắp khởi chạy việc X") rồi mới khởi chạy — đúng tinh thần WAL ở L01.

---

## 8. Vì sao controller không đoán "AI đang kẹt"

Thợ chạy 2 tiếng chưa xong. Có thể nó đang kẹt trong vòng lặp. Cũng có thể nó đang chạy bộ test 40 phút. Có ba cách xử lý:

| Cách | Làm gì | Vì sao không chọn / chọn |
|---|---|---|
| Đọc log của thợ, gọi AI đánh giá "có kẹt không" | thêm một AI giám sát | tốn token mỗi 5 phút, đoán sai thì giết việc đang đi đúng; và **chính thợ** (model mạnh) tự nhận ra mình kẹt tốt hơn một AI đứng ngoài đọc log |
| Luật cứng theo nội dung: "log lặp một dòng 10 lần → kẹt" | heuristics | mỗi luật bắt một kiểu kẹt và chặn nhầm một kiểu làm đúng; bộ luật phình (cơ chế bánh cóc, L00) |
| **Chỉ trần giờ + trần tiền** | quá trần → dừng, tính một lần trượt, lời giao lượt sau kèm lý do "quá trần" | không đoán gì; con số do chủ đặt; thợ biết trần ngay từ đầu nên tự liệu |

Hệ đích chọn dòng cuối. Đây là câu lọc của L00 áp vào: "đoán kẹt" là **phán đoán** — thứ model mỗi năm làm tốt hơn, và thợ đã có sẵn
trong đầu nó. Thứ thợ không có là **đồng hồ treo tường và ví tiền** (loại 5: tài nguyên thật). Controller chỉ giữ hai thứ đó.

Lượt bị dừng vì quá trần **được tính** là một lần thử (sửa ngày 12-16, cùng đợt với bẫy PID: trước đó lượt quá trần không tăng số lần thử,
nên một việc luôn quá giờ sẽ được giao lại mãi, không bao giờ dừng ở `blocked`).

---

## 9. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 dự án, 1 việc một lúc | vòng 5 phút | gần như không | như trên |
| **Vừa** — vài dự án, vài việc song song | một lượt đi qua mọi dự án | một dự án lỗi (sổ hỏng) làm **cả lượt** dừng; một bước chấm chậm giữ khoá lâu | mỗi dự án bọc riêng: lỗi dự án này chỉ in ra, dự án khác chạy tiếp; mỗi dự án một khoá riêng; việc chậm chạy ở tiến trình riêng |
| **Lớn** — nhiều máy | hai máy cùng giao một việc | khoá file không vượt máy | **lease**: máy nhận việc ghi "tôi giữ việc X tới 10:05", gia hạn mỗi lượt; hết hạn không gia hạn → máy khác nhận. Hoặc dùng động cơ quy trình bền (cách E) |

Cái vỡ khi lớn, một lần nữa, **không phải tốc độ** (so sánh vài trăm dòng JSON mất mili-giây) mà là **tính đúng khi có nhiều bên**. Và một
nguyên tắc giữ ở mọi quy mô: số dòng code controller phải **nhỏ đủ để đọc hết** — vì nó là đường ghi duy nhất, lỗi ở đây là lỗi ở mọi việc.

---

## 10. Bốn nền tảng — ai gọi controller dậy

| | Cơ chế | Ghi chú |
|---|---|---|
| **macOS** | `launchd` + file plist, khoá `StartInterval` (giây) | máy ngủ thì lượt bị lỡ, **thức dậy chạy bù một lần** (không chạy bù 12 lần) — đúng ý reconcile; thư mục `~/Documents` bị TCC chặn với job nền nếu chưa cấp quyền |
| **Linux** | `systemd` timer (`OnUnitActiveSec=5min`, `Persistent=true` để chạy bù) hoặc `cron` | cron không chạy bù lượt lỡ |
| **Windows** | Task Scheduler: lặp mỗi 5 phút, "Run task as soon as possible after a scheduled start is missed" | chạy dưới tài khoản người dùng; tiến trình con cần tách khỏi phiên để không chết theo |
| **iOS** | `BGTaskScheduler` — hệ điều hành **tự quyết** khi nào chạy, không bảo đảm 5 phút | không làm controller được; chỉ hợp để nhận thông báo và duyệt |
| **Android** | `WorkManager` — chu kỳ tối thiểu **15 phút**, bị dồn khi máy tiết kiệm pin | như iOS |

Điểm chung đáng chú ý: cả launchd, systemd lẫn WorkManager đều chạy theo đúng tinh thần **level-triggered**: lỡ thì chạy bù một lần,
không chạy bù từng lần đã lỡ. Một controller idempotent không quan tâm mình bị lỡ bao nhiêu lượt.

---

## 11. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ là trộn A + B + C.** Năm bộ phận cùng điều phối: phiên Claude "Trụ sở" (AI quản lý, cách A), `kit company send` + `route`
(phiếu theo sự kiện, cách B), dispatch tick, conductor đêm theo hàng đợi (cách C), broker. Mỗi bộ phận một luật riêng; controller cũ còn
**chọn núm thay model** (effort, model nào, số lần thử theo bậc độ khó) — bản đánh giá `company/research/l10/12-danh-gia-lai.md` chấm đây
là "nạng rõ nhất". Hệ quả đã đo: 138 lần kẹt/trả lại tuần W48.

**Lõi mới là cách D.** `~/Documents/GitHub/Unity/sanne-core/core.py`:

| Ý trong bài | Chỗ trong code |
|---|---|
| hệ điều hành gọi dậy mỗi 5 phút | `~/Library/LaunchAgents/sanne.core.plist`: `StartInterval 300`, chạy `core.py tick` |
| mỗi dự án bọc riêng, lỗi một dự án không chặn dự án khác | `def tick`: `try … except` quanh từng `tick_game` |
| ① khoá không chờ, ③ cờ tạm dừng, thứ tự ④→⑤→⑥→⑦, ⑧ chỉ ghi khi đổi | `def tick_game` (đọc từ trên xuống đúng thứ tự mục 4); cờ là file `~/.sanne-core/pause` |
| ④ theo dõi: trần giờ, hạn mức, mã thoát | `def watch` (trần = `caps.hours` trong `config.toml`) |
| bằng chứng "đúng là thợ đó" | `def is_ours` (thêm 12-16, commit `a374e0e`) |
| quá trần tính một lần thử | `def watch`, dòng `f['attempts'] += 1` trước `fail` (commit `1566ec2`) |
| ⑦ giao: chỗ trống, trùng vùng file, chọn hãng | `def dispatch` (`parallel`, `overlaps`, `pick_agent`) |
| việc định kỳ | `def cadence` + `def occurrences` |
| khởi chạy thợ ở tiến trình riêng, ghi mã thoát ra file | `def dispatch`: `sh -c '… > log 2>&1; echo $? > exit'`, `start_new_session=True` |
| test | `tests/test_core.py`: `test_overlapping_touches_not_parallel`, `test_timeout_kills`, `test_reused_pid_not_treated_as_worker`, `test_pause_file_stops_everything` |

Tự kiểm chứng tính tất định: chép một sổ + nhật ký sang thư mục tạm, chạy `core.py tick` hai lần với cấu hình trỏ vào đó (thợ giả trong
test làm đúng việc này) — lần hai không giao thêm gì.

---

## 12. Bài tập (5 phút, không cần máy)

Mỗi đề xuất dưới đây: giữ hay bỏ? Nếu giữ, nó thuộc bước nào trong mục 4? Đáp án ở cuối.

1. Thêm một AI đọc log thợ mỗi 15 phút, nếu thấy "lạc hướng" thì gửi lời nhắc vào phiên thợ.
2. Khi thợ thoát, thợ tự gọi `core.py grade` để được chấm ngay, khỏi chờ 5 phút.
3. Mỗi lần thức dậy, controller ghi một dòng "tôi đã thức" vào nhật ký.
4. Một việc bị `blocked`; controller tự hạ tiêu chí đạt xuống cho dễ qua rồi giao lại.
5. Controller đọc phần trăm hạn mức còn lại của tài khoản và đưa con số đó vào lời giao.
6. Khi máy đang chạy pin dưới 20%, controller không giao việc mới.

---

## Tóm tắt một dòng

**Controller là `Update()`, không phải coroutine: mỗi 5 phút nhìn sổ và nhìn máy, làm bước nhỏ nhất kéo thực tế về phía sổ, không nhớ gì,
không dùng AI, không đoán kẹt — chỉ giữ đồng hồ và ví tiền.**

**Giờ bạn biết thêm:** reconcile loop, level- vs edge-triggered, idempotent, tất định, bằng chứng vật lý (tiến trình + file mã thoát),
PID bị dùng lại, ghi ý định trước khi làm, trần giờ thay cho đoán kẹt, lease, durable workflow.

**Bài sau (L03):** Tài nguyên — hạn mức từng tài khoản, chuỗi hãng dự phòng, trần giờ và tiền mỗi lượt, vì sao hết hạn mức không tính là
trượt, và vì sao harness *không* chọn model mạnh/yếu theo độ khó của việc.

---

<details><summary>Đáp án bài tập</summary>

1. **Bỏ.** Đoán lạc hướng là phán đoán; thợ tự làm tốt hơn; tốn token mỗi 15 phút. Giữ trần giờ/tiền là đủ.
2. **Bỏ** (dạng này). Đó là cách B: thợ chết trước khi gọi là việc kẹt; và thợ chạm được vào bộ chấm là phá ranh giới. Nếu muốn nhanh hơn
   thì rút chu kỳ, hoặc cho lệnh khởi chạy "chạm" một file đánh thức controller — controller vẫn tự nhìn và tự quyết.
3. **Giữ được**, rẻ, giúp phát hiện "controller ngừng chạy" (không có dòng nào trong 30 phút = báo động). Thuộc ngoài vòng, như nhịp tim.
4. **Bỏ, sai ranh giới.** Tiêu chí là ô của người chủ (L01). Controller chỉ đổi trạng thái.
5. **Giữ.** Đúng loại 5: thứ model không tự biết; đưa số cho model tự liệu (bước ⑦, phần dựng lời giao).
6. **Giữ được** nếu là máy xách tay chạy việc qua đêm — tài nguyên thật (loại 5), quyết định bằng một con số, không phán đoán. Thuộc ⑦.

</details>

## Thuật ngữ

- **Controller** — chương trình không AI, đường ghi trạng thái duy nhất, giao/dừng/chấm/gộp việc.
- **Reconcile loop** — vòng so "muốn có" với "đang có" rồi bù.
- **Level-triggered / edge-triggered** — phản ứng theo trạng thái hiện tại / theo tín hiệu thay đổi.
- **Idempotent** — làm lại nhiều lần cũng như một lần.
- **Tất định** — cùng đầu vào, cùng quyết định.
- **Nhóm tiến trình (process group)** — tiến trình cha và các con của nó; giết cả nhóm để không sót con.
- **PID reuse** — số tiến trình được hệ điều hành cấp lại cho chương trình khác.
- **Durable workflow** — động cơ ghi lại từng bước của quy trình, chết thì phát lại.
- **Andon / cờ tạm dừng** — một công tắc dừng mọi thứ ngay tại chỗ.
