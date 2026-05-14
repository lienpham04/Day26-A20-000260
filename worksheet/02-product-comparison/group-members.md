---
artifact: group-members — Danh sách thành viên nhóm Lab 2
bai-tap: 2 — Phân tích sản phẩm AI (nhóm)
phase: Khai báo nhóm
nop-cuoi: Có — bắt buộc (nộp kèm analysis-report.pdf)
---

# Thành viên nhóm Lab 2

Lab 2 làm theo nhóm 2 học viên. Mỗi học viên có 1 repo riêng (`Day26-MãHọcViên`), nhưng nội dung Lab 2 (slide deck + screenshots + research notes) là sản phẩm chung — mỗi học viên copy bản chung về repo cá nhân của mình.

---

## Danh sách thành viên

| # | Mã học viên | Họ tên đầy đủ | Phân công chính |
|---|---|---|---|
| 1 | A20-00260 | Phạm Hoàng Kim Liên | Test GitHub Copilot + dựng slide S1, S2, S5 |
| 2 | A20-00138 | Nguyễn Bình Thành | Test Cursor + dựng slide S3, S4 |

---

## Nhiệm vụ thử nghiệm chung

Viết hàm Python kiểm tra một chuỗi có phải palindrome không (không phân biệt hoa thường, bỏ qua khoảng trắng và ký tự đặc biệt), kèm ít nhất 3 unit test.

**Câu prompt chính xác** (dán y nguyên vào cả 2 sản phẩm):

> "Write a Python function that checks if a string is a palindrome. The function should ignore case, spaces, and special characters. Include at least 3 unit tests."

**Ngành chọn**: B — Lập trình

**Sản phẩm A**: Cursor — https://www.cursor.com

**Sản phẩm B**: Claude Code (VS Code extension) — https://www.anthropic.com/claude-code

> Ghi chú: Ban đầu nhóm dự định test GitHub Copilot, nhưng thực tế đã test Claude Code extension trong VS Code. Product B được giữ nguyên là Claude Code vì hành vi Agent phát hiện file cũ và review thay vì tạo mới là một observation hợp lệ và thú vị về context-awareness của sản phẩm.

---

## Phân chia screenshot

- Sản phẩm A (Cursor) → A20-00260 (Phạm Hoàng Kim Liên) phụ trách chụp
- Sản phẩm B (Claude Code) → A20-00138 (Nguyễn Bình Thành) phụ trách chụp

---

## Ghi chú

- Mỗi thành viên copy folder `02-product-comparison/` (đã hoàn thiện) vào repo cá nhân của mình.
- Slide deck `analysis-report.pdf` và `analysis-report-link.md` (nếu có) là sản phẩm chung — 2 thành viên cùng tên trong credits của slide deck.
- File `group-members.md` này phải giống nhau ở cả 2 repo cá nhân (cùng nội dung, cùng 2 mã học viên).

---

## Cấu trúc Analysis Report — S5 mở rộng

Slide deck Analysis Report có 5 mục bắt buộc (S1 → S5). Mục S5 (Product Judgment) được mở rộng thành 8 mục con để bám sát 5 chiều phân tích định lượng (user base, tăng trưởng, doanh thu, moat, data flywheel) đã làm ở Lab 1 Phần B.

- **S5.1 Verdict** — mỗi sản phẩm xếp loại Strong / Promising / Weak / At Risk, kèm lý do 1 câu.
- **S5.2 User base + tăng trưởng** — số liệu công khai (MAU, DAU, paid users, growth rate) cho cả 2 sản phẩm + nguồn.
- **S5.3 Doanh thu / pricing power** — mức giá so với value cung cấp; ARR/MRR nếu công khai; pricing strategy (freemium, premium, enterprise).
- **S5.4 Moat phân tích** — đánh giá 5 loại moat (data / network / switching cost / brand / distribution) cho từng sản phẩm; moat nào mạnh, moat nào dễ bị copy.
- **S5.5 Data flywheel + feedback loop** — hành động người dùng nào feed lại model; loop có compounding không; sản phẩm có thu thập feedback systematically.
- **S5.6 Niche Down + AI Feature Map** — sản phẩm có niche rõ không; map User Value / User Alignment / Business Value cho từng sản phẩm.
- **S5.7 Spark → Loop → System** — mỗi sản phẩm đang ở giai đoạn nào; dự báo 12 tháng tới.
- **S5.8 Liên hệ Lab 1 case** — 2 sản phẩm có rủi ro disruption-style tương tự case Lab 1 không; bài học rút từ Lab 1 áp dụng được gì?

Nhóm bắt buộc xong S5.1, S5.6, S5.7, S5.8. S5.2–S5.5 là phần mở rộng — nhóm khá phải hoàn thành đủ; nhóm Đạt có thể ghi "không có nguồn công khai" cho 1-2 số liệu, miễn ghi rõ.
