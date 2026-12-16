# Chặng L — Kiến trúc đích: giải thích toàn bộ hệ thống, mỗi bài một tầng

Bi 12-15: "phải kỹ, chi tiết". Mỗi bài cùng độ sâu với D03 (khuôn CACH-HOC.md: chuyện → dừng 30 giây → 3–5 cách + ưu/nhược/điểm gãy
→ bảng → scale → 4 nền tảng → ví dụ thật Seriously ở cuối → bài tập). Trang tổng quan: Seriously `company/research/l10/14-de-hieu.html`.

| # | Bài | Tầng (sơ đồ 5 tầng) | Trạng thái |
|---|---|---|---|
| L00 | Bản đồ: 5 tầng, một việc đi qua hệ thống từ đầu tới cuối, vì sao hệ cũ phình | tất cả | **xong** ([bài](00-ban-do-5-tang.md)) |
| L01 | Sổ việc là sự thật duy nhất: trạng thái, ai được ghi, nhật ký chỉ-thêm | kiểm soát | **xong** ([bài](01-so-viec-su-that-duy-nhat.md)) |
| L02 | Controller không dùng AI: vòng reconcile, cùng đầu vào cùng quyết định, chống chạy trùng | kiểm soát | **xong** ([bài](02-controller-khong-dung-ai.md)) |
| L03 | Tài nguyên: hạn mức, chuỗi hãng, trần giờ/tiền, hết hạn mức không tính là trượt | thực thi | **xong** ([bài](03-tai-nguyen-han-muc-tran.md)) |
| L04 | Cách ly: worktree mỗi việc, hồ sơ thợ riêng, snapshot + đường lùi | thực thi | **xong** ([bài](04-cach-ly-worktree-ho-so-duong-lui.md)) |
| L05 | Cổng gọi AI (AgentPort): một giao diện cho Claude/Codex, lời giao dựng thế nào | trí tuệ | **xong** ([bài](05-cong-goi-ai-loi-giao.md)) |
| L06 | Khoá W0: quyền, sandbox, hook, cờ dừng, cổng tiền 72h | kiểm soát | **xong** ([bài](06-khoa-w0-tham-quyen.md)) |
| D03 | Luật đặt ở đâu, bắt lỗi sớm | kiểm soát | **xong** ([bài](../D-hook-cong/03-luat-dat-o-dau-bat-loi-som.md)) |
| L07 | Bộ chấm độc lập: test ẩn niêm phong, rẻ-trước-đắt-sau, AI chấm sạch, "bi:" | chấm | **xong** ([bài](07-bo-cham-doc-lap.md)) |
| L08 | Gộp + sổ nhận: rebase, ff-only, vì sao không merge tay | chấm → tổ chức | **xong** ([bài](08-gop-va-so-nhan.md)) |
| L09 | Đo 4 số a/b/c/d và vòng phản hồi | chấm → tổ chức | **xong** ([bài](09-do-4-so.md)) |
| L10 | Tri thức: gói domain thay phòng ban, AI tự tìm khi cần | trí tuệ | **xong** ([bài](10-tri-thuc-goi-mang-rag-graph.md)) |
| L11 | Đổi hệ thống = thí nghiệm: bộ việc chuẩn, holdout, A/A, xoá thứ không giúp | tiến hoá | **xong** ([bài](11-doi-he-thong-la-thi-nghiem.md)) |
