# Bài L04 — Cách ly: bản sao riêng mỗi việc, hồ sơ thợ riêng, ảnh sao lưu và đường lùi

> **Bạn đã biết** (L00–L03): harness giữ 5 loại việc, trong đó loại 4 là **cô lập + đường lùi**; controller giao việc vào một "bản sao
> riêng" (worktree) và không cho hai việc trùng vùng file (`touches`) chạy cùng lúc; thợ chạy trong một **hồ sơ thợ** riêng dùng tài khoản
> dành cho nó.
> **Bài này mổ phần cô lập:** thợ được làm việc *ở đâu*, *với danh tính nào*, *đụng được tới đâu*, và khi hỏng thì quay về bằng những đường
> nào, mỗi đường tốn bao nhiêu.
> Đọc khoảng 20 phút.

---

## 1. Câu chuyện

Hai trợ lý AI cùng làm trong **một thư mục dự án**: A làm biển hiệu, B sửa menu. Nhóm có luật viết trong file hướng dẫn: *"trước khi sửa
thì ghi tên vào bảng phân công; không dùng lệnh cất tạm (`git stash`) vì nó cất luôn file của người khác"*.

A làm xong, muốn chạy test trên bản sạch. A **quên luật** (luật nằm ở dòng 140 của file hướng dẫn dài), gõ `git stash` → toàn bộ thay đổi
chưa lưu của B biến mất khỏi thư mục. B đang giữa chừng, thấy file của mình "tự quay về bản cũ", nghĩ là mình sửa nhầm, viết lại từ đầu.

Chiều hôm đó, một trợ lý khác dọn dẹp, chạy lệnh xoá thư mục `Library` của Unity cho "build sạch" — nhưng gõ nhầm đường dẫn, xoá luôn
một thư mục ảnh tham chiếu chưa commit. Không có bản sao lưu nào gần hơn hôm qua.

Không ai cố tình. Hai sự cố có chung một gốc: **tác hại của một hành động không có biên giới**. Mọi thứ đều đụng được mọi thứ, và luật
"đừng đụng" chỉ là chữ.

## 2. Dừng 30 giây

- Với mỗi sự cố, nghĩ một cách làm cho nó **không thể xảy ra** (không phải "nhắc kỹ hơn").
- Xếp các cách quay về sau khi hỏng theo **chi phí** — từ "mất 1 giây" tới "mất cả ngày".
- Đoán: nếu mỗi việc có một thư mục riêng, cái gì của dự án Unity sẽ trở thành **vấn đề**?

---

## 3. Ý chính trong một câu

> **Đừng dặn thợ "cẩn thận" — hãy làm cho mọi hành động của thợ có tầm phá giới hạn và mọi tầm phá đều có đường lùi rẻ. Biên giới vật lý
> (thư mục riêng, hồ sơ riêng, sandbox) thay cho luật dặn.**

Tên chuẩn:
- **Blast radius** (bán kính vụ nổ): nếu thứ này hỏng tệ nhất, nó kéo theo bao nhiêu thứ khác. Thiết kế tốt = bán kính nhỏ.
- **Isolation by construction** (cô lập do cấu trúc): hai bên không *thể* đụng nhau, thay vì hai bên *được dặn* không đụng nhau. Cùng họ với
  poka-yoke (D03).
- **Cattle, not pets** (gia súc, không phải thú cưng): chỗ làm việc là đồ dùng một lần — tạo ra, dùng, vứt — không phải thứ được chăm và sửa
  tại chỗ. Hỏng thì vứt cả cái, tạo cái mới.
- **Least privilege** (D03): mỗi danh tính chỉ có đúng quyền cần cho việc.

---

## 4. Ba lớp cô lập — mỗi lớp trả lời một câu

| Lớp | Câu hỏi | Cơ chế | Chặn được sự cố nào |
|---|---|---|---|
| **1. Chỗ làm** | thợ sửa file *ở đâu*? | mỗi việc một thư mục làm việc riêng trên nhánh riêng | A cất mất file của B; hai việc ghi đè nhau; một việc hỏng làm bẩn bản chính |
| **2. Danh tính** | thợ *là ai* khi chạy lệnh? | một hồ sơ người dùng riêng cho thợ: cấu hình, tài khoản, khoá an toàn riêng | thợ dùng tài khoản cá nhân của chủ; thợ đọc mật khẩu/khoá SSH của chủ; thợ sửa cấu hình an toàn của chính nó |
| **3. Hộp cát** (sandbox) | thợ *đụng được tới đâu* trên máy? | hệ điều hành chặn ghi ngoài thư mục được phép, chặn mạng | lệnh xoá gõ nhầm đường dẫn ra ngoài dự án; tải mã lạ từ mạng |

Và một lớp **đường lùi** cho những gì lọt qua cả ba (mục 7).

Ba lớp không thay nhau. Thư mục riêng không ngăn thợ đọc khoá SSH; hồ sơ riêng không ngăn thợ xoá nhầm trong chính thư mục của nó; sandbox
không ngăn hai thợ cùng sửa một file nếu cả hai được phép ghi chỗ đó.

---

## 5. Lớp 1 — chỗ làm: năm cách, thử trên cùng câu chuyện

### Cách A — Chung một thư mục + luật dặn (bảng phân công, "không stash")

- **Ưu:** không tốn ổ đĩa; không phải dựng gì.
- **Nhược:** an toàn phụ thuộc trí nhớ của AI về một dòng luật — đúng câu chuyện mục 1. Mỗi sự cố mới sinh thêm một luật.
- **Điểm gãy:** từ hai thợ chạy cùng lúc.

### Cách B — Mỗi việc một bản clone đầy đủ của kho code

- **Ưu:** cô lập hoàn toàn, kể cả lịch sử git.
- **Nhược:** tốn ổ đĩa và thời gian clone; mỗi bản tự đồng bộ với bản chính, dễ lệch.
- **Điểm gãy:** kho lớn (game có nhiều asset) → mỗi việc tải lại vài GB.

### Cách C — Git worktree: một kho, nhiều thư mục làm việc (hệ đích)

`git worktree add <thư-mục> -b feat/<việc>` tạo một thư mục làm việc thứ hai, **dùng chung kho lịch sử** với bản chính, trên nhánh riêng.

- **Ưu:** tạo trong vài giây, gần như không tốn thêm ổ cho lịch sử. Mỗi việc một nhánh → gộp bằng git bình thường (L08). Vứt bằng một lệnh.
  Lượt thử lại **tiếp tục trên cùng nhánh** — công lượt trước không mất.
- **Nhược:** các file không theo dõi bởi git (cache, thư mục sinh ra) không được chia sẻ — mỗi worktree tự sinh lại.
- **Điểm gãy — đặc thù Unity:** thư mục `Library` (cache import asset) không nằm trong git. Worktree mới = `Library` rỗng = Unity import lại
  toàn bộ asset lần đầu, có thể mất hàng chục phút với dự án lớn. Cách giảm: tạo `Library` cho worktree bằng **bản sao copy-on-write** của
  `Library` bản chính (APFS trên macOS: `cp -c`, gần như tức thì, không tốn ổ cho tới khi file bị sửa), hoặc dùng Unity Accelerator/cache
  server. Vì Unity cũng là tài nguyên "một máy một bản" (L03), hệ đích cho chạy **một việc Unity một lúc**.

### Cách D — Container / máy ảo mỗi việc

- **Ưu:** cô lập cả hệ điều hành; gộp luôn lớp 1 và lớp 3.
- **Nhược:** Unity Editor, GPU, ký ứng dụng iOS cần macOS thật → container Linux không chạy được; máy ảo macOS nặng và có giới hạn giấy
  phép.
- **Điểm gãy:** công việc cần phần cứng thật (game, ứng dụng di động).

### Cách E — Ảnh chụp copy-on-write cả thư mục mỗi việc (APFS clone, btrfs snapshot)

- **Ưu:** tức thì, kèm cả file không theo dõi bởi git (giải luôn chuyện `Library`).
- **Nhược:** không có khái niệm nhánh → phải tự lấy thay đổi ra để gộp; phụ thuộc hệ thống file.
- **Điểm gãy:** khi cần gộp và xem lịch sử — tức là luôn luôn với code.

## 6. Bảng so sánh (lớp 1)

| | Hai việc đụng nhau? | Vứt khi hỏng | Tạo mất | Ổ đĩa | Gộp | Hợp với Unity |
|---|---|---|---|---|---|---|
| A. Chung thư mục | **có** | không vứt được | 0 | 0 | — | — |
| B. Clone đầy đủ | không | xoá thư mục | phút | nhiều | git | được, tốn |
| **C. Worktree** | **không** | **1 lệnh** | **giây** | **ít** | **git** | **được; `Library` cần sao CoW** |
| D. Container/VM | không | xoá | phút | nhiều | git | **không** (cần macOS + GPU) |
| E. CoW snapshot | không | xoá | tức thì | ít | tự làm | được |

**Quy luật rút ra:** chọn biên giới **rẻ nhất vẫn là biên giới vật lý**. Với code trong git, đó là worktree; với cache lớn ngoài git, ghép
thêm sao chép copy-on-write.

---

## 7. Lớp 2 và 3 — hồ sơ thợ và hộp cát

### Hồ sơ thợ (danh tính)

Trên macOS/Linux, các chương trình AI dòng lệnh đọc cấu hình, tài khoản đăng nhập, luật quyền từ thư mục nhà (`HOME`). Chạy thợ với `HOME`
trỏ vào một thư mục **khác** thư mục nhà của chủ thì:

| Thứ | Trong hồ sơ của chủ | Trong hồ sơ thợ |
|---|---|---|
| tài khoản AI | tài khoản cá nhân | tài khoản dành riêng cho thợ (hạn mức riêng — L03) |
| cấu hình quyền | thoải mái để chủ làm việc (push, mạng, Unity) | chặt: cấm đọc khoá SSH, Keychain, thư mục cấu hình an toàn; lệnh tiền phải hỏi |
| khoá an toàn (hook chặn tiêu tiền/xoá) | không bật (sandbox chặn mạng sẽ chặn cả push và Unity của chủ) | bật, **hỏng thì chặn** (fail-closed) |
| cấu hình an toàn ở đâu | — | trong thư mục thợ **không ghi được**; thợ không tự gỡ khoá của mình |

Vì sao không bật khoá cho cả hồ sơ của chủ: hộp cát chặn mạng sẽ chặn luôn những việc chủ cần (đẩy code, tải gói). Hai hồ sơ = hai mức tin
cậy, đúng *least privilege*.

**Một chi tiết thực tế trên macOS:** Keychain (kho mật khẩu của hệ thống) gắn với người dùng thật, không đi theo `HOME` giả. Nên lệnh đăng
nhập trong hồ sơ thợ có thể hỏng. Cách xử lý: chủ tạo một **token dài hạn** cho thợ một lần, cất vào Keychain của chủ dưới một tên riêng;
controller đọc token đó và đưa cho thợ qua biến môi trường lúc khởi chạy. Thợ **không** đọc Keychain trực tiếp (bị cấm trong luật quyền).

### Hộp cát (sandbox)

Các chương trình AI chính hãng có sẵn hộp cát dùng cơ chế của hệ điều hành (macOS: Seatbelt; Linux: bubblewrap / Landlock): chỉ cho ghi
trong thư mục làm việc, chặn mạng hoặc chỉ cho vài tên miền. Hệ đích **dùng hộp cát của hãng**, không tự viết — vì viết hộp cát đúng là bài
toán bảo mật khó, và hãng có đội lo.

Một lớp nhỏ thêm trong thư mục làm việc: **cổng vùng file** (`touches`, D03) — hook chặn lệnh sửa file nằm ngoài vùng việc đã khai, trả về
lý do. Hộp cát chặn "ra khỏi dự án"; cổng vùng file chặn "ra khỏi phần dự án của việc này".

---

## 8. Đường lùi — năm nấc, từ rẻ tới đắt

Những gì lọt qua ba lớp thì phải quay về được. Năm nấc, nấc trên rẻ hơn và dùng thường xuyên hơn:

| Nấc | Hỏng kiểu gì | Quay về bằng | Mất bao lâu | Ai làm |
|---|---|---|---|---|
| 1 | thợ làm sai trong một lượt | lượt sau đọc lý do trượt, sửa trên cùng nhánh | phút | thợ |
| 2 | nhánh của việc hỏng hẳn | vứt worktree + xoá nhánh, giao lại từ bản chính | giây | controller |
| 3 | bản chính bị gộp nhầm | git: mỗi việc là một commit fast-forward, quay lại commit trước | giây | chủ |
| 4 | file ngoài git bị xoá/ghi đè (ảnh ref, cấu hình máy) | **ảnh chụp mỗi giờ, giữ 7 ngày** | phút | chủ |
| 5 | nhánh trên kho từ xa bị xoá | trước khi xoá, công cụ xoá **đóng gói nhánh** thành file sao lưu + ghi nhật ký | phút | chủ |

Ba quy tắc cho nấc 4–5:

- **Ảnh chụp mỗi giờ phải rẻ.** Dùng kỹ thuật **liên kết cứng** (hard link, `rsync --link-dest`): file không đổi so với giờ trước thì ảnh
  mới chỉ trỏ vào cùng dữ liệu, không chép lại. 168 ảnh (7 ngày × 24 giờ) tốn gần bằng một bản + phần thay đổi.
- **Khôi phục ra chỗ mới, không ghi đè tại chỗ.** Khôi phục nhầm ảnh mà ghi đè thì mất luôn bản hiện tại. Chép ảnh ra một thư mục khác, chủ
  so rồi tự chọn.
- **Ảnh chụp nằm ngoài tầm ghi của thợ.** Ảnh chụp mà thợ xoá được thì không phải đường lùi.

Và một quy tắc cho cả năm nấc: **xoá vĩnh viễn là việc của chủ.** Hệ thống chỉ *chuyển* (vứt worktree vẫn giữ được commit trong nhật ký
git một thời gian; ảnh cũ hơn 7 ngày tự bỏ là chính sách chủ đã đặt).

---

## 9. Scale: nhỏ / vừa / lớn thì cái gì vỡ

| Quy mô | Tình hình | Cái vỡ | Cách giữ |
|---|---|---|---|
| **Nhỏ** — 1 thợ | chung thư mục cũng tạm được | xoá nhầm, không có đường lùi | ảnh chụp mỗi giờ là thứ đáng làm đầu tiên |
| **Vừa** — vài thợ song song, 1 máy | worktree mỗi việc | **ổ đĩa** (mỗi worktree Unity một `Library`), **máy** (một Unity mỗi lúc), worktree mồ côi khi controller chết | sao `Library` bằng CoW; `parallel = 1` cho việc Unity; controller dọn worktree của việc đã `done` |
| **Lớn** — nhiều máy, nhiều người | mỗi máy worktree riêng | danh tính: ai được làm gì trên kho chung; ảnh chụp mỗi máy không đủ | mỗi máy/thợ một tài khoản kho với quyền tối thiểu (chỉ đẩy nhánh `feat/*`, không đẩy `main`); kho từ xa bật **cấm xoá nhánh, cấm đẩy đè** ở phía máy chủ |

Ở quy mô lớn, biên giới quan trọng nhất dời từ máy cá nhân lên **máy chủ kho code**: luật "không ai đẩy đè `main`" đặt ở máy chủ thì không
thợ nào trên bất kỳ máy nào vượt được.

---

## 10. Bốn nền tảng

| | Chỗ làm riêng | Ảnh chụp rẻ | Hộp cát | Danh tính riêng |
|---|---|---|---|---|
| **macOS** | git worktree | APFS: `cp -c` (clone), snapshot cục bộ của Time Machine; `rsync --link-dest` | Seatbelt (`sandbox-exec`, dùng bởi Claude Code/Codex) + TCC | `HOME` riêng; Keychain **không** đi theo `HOME` |
| **Linux** | git worktree | btrfs/ZFS snapshot, overlayfs; `rsync --link-dest` | bubblewrap, Landlock, seccomp; container | `HOME` riêng hoặc user riêng |
| **Windows** | git worktree (đường dẫn dài cần bật `core.longpaths`) | VSS (Volume Shadow Copy), ReFS block clone | AppContainer, Windows Sandbox; thường chạy thợ trong **WSL** cho đơn giản | `USERPROFILE` riêng hoặc tài khoản riêng; Credential Manager thay Keychain |
| **iOS / Android** | mỗi app một thư mục container — đúng mẫu "mỗi việc một chỗ làm" | iCloud / Auto Backup | sandbox bắt buộc cho mọi app | mỗi app một danh tính (UID riêng trên Android) |

iOS và Android là bằng chứng mạnh nhất cho bài này: chúng **bắt buộc** cô lập cho mọi app từ ngày đầu, và nhờ vậy cho người lạ cài hàng
triệu app mà máy không hỏng. Không app nào được "dặn đừng đọc ảnh của app khác" — chúng đơn giản là không đọc được.

---

## 11. Ví dụ thật: Seriously làm thế này

*(Bỏ qua phần này vẫn hiểu bài.)*

**Hệ cũ là cách A.** Nhiều phiên Claude/Codex làm chung cây `Seriously/` và chung cây từng game, với `docs/ai/WORKBOARD.md` (giành mảng),
luật "pull trước, commit ngay", và luật **"không `git stash` cây dùng chung"** (có trong bộ nhớ của Claude, sinh ra từ một sự cố thật:
stash làm mất file của phiên khác). Hook trong repo là fail-open. Toàn bộ là luật dặn.

**Lõi mới:**

| Ý trong bài | Chỗ thật |
|---|---|
| worktree mỗi việc, nhánh `feat/<id>`, ngoài repo game | `sanne-core/core.py` `Game.ensure_wt` → `~/.sanne-core/<game>/wt/<id>`; tạo bằng `git worktree add -B feat/<id>` |
| lượt thử lại tiếp tục trên cùng nhánh | `ensure_wt` chỉ tạo khi thư mục chưa có |
| vứt khi xong | `Game.drop_wt` (sau khi gộp — `def merge`) |
| cổng vùng file trong worktree | `ensure_wt` ghi `.sanne/touches.json` + `.claude/settings.local.json` (hook `gates/touches.py`); hai file này bị loại khỏi git qua `info/exclude` và từ chối nếu là liên kết |
| hồ sơ thợ | `~/.sanne-worker`; `def agent_env` đặt `HOME` + `CODEX_HOME`, đọc token từ Keychain mục `sanne-worker-claude` |
| khoá W0 trong hồ sơ thợ, fail-closed, ngoài tầm ghi | `Seriously/tools/w0/w0_trust.py` `install`: chép vào `~/.config/sanne-trust`, cấm Read/Edit thư mục đó + `.ssh` + Keychains + cấu hình `.claude`/`.codex`; sandbox `failIfUnavailable`, mạng tắt; hook `onFailure: block`; chỉ cài vào hồ sơ **mới tinh** |
| ảnh chụp mỗi giờ, 7 ngày, hard link | `w0_trust.py` `tick`: `rsync -ac --link-dest`, xoá ảnh cũ hơn 168 giờ; launchd `sanne.w0` (PJ `Assets/ProjectSettings/Packages/production/tools` + sanne-kit) |
| khôi phục ra chỗ mới | `w0_trust.py` `restore <ảnh> <đích>`: `copytree` sang đích, không ghi đè |
| xoá nhánh từ xa có sao lưu | `w0_trust.py` `delete`: đóng gói `bundle`, kiểm bản gói bằng `fsck`, ghi `audit.jsonl`, rồi mới xoá; không bao giờ xoá `main`; `protect` bật `denyNonFastForwards` + `denyDeletes` ở kho |
| một Unity mỗi lúc | `config.toml` `parallel = 1`; chấm qua `PhantomJoker/tools/conductor/unity-turn.sh` |

**Chưa dựng:** sao `Library` bằng `cp -c` cho worktree Unity (hiện worktree mới import lại từ đầu — sẽ đo ở việc PJ thật đầu tiên); dọn
worktree mồ côi.

---

## 12. Bài tập (5 phút, không cần máy)

Mỗi sự cố: lớp nào (1 chỗ làm / 2 danh tính / 3 hộp cát / đường lùi nấc mấy) chặn hoặc cứu? Đáp án ở cuối.

1. Thợ chạy `git checkout .` trong worktree của mình, mất hết thay đổi chưa commit.
2. Thợ đọc `~/.ssh/id_ed25519` để "kiểm tra cấu hình git".
3. Hai việc cùng sửa `Assets/UI/Menu.prefab`.
4. Thợ tải một script từ một trang lạ rồi chạy.
5. Chủ phát hiện ảnh tham chiếu trong `production/ref/` bị ghi đè từ 2 ngày trước.
6. Thợ sửa `.claude/settings.local.json` trong worktree để tắt cổng vùng file.

---

## Tóm tắt một dòng

**Cho mỗi việc một chỗ làm vứt được, cho thợ một danh tính có ít quyền, để hệ điều hành chặn những gì nằm ngoài, và giữ năm nấc đường
lùi từ "vứt worktree" tới "gói nhánh trước khi xoá" — biên giới vật lý thay cho luật dặn.**

**Giờ bạn biết thêm:** blast radius, isolation by construction, cattle not pets, git worktree, copy-on-write clone, hồ sơ thợ / `HOME`
riêng, fail-closed, Seatbelt / bubblewrap / AppContainer, ảnh chụp hard link, khôi phục ra chỗ mới, git bundle, chặn đẩy đè ở máy chủ.

**Bài sau (L05):** Cổng gọi AI — một giao diện duy nhất cho mọi hãng, lời giao được dựng từ những gì (và cố ý *không* có những gì), vì sao
chỉ hai "cổng" chứ không phải bảy.

---

<details><summary>Đáp án bài tập</summary>

1. Không lớp nào chặn (đó là thư mục của chính thợ, thợ được ghi). **Bán kính chỉ là việc đó** nhờ lớp 1; cứu bằng nấc 1 (lượt sau làm
   lại) — và ghi chú tiến độ giúp lượt sau không lặp sai.
2. **Lớp 2** (luật quyền của hồ sơ thợ cấm Read `.ssh`) + **lớp 3** (hộp cát cấm đọc). Hai lớp cho cùng một luật vì đây là bí mật.
3. **Controller** không cho chạy song song (trùng `touches`, L02) + **lớp 1** (mỗi việc một nhánh; nếu vẫn xung đột thì lúc gộp thành
   trượt, L08).
4. **Lớp 3**: hộp cát tắt mạng → không tải được.
5. **Nấc 4**: ảnh chụp giờ còn giữ 7 ngày → `restore` ảnh của 2 ngày trước ra thư mục mới, so, chép lại.
6. Lệnh `Edit` bị chính cổng chặn (file nằm ngoài `touches`); qua lệnh shell thì có thể lọt — nhưng **bộ chấm** vẫn kiểm vùng file ở cuối
   (D03: cổng sớm để rẻ, chốt cuối để bảo đảm). Bán kính vẫn chỉ là worktree đó.

</details>

## Thuật ngữ

- **Blast radius** — phạm vi thiệt hại khi một thứ hỏng tệ nhất.
- **Isolation by construction** — không thể đụng nhau do cấu trúc, thay vì được dặn.
- **Git worktree** — thư mục làm việc thứ hai của cùng kho git, trên nhánh riêng.
- **Copy-on-write (CoW) clone** — bản sao tức thì, chỉ tốn chỗ khi một bên sửa.
- **Hard link** — hai tên file trỏ cùng dữ liệu; dùng để ảnh chụp không chép lại file không đổi.
- **Fail-closed** — cơ chế an toàn hỏng thì chặn, không cho qua.
- **Sandbox (hộp cát)** — hệ điều hành giới hạn file và mạng một tiến trình được đụng.
- **Git bundle** — gói một nhánh (cả lịch sử) thành một file để cất và khôi phục.
