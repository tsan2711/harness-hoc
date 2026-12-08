# Chặng J — Niềm tin vào agent: từ "agent tự khai" sang "máy kiểm + quyền kiếm được"

Chuỗi 15 bài, một mạch nhân quả. Thứ tự đọc: J00–J07 như cũ; **J08 trước** (bức tranh toàn cảnh hôm nay), rồi J09–J12 (mỗi bài đào một chặng), **J13** (kế hoạch sửa tiếp theo), **J14** nối cả lại: một kế hoạch đi từ ý tới con số chấm lại. Nguồn: plan migrate `tools/harness/wip/trust-migration-plan.md` của một monorepo game (không công khai).

| Bài | Nội dung |
|---|---|
| [J00](00-tong-quan.md) | Vì sao review chặt hơn không đủ; bốn mắt xích (verification → cổng → eval → quyền) |
| [J01](01-vong-lap-dung.md) | Vì sao vòng lặp quan trọng: outer loop, DONE bằng lệnh kiểm, hill-climb, stuck |
| [J02](02-do-truoc-khi-sua.md) | Baseline, chỉ số hậu quả, Goodhart, sai nền |
| [J03](03-thang-cuong-che.md) | Thang cưỡng chế, shadow→enforce, replay false-positive |
| [J04](04-verification.md) | Agent tự chạy sản phẩm, Feature Map, đúng ≠ đẹp |
| [J05](05-eval-cho-skill.md) | Eval cho skill, rò rỉ đánh giá, Wilson/Newcombe |
| [J06](06-quyen-kiem-duoc.md) | Autonomy theo số đo, write_paths, cô lập thật vs regex |
| [J07](07-ba-vong-phan-hoi.md) | "Đêm qua làm được gì?": ai kiểm người nói "xong" (bản dễ đọc; [bản kỹ thuật](07b-ba-vong-phan-hoi-ky-thuat.md)) |
| [J08](08-harness-hien-tai.md) | **Học trước J09–J13.** Một việc đi qua hệ chạy đêm: bảy chặng, mỗi chặng chặn gì, còn hở gì |
| [J09](09-khi-nao-dung.md) | Việc không tiến thì khi nào dừng: bảy lớp dừng, luật kẹt chạy chỉ-ghi và số cắt nhầm, vì sao chỉ cho sửa một lần |
| [J10](10-ai-so-huu-xong.md) | Ai định nghĩa "xong": gói ý định 5 quyết định, điều kiện phát hành theo mốc, luật một chiều (ratchet) |
| [J11](11-hoi-nguoi-khi-nao.md) | Hỏi người khi nào: ba loại quyết định, thước đo "số lần bị hỏi mỗi việc xong", hỏi theo mốc |
| [J12](12-plan-la-du-bao.md) | Kế hoạch là dự báo: ước rồi so thật, "cách làm" cân 2–3 phương án, agent tự tin quá mức, cỡ việc |
| [J13](13-plan-migrate.md) | Kế hoạch sửa tiếp theo và thứ tự: đo trước, sửa theo số đo; những gì cố ý không làm |
| [J14](14-plan-di-tron-duong.md) | **Đọc cuối.** Một kế hoạch đi trọn đường tám chặng: chỗ nào máy chặn, chỗ nào chỉ là luật chữ ([bản kỹ thuật](14b-plan-di-tron-duong-ky-thuat.md)) |

Khuôn bài: [../CACH-HOC.md](../CACH-HOC.md). Mỗi bài ≤ 10 phút, chỉ dùng khái niệm của bài trước.
