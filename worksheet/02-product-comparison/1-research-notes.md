---
artifact: 1 — Ghi chú nghiên cứu khi test 2 sản phẩm AI
bai-tap: 2 — Phân tích 2 sản phẩm AI (nhóm 2 học viên)
phase: Phase 2 — Thử nghiệm + chụp ảnh + research (20 phút)
input: group-members.md
nop-cuoi: Không — file trung gian
---

# 1 — Ghi chú nghiên cứu khi test 2 sản phẩm AI

## Phần A — Setup chung

- **Nhiệm vụ chung**: Viết hàm Python kiểm tra chuỗi palindrome, bỏ qua hoa/thường, khoảng trắng và ký tự đặc biệt, kèm ≥ 3 unit test.
- **Câu prompt chính xác**: "Write a Python function that checks if a string is a palindrome. The function should ignore case, spaces, and special characters. Include at least 3 unit tests."
- **Loại tài khoản dùng**:
  - Sản phẩm A (Cursor): Free tier, mode Agent / Auto
  - Sản phẩm B (Claude Code): Pro plan ($20/month), mode Agent / Auto / Default Approvals
- **Thời gian test**: 2026-05-14 — cùng project Day26-Track01-AI-Product-Strategy

---

## Phần B — Log Sản phẩm A: Cursor

**Tên sản phẩm A**: Cursor
**URL**: https://www.cursor.com
**Model dưới mui xe**: Auto (Cursor tự chọn model — thường là claude-3.5-sonnet hoặc GPT-4o)

### B.1 — Entry point + lần chạm đầu

- Trang đầu hiển thị: Cursor IDE với project file tree bên trái, panel Agent chat bên phải mở sẵn ("New Agent"), placeholder gợi ý "Plan, Build, / for commands, @ for context"
- Có hint sẵn: Có — placeholder hướng dẫn cách dùng lệnh và context
- Cần đăng nhập: Đã đăng nhập sẵn (không thấy paywall trong session này)
- Ảnh đã chụp: `screenshots/product-A-1-entry.png`

### B.2 — Khi gõ prompt + nhận output

- Thời gian phản hồi: Không đo được từ ảnh tĩnh
- Hiển thị streaming: Có — output xuất hiện dần, thấy "Try Plan Mode ⌘ Tab" hint trong lúc xử lý
- Output: Tạo **2 file mới** trong project — `palindrome.py` và `test_palindrome.py`
  - `palindrome.py`: hàm `is_palindrome(text: str) -> bool` với type hints + docstring giải thích edge case (empty string là palindrome)
  - Logic: `normalized = "".join(c.lower() for c in text if c.isalnum())` → `return normalized == normalized[::-1]`
  - `test_palindrome.py`: **5 unit test** (vượt yêu cầu 3): test_classic_phrase_and_spaces, test_not_palindrome, test_case_and_symbols_ignored, test_empty_string_is_palindrome, test_only_non_alphanumeric
  - Tất cả test đều pass (python3 -m unittest xác nhận ngay)
- Output dẫn nguồn: Không (code generation task — không cần nguồn)
- Disclaimer: Không có
- Ảnh đã chụp: `screenshots/product-A-2-input.png` + `screenshots/product-A-3-output.png`

### B.3 — Phản hồi sau khi nhận output

- Nút "Undo All" / "Keep All" / "Review": **Có** — user kiểm soát toàn bộ thay đổi trước khi apply
- Nút copy / export: Không thấy riêng — file được tạo trực tiếp trong project
- Gợi ý câu hỏi tiếp theo: Không (Agent mode — chờ lệnh tiếp theo)
- Lưu lịch sử: Có — session Agent lưu trong Cursor
- Feedback (thumb up/down): Không thấy

### B.4 — Quan sát nổi (3 quan sát)

1. **Cursor tạo file trực tiếp vào project, không chỉ paste code vào chat** — output là file thật, có thể chạy ngay. Tham chiếu: `product-A-3-output.png` (thấy `palindrome.py` và `test_palindrome.py` xuất hiện trong file tree bên trái)
2. **5 test thay vì 3 — Cursor tự mở rộng yêu cầu** — test thêm edge case (empty string, only-symbols string) mà prompt không yêu cầu. Tham chiếu: `product-A-3-output.png` (danh sách 5 test case)
3. **"Keep All / Undo All / Review" — user có full control trước khi apply** — Cursor không tự động ghi file mà chờ xác nhận. Tham chiếu: `product-A-3-output.png` (3 nút ở góc dưới phải)

---

## Phần C — Log Sản phẩm B: Claude Code

**Tên sản phẩm B**: Claude Code (VS Code extension)
**URL**: https://www.anthropic.com/claude-code
**Model dưới mui xe**: Claude (Anthropic) — version cụ thể không hiển thị trong ảnh

### C.1 — Entry point + lần chạm đầu

- Trang đầu hiển thị: VS Code với Claude Code extension panel bên phải, header "CLAUDE CODE / CHAT", mục "SESSIONS" hiển thị session cũ "Read Day26 AI Product Strategy folder — 5 hrs ago"
- Hint sẵn: Có — "Try the Plan agent to research and plan before implementing changes." ở cuối panel
- Cần đăng nhập: Đã đăng nhập sẵn (Pro plan active, "Default Approvals" hiển thị ở bottom)
- Ảnh đã chụp: `screenshots/product-B-1-entry.png`

### C.2 — Khi gõ prompt + nhận output

- Thời gian phản hồi: Không đo được từ ảnh tĩnh
- Hiển thị: Output xuất hiện trong panel Claude Code
- Output: **Không tạo file mới** — Claude Code phát hiện `palindrome.py` và `test_palindrome.py` đã tồn tại (do Cursor tạo trước đó), tự động **review thay vì viết lại**
  - Title output: "PALINDROME CHECKER FUNCTION WITH UNIT TESTS"
  - Hành động: "Reviewing existing palindrome implementation and tests" → "Reviewed test_palindrome.py and palindrome.py"
  - Hiển thị lại code và test từ file hiện có
  - Đề xuất: "Run with: python test_palindrome.py"
- Output dẫn nguồn: Không (code task)
- Disclaimer: Không có
- Ảnh đã chụp: `screenshots/product-B-2-input.png` + `screenshots/product-B-3-output.png`

### C.3 — Phản hồi sau khi nhận output

- Nút regenerate / thử lại: Có — "Repair min (Preview)" button ở dưới
- Nút copy / export: Không thấy riêng
- Gợi ý câu hỏi tiếp theo: Không
- Lưu lịch sử: Có — Sessions panel hiển thị session cũ
- Feedback: Không thấy

### C.4 — Quan sát nổi (3 quan sát)

1. **Claude Code đọc context project trước khi làm** — thay vì tạo file mới, nó scan project, thấy file đã có và review thay vì duplicate. Đây là hành vi context-aware rõ ràng. Tham chiếu: `product-B-3-output.png` ("Reviewing existing palindrome implementation and tests")
2. **"Default Approvals" mode** — Claude Code đang ở chế độ tự động approve thay đổi, không hỏi từng bước. Tham chiếu: `product-B-2-input.png` (bottom bar)
3. **Session history rõ ràng hơn Cursor** — panel Sessions hiển thị các session cũ với tên và thời gian, dễ quay lại context trước. Tham chiếu: `product-B-1-entry.png`

---

## Phần D — First impressions

1. **Sản phẩm nào "cảm giác" dễ dùng hơn lần đầu?**
   - Cursor dễ hơn vì interface sạch, Agent chat mở ngay, không cần cài thêm vào IDE có sẵn. Claude Code yêu cầu VS Code + cài extension riêng.

2. **Sản phẩm nào "cảm giác" cho output đáng tin hơn?**
   - Cursor đáng tin hơn ở task này vì tạo file thật, chạy test thật, xác nhận pass — có bằng chứng rõ ràng. Claude Code review file cũ nên không thấy output độc lập.

3. **Câu hỏi nhóm chưa trả lời được:**
   - Nếu test Claude Code trong project sạch (không có file sẵn), output có tốt bằng Cursor không?
   - Cursor dùng model gì trong chế độ Auto — ảnh hưởng thế nào đến chất lượng code?
