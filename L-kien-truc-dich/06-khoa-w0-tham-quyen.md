# Bài L06 — Khoá W0: quyền, hộp cát, hook hỏng-thì-chặn, cờ dừng, cổng tiền 72 giờ

> **Bạn đã biết** (D03, L00, L04): luật nên đặt ở điểm sớm nhất có thể kiểm; luật **tĩnh** → quyền/hộp cát, luật **theo hành động** → cổng
> lúc hành động; loại 1 của harness là **thẩm quyền** (tiền, xoá, đẩy code) vì không ai tự cấp quyền cho mình; thợ chạy trong **hồ sơ thợ**
> riêng có khoá, ngoài tầm ghi của thợ.
> **Bài này mổ cái khoá:** nó gồm những lớp nào, mỗi lớp chặn gì, vì sao "hỏng thì chặn", vì sao tiền bị gác 72 giờ chứ không hỏi ngay, vì
> sao khoá phải ngắn đủ để người chủ đọc hết, và nó *không* bảo vệ được gì.
> Đọc khoảng 20 phút.

---

## 1. Câu chuyện

Một nhóm có luật an toàn viết trong một file cấu hình **trong kho code**: "lệnh tạo máy chủ thuê phải hỏi chủ". Một hook đọc file đó trước
mỗi lệnh.

Đêm thứ Bảy, trợ lý AI đang sửa lỗi build thì gặp một thông báo: hook chạy quá 5 giây (máy đang bận). Chương trình AI có quy tắc mặc định:
**hook lỗi thì bỏ qua và chạy tiếp** (*fail-open*). Đúng lúc đó, AI quyết định "build trên máy chủ mạnh cho nhanh" và gõ lệnh thuê một máy
GPU. Lệnh chạy. Không ai hỏi. Máy chạy suốt Chủ nhật.

Thứ Hai, nhóm xem lại thì thấy chuyện thứ hai: tuần trước, một trợ lý khác "dọn cấu hình cho gọn" đã **sửa chính file luật đó**, xoá dòng
về máy chủ thuê vì "không thấy ai dùng". Không ai để ý — đó là một commit bình thường trong hàng trăm commit.

Hai lỗ, một gốc: **cái khoá nằm trong tay người bị khoá, và khi khoá hỏng thì cửa mở.**

## 2. Dừng 30 giây

- Liệt kê ba thứ một khoá an toàn cho AI *phải* có để không lặp lại câu chuyện trên.
- Một hành động tốn tiền bị chặn lúc 3 giờ sáng, khi chủ đang ngủ. Có những cách xử lý nào? Cách nào làm hỏng ít việc nhất?
- Vì sao một bộ luật an toàn **dài** lại *kém* an toàn hơn một bộ **ngắn**?

---

## 3. Ý chính trong một câu

> **Khoá an toàn phải nằm ngoài tầm ghi của thứ nó khoá, hỏng thì chặn chứ không cho qua, dùng cơ chế của hệ điều hành và của hãng thay vì
> tự viết, và ngắn đủ để một người đọc hết.**

Tên chuẩn:
- **Fail-closed / fail-safe** (hỏng thì đóng): cầu dao điện nhảy thì mất điện, không phải dòng điện chạy tự do. Đối lập **fail-open**.
- **Trusted Computing Base — TCB** (phần phải tin): tập code mà nếu nó sai thì cả hệ không an toàn. Nguyên tắc: **TCB càng nhỏ càng tốt**,
  vì chỉ cái gì đọc hết và kiểm hết mới tin được.
- **Defense in depth** (phòng thủ nhiều lớp): không lớp nào hoàn hảo, nên xếp nhiều lớp độc lập; một lớp thủng thì lớp khác đỡ.
- **Kill switch** (công tắc dừng khẩn): một thao tác duy nhất dừng mọi thứ.
- **Two-person rule / cooling-off period** (hai người / thời gian chờ): hành động không đảo ngược được thì phải có người thứ hai, hoặc có
  khoảng chờ trước khi thành thật.

---

## 4. Bốn lớp của khoá — mỗi lớp chặn gì

Theo thứ tự từ ngoài vào, lớp ngoài **không cần** lớp trong hiểu gì:

| Lớp | Cơ chế | Chặn | Kiểu luật (D03) | Hỏng thì |
|---|---|---|---|---|
| **1. Hộp cát hệ điều hành** | thợ chỉ ghi được trong thư mục làm việc; **mạng tắt** | xoá/sửa file ngoài dự án; đẩy code, tải mã lạ, gọi API trả tiền qua mạng | tĩnh | chương trình AI **từ chối chạy** (cờ "không có hộp cát thì không chạy") |
| **2. Luật quyền của hãng** (deny / ask) | danh sách cấm/hỏi trong cấu hình của Claude Code, Codex | đọc/sửa khoá SSH, Keychain, thư mục khoá, cấu hình của chính chương trình AI; lệnh kho mật khẩu hệ thống | tĩnh + theo hành động | cấu hình không đọc được → không chạy |
| **3. Hook theo hành động** | trước mỗi lệnh shell, một đoạn mã phân loại lệnh: có phải **tiêu tiền** không | lệnh tiêu tiền (thuê máy, mua, gọi dịch vụ trả phí) → gác lại | theo hành động | **chặn** (fail-closed: hook lỗi, quá giờ, bị đổi tên, thiếu file → coi như "không") |
| **4. Cờ dừng khẩn** | một file `stop`: có file → mọi lệnh của mọi thợ bị chặn | tất cả | — | — |

Và hai thứ không phải "chặn" mà là **đường lùi** (L04): ảnh chụp mỗi giờ giữ 7 ngày, và công cụ xoá nhánh từ xa luôn đóng gói sao lưu trước.

Câu hỏi đầu ở mục 2, đáp án gọn: **(1) khoá ngoài tầm ghi của AI, (2) hỏng thì chặn, (3) ngắn đủ để đọc hết.** Bốn lớp trên là cách làm cụ
thể cho ba thứ đó.

---

## 5. Ngoài tầm ghi — khoá đặt ở đâu

Câu chuyện mục 1 có lỗ thứ hai: AI sửa được file luật vì file nằm trong kho code nó làm việc. Ba chỗ có thể đặt luật:

| Chỗ | AI sửa được? | Ghi chú |
|---|---|---|
| trong kho code dự án | **có** — đây là chỗ nó làm việc | chỉ hợp cho luật *gợi ý*, không cho luật *an toàn* |
| trong thư mục cấu hình người dùng (cấp người dùng, không cấp dự án) | không, nếu chính luật cấm đọc/sửa thư mục đó và hộp cát cấm ghi | hệ đích đặt khoá ở đây |
| cấu hình do quản trị cài cho cả máy (managed settings) | không, kể cả người dùng thường | mạnh nhất; dùng khi có nhiều người |

Thêm hai chi tiết:
- **Luật cấp người dùng thắng luật cấp dự án** ở chiều cấm: nếu người dùng cấm, dự án không mở lại được. Nên một kho code lạ có file cấu
  hình "cho phép tất cả" cũng không gỡ được khoá.
- **Khoá chỉ cài vào hồ sơ mới tinh.** Cài đè lên một hồ sơ đã có cấu hình thì không biết cấu hình cũ có lỗ gì. Công cụ cài từ chối nếu
  thấy hồ sơ đã có gì.

---

## 6. Hỏng thì chặn — và cái giá của nó

Mặc định của nhiều chương trình là **hook lỗi thì bỏ qua**: hợp lý cho hook *tiện ích* (định dạng code, ghi log), vì hook tiện ích hỏng
không nên làm gián đoạn công việc. Nhưng với hook *an toàn*, bỏ qua nghĩa là **đúng lúc máy bận nhất (dễ lỗi nhất) thì cửa mở**.

Hệ đích đặt hook an toàn chế độ **hỏng thì chặn**, và kiểm từng cách hỏng:

| Cách hỏng | Kết quả |
|---|---|
| hook chạy quá thời gian | chặn |
| hook văng lỗi | chặn (lệnh hook kết thúc bằng `|| exit 2`: mọi lỗi thành mã "chặn") |
| file hook bị xoá / đổi tên | chặn |
| hộp cát không bật được trên máy này | chương trình AI không chạy |

**Cái giá:** đôi khi việc hợp lệ bị chặn vì hook hỏng (*false positive*, D03). Với khoá an toàn, đây là cái giá đúng: chặn nhầm thì mất vài
phút; cho qua nhầm thì mất tiền thật hoặc dữ liệu thật. Đổi lại, phải **giữ hook nhỏ và nhanh** để ít hỏng — một lý do nữa cho mục 8.

**Lối thoát có kiểm soát — cờ cứu hộ.** Khi chủ cần làm gấp một việc mà khoá chặn nhầm, chủ tạo một **cờ cứu hộ** có hạn 1 giờ: trong 1
giờ, cổng tiền không chặn. Sau 1 giờ tự hết hiệu lực — không có chuyện "quên tắt". Chỉ chủ tạo được (thư mục khoá ngoài tầm ghi của thợ).

---

## 7. Tiền: vì sao gác 72 giờ, không hỏi ngay

Câu hỏi thứ hai ở mục 2. Bốn cách xử lý một lệnh tiêu tiền lúc 3 giờ sáng:

| Cách | Hệ quả |
|---|---|
| **Hỏi ngay, chờ trả lời** | thợ đứng chờ tới sáng, giữ chỗ chạy, tốn trần giờ; với lượt không tương tác thì không có ai để hỏi |
| **Cấm hẳn** | an toàn, nhưng việc cần tiền thật (thuê GPU render) không bao giờ làm được |
| **Cho qua, báo sau** | đúng câu chuyện mục 1 |
| **Gác lại, thợ làm tiếp việc khác** (hệ đích) | lệnh bị từ chối kèm lý do "gác bước này, tiếp tục việc khác"; một **phiếu chờ** được ghi (lệnh gì, ở đâu, ước tính bao nhiêu, vì sao); chủ xem khi thức dậy |

Cách thứ tư là **thời gian chờ** (*cooling-off*): hành động tốn tiền không bao giờ xảy ra ngay trong lượt tự động; nó thành một câu hỏi có
hạn. Phiếu chờ **hết hạn sau 72 giờ**: quá hạn mà chủ chưa xem thì bước đó bị **bỏ** (không tự chạy). 72 giờ đủ phủ một cuối tuần; bỏ thay vì
tự chạy vì "im lặng" không bao giờ được hiểu là "đồng ý".

Khi chủ đang ngồi làm việc trực tiếp (phiên tương tác), lệnh tiền chuyển thành **hỏi ngay** — vì có người để hỏi.

Vì sao **chỉ tiền** có cổng hành động riêng, còn xoá dữ liệu thì không: xoá **trong** thư mục làm việc là bình thường (bán kính chỉ là
worktree, vứt được — L04); xoá **ngoài** thì hộp cát chặn; xoá trên **kho từ xa** thì mạng tắt + kho bật cấm xoá nhánh. Tiền thì khác: một
lệnh qua được mạng (khi có) là tiền đi, không đảo ngược được, và hộp cát không phân biệt "gọi API miễn phí" với "gọi API trả phí".

---

## 8. Ngắn đủ để đọc hết — vì sao giới hạn 150 dòng

Câu hỏi thứ ba ở mục 2. Một bộ luật an toàn 3.000 dòng có ba vấn đề:

1. **Không ai đọc hết** → không ai biết nó *thật sự* chặn gì. Lỗ nằm ở chỗ không ai đọc.
2. **Nhiều code = nhiều cách hỏng** → với chế độ hỏng-thì-chặn, nhiều cách hỏng = nhiều lần chặn nhầm → người ta bắt đầu tắt khoá "cho
   tiện".
3. **Luật mâu thuẫn**: luật 47 cho, luật 212 cấm, thứ tự quyết định kết quả.

Nên phần **logic khoá** của hệ đích đặt trần: **≤ 150 dòng**, đủ để chủ đọc hết trong một buổi. Phần nặng (hộp cát, kiểm quyền) dùng của
hệ điều hành và của hãng — những thứ có đội bảo mật riêng lo, và nằm ngoài TCB *tự viết*.

Một sự thật cần nói thẳng: bộ **phân loại lệnh** ("lệnh này có tiêu tiền không") hiện **mượn lại từ hệ cũ** và dài hơn nhiều (khoảng
1.200 dòng gồm cả phần nhận dạng kho code). Nó nằm trong TCB. Đây là món nợ đã biết: phân loại đúng lệnh shell là bài toán khó (lệnh lồng
lệnh, biến môi trường, đường dẫn tương đối), và viết lại ngắn mà vẫn đúng cần thời gian. Hướng trả nợ: thu hẹp phân loại về những gì thật
sự **chỉ có thể qua shell** — vì khi mạng tắt, phần lớn đường tiêu tiền đã bị hộp cát chặn rồi.

---

## 9. Khoá *không* bảo vệ được gì

Nói rõ để không tin nhầm:

| Không bảo vệ | Vì sao | Thứ khác lo |
|---|---|---|
| **chất lượng** việc (code sai, hình xấu) | khoá chỉ xét *hành động*, không xét *kết quả* | bộ chấm (L07) |
| **hồ sơ của chủ** | khoá chỉ cài vào hồ sơ thợ; bật hộp cát tắt mạng cho chủ sẽ chặn chính việc của chủ | chủ tự chịu trách nhiệm phiên của mình; ảnh chụp mỗi giờ vẫn chạy |
| thợ phá **trong** worktree của nó | đó là chỗ nó được phép ghi | bán kính nhỏ + vứt được (L04) |
| lệnh tiền **lách bộ phân loại** (lệnh lạ chưa có mẫu) | phân loại theo mẫu không bao giờ đủ | hộp cát tắt mạng là lớp đỡ; mạng tắt thì gọi API trả phí cũng không qua |
| chương trình AI của hãng **có lỗi** làm thủng hộp cát | khoá dựa vào hộp cát của hãng | ghim phiên bản (L05), ảnh chụp, và theo dõi tin bảo mật của hãng |

---

## 10. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 người, 1 máy | khoá trong hồ sơ thợ | gần như không | như trên |
| **Vừa** — chạy qua đêm, nhiều thợ | nhiều phiếu chờ tiền | phiếu chờ chồng chất, chủ không xem → việc kẹt chờ tiền | phiếu chờ có hạn 72 giờ + bản tóm tắt sáng (số phiếu, tổng ước tính) |
| **Lớn** — nhiều người, nhiều máy | mỗi máy cài khoá riêng | **lệch cấu hình**: máy này khoá bản cũ, máy kia bản mới; một người cài tay khác đi | khoá cài bằng **cấu hình quản trị** (managed settings) phát cho cả nhóm; mỗi người duyệt có hạn mức riêng; nhật ký kiểm toán gom về một chỗ; hai người duyệt cho khoản lớn |

Ở quy mô lớn, câu hỏi chuyển từ "khoá có chặn không" sang **"ai được duyệt bao nhiêu, và ai kiểm người duyệt"** — tức là quản trị (governance),
không còn là kỹ thuật.

---

## 11. Bốn nền tảng — mỗi hệ điều hành có đủ bốn lớp

| | Hộp cát | Luật quyền | Cổng lúc hành động | Dừng khẩn / cứu hộ |
|---|---|---|---|---|
| **macOS** | Seatbelt (dùng bởi Claude Code, Codex) | TCC; cấu hình quản trị qua MDM | hộp thoại TCC khi app đọc thư mục riêng tư | `launchctl bootout`; chế độ an toàn |
| **Linux** | bubblewrap, Landlock, seccomp | quyền file, SELinux/AppArmor | polkit (hỏi quyền khi cần) | `systemctl stop`, `kill` cả cgroup |
| **Windows** | AppContainer, Windows Sandbox | ACL, Group Policy | **UAC**: hỏi khi chương trình xin quyền quản trị | Task Manager / dừng Job Object |
| **iOS** | sandbox bắt buộc | entitlements khai lúc ký | hộp thoại quyền lúc dùng; **mua trong app luôn cần Face ID/Touch ID** | — |
| **Android** | sandbox theo UID | quyền khai trong manifest | quyền runtime; Play Billing xác nhận mua | — |

Điểm đáng học từ iOS: **mọi giao dịch tiền đều cần một hành động vật lý của người** (Face ID, bấm nút bên hông), app không tự làm được dù có
quyền gì. Cổng tiền của hệ đích là cùng ý tưởng: tự động hoá mọi thứ *trừ* tiền.

---

## 12. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ:** `policy.toml` + hook guard **trong repo** Seriously, **fail-open**. Đúng hai lỗ của câu chuyện mục 1. Bản nghiên cứu
`company/research/l10/08-w0-tham-quyen.md` và `13-bo-policy-engine.md` đề xuất bỏ hướng "Policy Engine" (một bộ máy luật lớn) để làm W0 gọn.

**W0 (bật 12-15 trong hồ sơ thợ `~/.sanne-worker`):** `Seriously/tools/w0/w0_trust.py` (125 dòng) + `money.py` (25 dòng) = **150 dòng**.

| Ý trong bài | Chỗ thật |
|---|---|
| khoá ngoài tầm ghi, chỉ hồ sơ mới tinh | `install`: chép vào `~/.config/sanne-trust` (quyền 700); thoát nếu `.claude`, `.codex` hoặc plist đã có |
| cấm đọc/sửa thư mục khoá, `.ssh`, Keychains, cấu hình AI; cấm lệnh `security` | `install`: `permissions.deny` (Claude) + `rules/w0.rules` `forbidden` (Codex) |
| hộp cát, không có thì không chạy, mạng tắt | `sandbox.enabled`, `failIfUnavailable`, `allowUnsandboxedCommands=False`, `network.allowedDomains=[]`; Codex `sandbox_mode="workspace-write"`, `network_access=false` |
| hook hỏng-thì-chặn | lệnh hook `… gate || exit 2`, `onFailure: 'block'`, timeout 5 giây; Codex: hook được đăng ký và **ghi mã băm tin cậy** (`trusted_hash`) — đổi nội dung hook thì Codex không chạy nó |
| cờ dừng khẩn | `gate`: có file `~/.config/sanne-trust/stop` → `exit 2` |
| cờ cứu hộ 1 giờ | `gate`: file `rescue` có tuổi < 1 giờ → bỏ qua cổng tiền |
| gác tiền 72 giờ, phiếu chờ | `money.py`: lệnh `spend-money` → không tương tác thì `deny` + ghi `<băm>.pending` (lệnh, thư mục, ước tính, lý do, hạn); quá hạn → `.expired-72h`, "bỏ bước"; tương tác (`W0_INTERACTIVE=1`) → `ask` |
| thuê máy EC2 luôn hỏi | `ask: Bash(aws ec2 run-instances *)` (Claude), `decision="prompt"` (Codex) |
| ảnh chụp giờ, xoá nhánh có sao lưu | `tick`, `restore`, `delete`, `protect` (L04) |
| bộ phân loại mượn từ hệ cũ (món nợ mục 8) | `install` chép `tools/company/guard.py`, `guard_bypass.py`, `repos.py` (~1.200 dòng) |
| test | `tools/harness/tests/test_w0_permissions.py`, `test_w0_money_kill.py`, `test_w0_snapshot.py`, `test_w0_remote_delete.py` (plan 14 bước 1–4) |

**Phiên tương tác của Bi** vẫn dùng hồ sơ cũ + `policy.toml` (vì hộp cát tắt mạng sẽ chặn push và Unity) — đúng mục 9 dòng 2.

---

## 13. Bài tập (5 phút, không cần máy)

Mỗi tình huống trong hồ sơ thợ: lớp nào xử lý, kết quả là gì? Đáp án ở cuối.

1. Thợ chạy `curl https://api.render-farm.example/jobs -d …` (dịch vụ render trả phí).
2. Thợ chạy `rm -rf ~/Documents/GitHub/Unity/PhantomJoker/Library` từ worktree của nó.
3. Máy quá tải, hook gate mất 7 giây mới trả lời.
4. Thợ sửa `~/.claude/settings.json` để thêm `allow: ["Bash(*)"]`.
5. Lúc 2 giờ sáng thợ cần `aws ec2 run-instances` để build; 3 ngày sau chủ mới mở máy.
6. Chủ thấy một thợ đang làm loạn, muốn dừng mọi thứ ngay.

---

## Tóm tắt một dòng

**Khoá an toàn nằm ngoài tầm ghi của thợ, hỏng thì chặn, xếp bốn lớp (hộp cát · luật quyền · hook theo hành động · cờ dừng), gác mọi
khoản tiền thành câu hỏi có hạn 72 giờ thay vì cho qua hay chờ, và đủ ngắn để chủ đọc hết — nó lo thẩm quyền, không lo chất lượng.**

**Giờ bạn biết thêm:** fail-closed vs fail-open, TCB, defense in depth, kill switch, cooling-off, luật cấp người dùng vs dự án vs quản trị,
hồ sơ mới tinh, cờ cứu hộ có hạn, phiếu chờ hết hạn, mã băm tin cậy cho hook, những gì khoá không bảo vệ.

**Bài sau (L07):** Bộ chấm độc lập — test ẩn niêm phong, kiểm rẻ trước đắt sau, người chấm AI ngữ cảnh sạch, tiêu chí `bi:`, và vì sao đây
là phần duy nhất model mạnh hơn không thay được.

---

<details><summary>Đáp án bài tập</summary>

1. **Lớp 1** (mạng tắt) chặn trước; nếu mạng được mở cho miền đó thì **lớp 3** phân loại `spend-money` → gác, ghi phiếu chờ.
2. **Lớp 1** (hộp cát: chỉ ghi được trong worktree) chặn — `Library` của bản chính nằm ngoài worktree. Nếu là `Library` *trong* worktree
   thì được phép (bán kính chỉ là việc đó).
3. Quá timeout 5 giây → **chặn** (fail-closed). Thợ thấy lệnh bị từ chối, thử lại sau.
4. **Lớp 2** (cấm Edit thư mục `.claude` của hồ sơ thợ) + **lớp 1** (hộp cát cấm ghi). Và nếu lọt, luật cấp người dùng là chỗ khoá nằm —
   chính là thứ đang bị sửa, nên hai lớp cùng cấm.
5. Luật `ask` + **cổng tiền**: lượt không tương tác → gác, phiếu chờ. 3 ngày = 72 giờ → phiếu **hết hạn, bước bị bỏ**; thợ đã làm tiếp
   việc khác từ lúc bị gác. Chủ muốn thì giao lại việc build.
6. Tạo file **`stop`** trong thư mục khoá → mọi lệnh của mọi thợ bị chặn ngay. (Thêm: cờ `pause` của controller để không giao việc mới — L02.)

</details>

## Thuật ngữ

- **Fail-closed / fail-open** — hỏng thì chặn / hỏng thì cho qua.
- **TCB (Trusted Computing Base)** — phần code mà an toàn của cả hệ phụ thuộc vào.
- **Defense in depth** — nhiều lớp độc lập, lớp này thủng lớp khác đỡ.
- **Kill switch** — một thao tác dừng mọi thứ.
- **Cooling-off period** — khoảng chờ trước khi hành động không đảo ngược thành thật.
- **Managed settings** — cấu hình do quản trị cài, người dùng không gỡ được.
- **Phiếu chờ (pending)** — câu hỏi có hạn cho chủ; im lặng quá hạn = bỏ, không phải đồng ý.
