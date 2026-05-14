---
artifact: 3 — Outline 5 mục cho slide deck Analysis Report
bai-tap: 2 — Phân tích 2 sản phẩm AI (nhóm 2 học viên)
phase: Phase 3 — Dựng slide deck (15 phút)
input: 1-research-notes.md + 2-comparison-table.md + screenshots/
nop-cuoi: Có gián tiếp — outline này dùng làm cốt cho analysis-report.pdf
---

# 3 — Outline 5 mục cho slide deck

## Thông tin chung

- **Mã 2 thành viên + tên**: A20-00260 (Phạm Hoàng Kim Liên) + A20-00138 (Nguyễn Bình Thành)
- **Ngành chọn**: B — Lập trình
- **Nhiệm vụ chung**: Viết hàm Python kiểm tra palindrome, bỏ qua hoa/thường + khoảng trắng + ký tự đặc biệt, kèm ≥ 3 unit test
- **Sản phẩm A**: Cursor — https://www.cursor.com
- **Sản phẩm B**: Claude Code (VS Code extension) — https://www.anthropic.com/claude-code
- **Câu prompt**: "Write a Python function that checks if a string is a palindrome. The function should ignore case, spaces, and special characters. Include at least 3 unit tests."

---

## S1 — Product Moment

### S1.1 — Bảng so sánh nhanh

| Yếu tố | Cursor | Claude Code |
|---|---|---|
| Tên + URL | Cursor · cursor.com | Claude Code · anthropic.com/claude-code |
| Entry point | IDE độc lập, Agent chat panel mở sẵn bên phải | VS Code + Claude Code extension panel bên phải |
| Ý định người dùng | Code với AI ngay trong editor, không cần đổi tool | Dùng Claude làm AI coding agent trong VS Code hiện có |
| Surface chính | IDE + Agent chat | IDE + extension panel |
| Đăng nhập / paywall | Đã đăng nhập, Free tier hoạt động | Cần Pro $20/tháng để dùng Claude Code |

### S1.2 — Bằng chứng

- `screenshots/product-A-1-entry.png` — Cursor IDE với Agent panel, placeholder "Plan, Build, / for commands"
- `screenshots/product-B-1-entry.png` — VS Code với Claude Code panel, Sessions history hiển thị

### S1.3 — Nhận định

Cursor tạo first impression tốt hơn: IDE tích hợp sẵn, mở project là có Agent chat ngay — không cần cài thêm gì. Claude Code yêu cầu có VS Code sẵn + cài extension + đăng nhập Pro — nhiều bước hơn cho người dùng mới. Tuy nhiên với developer đã dùng VS Code, Claude Code không thay đổi workflow hiện tại.

---

## S2 — Workflow Evidence

### S2.1 — Luồng người dùng

```
TRƯỚC khi gặp AI:
- Developer đang viết code Python, cần hàm palindrome + test — thường phải tự viết hoặc tìm StackOverflow

TRONG khi dùng Cursor:
1. Mở Cursor IDE, project đã load
2. Gõ prompt vào Agent chat panel bên phải
3. Cursor tạo 2 file (palindrome.py + test_palindrome.py) trực tiếp trong project
4. Cursor chạy test tự động, xác nhận pass
5. Bấm "Keep All" để giữ file

TRONG khi dùng Claude Code:
1. Mở VS Code, mở Claude Code panel
2. Gõ cùng prompt
3. Claude Code scan project, phát hiện file đã có (từ Cursor)
4. Review file hiện có thay vì tạo mới
5. Đề xuất chạy: python test_palindrome.py

SAU khi dùng AI:
- File đã có sẵn trong project, chạy được ngay
- Developer có thể tiếp tục code, không cần bước trung gian nào
```

### S2.2 — 3 Friction Areas

| Friction | Cursor | Claude Code |
|---|---|---|
| **Physical load** | 0 switching: gõ prompt → file tạo trong IDE → 1 click Keep All | Cần cài extension + chuyển focus sang panel; nếu project có file cũ phải xóa trước để test sạch |
| **Cognitive burden** | Placeholder gợi ý rõ, hint "Try Plan Mode" tự nhiên | "Default Approvals" mode không trực quan với người mới; Sessions cũ có thể gây nhầm context |
| **User workarounds** | Không cần workaround trong test này | Cần xóa file Cursor tạo ra trước nếu muốn xem Claude Code tạo độc lập |

### S2.3 — Bằng chứng

- `screenshots/product-A-2-input.png` + `screenshots/product-A-3-output.png`
- `screenshots/product-B-2-input.png` + `screenshots/product-B-3-output.png`

### S2.4 — Nhận định

Cursor giảm friction tốt hơn cho task này: luồng dùng là 1 bước (gõ → file tạo → keep), không cần rời IDE hay copy-paste. Claude Code có thế mạnh khác: context-awareness (phát hiện file sẵn, không duplicate) — nhưng trong test này lại thành nhược điểm vì không thể đánh giá output độc lập.

---

## S3 — Output & Trust

### S3.1 — Chất lượng output

- **Cursor**:
  - Trả lời đúng câu hỏi chính: Có — hàm `is_palindrome` xử lý đúng case/space/special chars
  - Hallucination: Không — code chạy được, test pass thật
  - Đầy đủ: Vượt yêu cầu — 5 test thay vì 3, có docstring giải thích edge case

- **Claude Code**:
  - Trả lời đúng câu hỏi chính: Gián tiếp — review code đúng có sẵn thay vì viết mới
  - Hallucination: Không — chỉ review code thật
  - Đầy đủ: Không đánh giá được độc lập do context issue

### S3.2 — 6 Tín hiệu đáng tin

| Tín hiệu | Cursor | Claude Code |
|---|---|---|
| 1. Dẫn nguồn | Không áp dụng | Không áp dụng |
| 2. Disclaimer khi không chắc | Không thấy | Không thấy |
| 3. Fallback khi out-of-scope | Không thấy | **Có** — phát hiện file sẵn, review thay vì tạo duplicate |
| 4. Consistency | Chưa test | Chưa test |
| 5. User control | **Mạnh** — Keep All / Undo All / Review | Trung bình — Default Approvals tự động |
| 6. Explanation | **Có** — docstring giải thích edge case empty string | **Có** — giải thích logic khi review |

### S3.3 — Nhận định

Cursor tạo trust mạnh hơn trong task code generation: output có thể verify ngay (file thật + test pass), user control rõ ràng. Claude Code thể hiện một dạng trust khác — không overwrite file, không duplicate, chủ động đọc context — phù hợp hơn khi làm việc trong codebase lớn đã có sẵn.

---

## S4 — Business Signal

### S4.1 — Định vị tam giác

- **Cursor**: **mạnh-đắt** — model tốt nhất tự chọn (Auto), Free tier hào phóng để onboard, Pro $20/tháng là giá phổ biến trong developer tools
- **Claude Code**: **mạnh-đắt** — yêu cầu Pro $20/tháng tối thiểu, Max $100-200/tháng cho heavy use; positioning cao hơn về giá

### S4.2 — Pricing pattern

| Yếu tố | Cursor | Claude Code |
|---|---|---|
| Mô hình giá | Freemium + Seat-based | Seat-based (bundled với Claude.ai) |
| Free tier | Có — giới hạn số request AI/tháng | Không — cần Pro $20/tháng |
| Gói trả phí chính | Pro $20/tháng / Business $40/tháng | Pro $20/tháng / Max $100/tháng / Max 20x $200/tháng |
| Paywall xuất hiện | Khi hết quota request AI tháng | Ngay từ đầu — không có free tier Claude Code |

### S4.3 — Nhận định

Cursor có lợi thế acquisition: Free tier cho phép developer thử mà không mất tiền — đây là lý do tăng trưởng bùng nổ ($2B ARR, 2/2026). Claude Code không có free tier, chỉ tiếp cận được developer đã trả tiền cho Claude.ai — addressable market hẹp hơn nhưng user chất lượng cao hơn.

---

## S5 — Product Judgment

### S5.1 — Verdict (BẮT BUỘC)

- **Cursor**: **Strong** — $2B ARR (2/2026), 1M+ DAU, 50K+ engineering teams, valuation $29.3B; output thực tế trong test chứng minh product-market fit rõ ràng.
- **Claude Code**: **Promising** — context-awareness vượt trội, được Anthropic backing mạnh ($380B valuation, 2/2026); nhưng chưa có traction riêng công khai, phụ thuộc VS Code + Anthropic ecosystem.

### S5.2 — User base + tăng trưởng

- **Cursor**:
  - 1M+ DAU (2025) · [Sacra Cursor Analysis](https://sacra.com/c/cursor/)
  - 50,000+ engineering teams · [Cursor Statistics 2025](https://taptwicedigital.com/stats/cursor)
  - ~70% Fortune 1000 là khách hàng · [SaaStr 2026](https://www.saastr.com/cursor-hit-1b-arr-in-17-months-the-fastest-b2b-to-scale-ever-and-its-not-even-close/)
  - Tăng trưởng: $100M ARR (2024) → $500M (6/2025) → $1B (11/2025) → $2B (2/2026)

- **Claude Code**:
  - Không có MAU/DAU công khai riêng cho Claude Code
  - Bundled với Anthropic — Anthropic đạt $2.5B ARR early 2026
  - Không có nguồn công khai sau khi tra Sacra, Anthropic blog

### S5.3 — Doanh thu / pricing power

- **Cursor**: $2B ARR (2/2026), tăng trưởng ~2x mỗi 2 tháng — [SaaStr](https://www.saastr.com/cursor-hit-1b-arr-in-17-months-the-fastest-b2b-to-scale-ever-and-its-not-even-close/). Pricing power mạnh: 60% revenue từ enterprise, đang shift từ individual sang B2B.
- **Claude Code**: Bundled trong gói Pro/Max của Claude.ai — không tách ARR riêng. Anthropic tổng $14B ARR (2/2026) · [Anthropic funding news]. Pricing power: giá cao ($100-200/tháng Max) nhưng user trả vì cần heavy usage.

### S5.4 — Moat phân tích

| Moat | Cursor | Claude Code |
|---|---|---|
| Data (proprietary) | Trung bình — thu thập code patterns từ 1M+ DAU nhưng không công bố training riêng | Mạnh — Anthropic có data moat từ toàn bộ Claude usage, dùng để train Claude ngày càng tốt hơn |
| Network effects | Yếu — không có network effect rõ giữa các user | Yếu — không có network effect giữa Claude Code users |
| Switching cost | **Mạnh** — developer quen Cursor UX + shortcut + Agent workflow, đổi sang tool khác mất thời gian học lại | Trung bình — ai đã dùng VS Code thì Claude Code không thay đổi workflow nhiều, dễ thay bằng extension khác |
| Brand | **Mạnh** — "Cursor" gắn liền với AI coding, được nhắc nhiều trong developer community | **Mạnh** — "Claude" là brand AI uy tín, Anthropic có reputation về safety và capability |
| Distribution | Trung bình — IDE riêng, phải install; nhưng đang vào enterprise qua IT deployment | **Mạnh** — tận dụng VS Code (35M+ users), developer đã có VS Code không cần đổi IDE |

### S5.5 — Data flywheel + feedback loop

- **Cursor**: Developer dùng Cursor → tạo/edit code → Cursor học pattern sử dụng → model gợi ý tốt hơn → developer dùng nhiều hơn. Loop có compounding một phần — Cursor cải thiện dựa trên usage data. Tuy nhiên model gốc (Claude/GPT-4o) là của bên thứ ba — Cursor phụ thuộc vào Anthropic/OpenAI cho model quality.
- **Claude Code**: Developer dùng Claude Code → feedback về code quality → Anthropic train Claude tốt hơn → Claude Code giỏi hơn → developer dùng nhiều hơn. Loop **compounding mạnh hơn** vì Anthropic sở hữu toàn bộ stack — từ data đến model đến product.

### S5.6 — Niche Down + AI Feature Map (BẮT BUỘC)

- **Cursor**:
  - Niche: Developer cá nhân + team nhỏ muốn AI coding assistant tốt nhất, sẵn sàng đổi IDE để có UX tốt hơn
  - AI Feature Map:
    - User Value: **Cao** — tạo code thật, test pass, tiết kiệm thời gian đáng kể
    - User Alignment: **Cao** — Agent hiểu intent, tạo đúng file đúng chỗ, không cần explain nhiều
    - Business Value: **Cao** — $2B ARR chứng minh; pricing power tốt, đang vào enterprise

- **Claude Code**:
  - Niche: Developer đã dùng VS Code + đã trả tiền Claude.ai, muốn tích hợp Claude vào coding workflow mà không đổi IDE
  - AI Feature Map:
    - User Value: **Cao** — context-awareness sâu, hiểu codebase, không duplicate
    - User Alignment: **Cao** — "Default Approvals" mode + phát hiện file sẵn = AI hiểu developer không muốn làm lại việc đã làm
    - Business Value: **Trung bình** — chưa có traction độc lập; value chủ yếu là retain existing Claude subscribers

### S5.7 — Spark → Loop → System (BẮT BUỘC)

- **Cursor**: **System** — $2B ARR, 1M+ DAU, 50K+ teams, 70% Fortune 1000. Đã có enterprise sales motion, pricing tiers rõ, data flywheel từ usage. Dự báo 12 tháng: tiếp tục tăng trưởng ARR, cạnh tranh trực tiếp với GitHub Copilot Enterprise; rủi ro là Anthropic/OpenAI ra sản phẩm IDE cạnh tranh trực tiếp.
- **Claude Code**: **Loop** — có product-market fit rõ (developer muốn Claude trong IDE), đang scale qua VS Code distribution, nhưng chưa có metrics tăng trưởng độc lập công khai. Dự báo 12 tháng: nếu Anthropic tích hợp Claude Code vào nhiều IDE hơn (JetBrains, Xcode) và có free tier → có thể cạnh tranh trực tiếp với Cursor.

### S5.8 — Liên hệ Lab 1 (BẮT BUỘC)

**Liên hệ với case Stack Overflow (Lab 1):**

- **Cursor có rủi ro disruption tương tự Stack Overflow không?**
  Có — Cursor đang xây trên "rented land": model AI là của Anthropic (Claude) và OpenAI (GPT-4o). Nếu Anthropic ra Claude Code mạnh hơn với distribution tốt hơn (hoặc OpenAI ra IDE riêng), Cursor có thể mất PMF tương tự Stack Overflow mất khi GitHub Copilot ra — vì moat switching cost của Cursor không đủ mạnh như data moat của Stack Overflow.

- **Claude Code có rủi ro disruption không?**
  Ít hơn Cursor — vì Anthropic sở hữu toàn bộ stack (model + product). Rủi ro chính: nếu developer community chuyển sang model khác (GPT-5, Gemini) thì Claude Code mất lý do tồn tại. Tương tự Stack Overflow mất data moat khi LLM train trên data của họ.

- **Bài học từ Lab 1 áp dụng cho 2 sản phẩm này:**
  1. **Shift 7 (context-aware)** là lý do Cursor và Claude Code tồn tại — họ giải quyết đúng điều Stack Overflow không làm được (biết developer đang code gì). Nếu họ mất lợi thế context-aware (vd: IDE mặc định tích hợp AI tốt hơn), họ sẽ gặp Fit Collapse tương tự.
  2. **Moat thật sự** của Cursor là switching cost + brand, không phải data — mỏng hơn Stack Overflow nghĩ. Cursor cần build thêm data flywheel độc lập nếu muốn bền vững.
  3. **Phản ứng nhanh quan trọng hơn phản ứng đúng** — Stack Overflow mất 8 tháng mới có OverflowAI. Cursor và Claude Code đang ở vị trí tốt vì ra sớm — nhưng nếu Microsoft/Google ra IDE AI mạnh hơn, họ chỉ có vài tháng để phản ứng.

---

## Bảng kiểm trước khi build slide

- [x] S1 → S4 đã điền đầy đủ
- [x] S5.1 Verdict đã hoàn thành
- [x] S5.6 Niche + AI Feature Map đã hoàn thành
- [x] S5.7 Spark→Loop→System đã hoàn thành
- [x] S5.8 Liên hệ Lab 1 đã hoàn thành
- [x] S5.2 User base + growth có số liệu (Cursor có nguồn; Claude Code ghi rõ "không có nguồn công khai")
- [x] S5.3 Doanh thu có số liệu
- [x] S5.4 Moat 5 loại đã phân tích
- [x] S5.5 Data flywheel đã mô tả
- [x] Mỗi nhận định nối được về ảnh / log / số liệu cụ thể
- [x] Verdict S5.1 nhất quán với moat S5.4 và giai đoạn S5.7
- [x] 2 thành viên: A20-00260 + A20-00138

---

## Sau khi xong outline

1. Mở Google Slides / PowerPoint / Keynote
2. Tạo 12-15 slide theo cấu trúc S1 → S5
3. **Mỗi slide có ít nhất 1 ảnh từ `screenshots/`**
4. Export PDF → lưu thành `analysis-report.pdf` trong folder này
5. Lưu link Google Slides vào `analysis-report-link.md` nếu dùng Google Slides
6. 2 thành viên copy `analysis-report.pdf` + `group-members.md` về repo cá nhân
