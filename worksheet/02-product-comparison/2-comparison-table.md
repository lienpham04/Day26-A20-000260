---
artifact: 2 — Bảng so sánh 2 sản phẩm theo 5 mục
bai-tap: 2 — Phân tích 2 sản phẩm AI (nhóm 2 học viên)
phase: Chuyển giao Phase 2 → Phase 3
input: 1-research-notes.md + screenshots/
nop-cuoi: Không — file trung gian
---

# 2 — Bảng so sánh 2 sản phẩm theo 5 mục slide deck

## Phần A — Bảng so sánh 5 mục

| Mục | Cursor (Product A) | Claude Code (Product B) |
|---|---|---|
| **S1 — Product Moment**<br><sup>Entry point + ý định người dùng + surface</sup> | IDE độc lập (fork of VS Code), Agent chat panel mở sẵn bên phải, surface: IDE + Agent chat. Người dùng vào để code với AI ngay trong editor. | VS Code extension, panel "CLAUDE CODE / CHAT" thêm vào VS Code có sẵn, surface: IDE + extension panel. Người dùng vào để dùng Claude làm AI coding agent trong workflow VS Code hiện tại. |
| **S2 — Workflow Evidence**<br><sup>Trước / trong / sau + 3 friction areas</sup> | Mở Cursor → gõ prompt vào Agent chat → Cursor tạo 2 file thật trong project → xem diff → bấm "Keep All". Friction thấp: 0 bước rời IDE, 0 copy-paste. | Mở VS Code + Claude Code panel → gõ prompt → Claude Code đọc project, phát hiện file sẵn, review thay vì tạo mới → đề xuất chạy test. Friction thêm: phải cài extension, có session cũ gây nhiễu context. |
| **S3 — Output & Trust**<br><sup>Chất lượng + 6 tín hiệu đáng tin</sup> | Output thật: 2 file Python hoàn chỉnh, type hints, docstring, 5 unit test (vượt yêu cầu), tất cả pass. Trust cao: có "Keep All/Undo All/Review" để kiểm soát. | Output gián tiếp: review file cũ của Cursor, không tạo độc lập. Trust khó đánh giá vì không thấy output từ đầu — nhưng hành vi phát hiện context là điểm mạnh về trust (không duplicate, không overwrite). |
| **S4 — Business Signal**<br><sup>Giá + giới hạn + Cost-Capability-Speed</sup> | Free (giới hạn request) / Pro $20/tháng / Business $40/tháng. Positioning: mạnh-đắt với Free tier hào phóng. $2B ARR (2/2026), $29.3B valuation. | Pro $20/tháng / Max $100/tháng / Max 20x $200/tháng. Positioning: mạnh-đắt, giá cao hơn ở tier cao. Thuộc Anthropic — không có ARR riêng công khai. |
| **S5 — Product Judgment**<br><sup>Verdict 1 dòng</sup> | **Strong** — tăng trưởng bùng nổ ($2B ARR), UX tốt, output thực tế chứng minh qua test. | **Promising** — context-awareness vượt trội, nhưng chưa có traction độc lập; phụ thuộc vào VS Code và Anthropic ecosystem. |

---

## Phần B — 3 Friction Areas

- **Physical load**: Cursor = 0 bước switching (gõ prompt → file tạo trong IDE luôn). Claude Code = cần cài extension riêng vào VS Code, chuyển focus sang panel phụ.
- **Cognitive burden**: Cursor có placeholder rõ "Plan, Build, / for commands, @ for context" — hint tự nhiên. Claude Code có "Default Approvals" mode phức tạp hơn cho người mới dùng.
- **User workarounds**: Cursor — không cần workaround. Claude Code — cần xóa file cũ nếu muốn thấy output độc lập; session cũ có thể gây nhiễu context.

---

## Phần C — 6 Trust Signals

| Tín hiệu đáng tin | Cursor | Claude Code |
|---|---|---|
| 1. Dẫn nguồn | Không áp dụng (code task) | Không áp dụng (code task) |
| 2. Disclaimer khi không chắc | Không thấy | Không thấy |
| 3. Fallback khi out-of-scope | Không thấy trong test này | **Có** — phát hiện file sẵn, review thay vì tạo duplicate |
| 4. Consistency (chạy 2 lần) | Chưa test | Chưa test |
| 5. User control | **Mạnh** — "Keep All / Undo All / Review" rõ ràng | Trung bình — "Default Approvals" tự động hơn |
| 6. Explanation | **Có** — docstring giải thích edge case (empty string) | **Có** — giải thích logic code khi review |

---

## Phần D — Cost-Capability-Speed

- **Cursor nghiêng về**: **mạnh-đắt** (nhưng Free tier hào phóng) — Pro $20/tháng, dùng model tốt nhất tự động, output chất lượng cao, tạo file thật có test pass.
- **Claude Code nghiêng về**: **mạnh-đắt** — Pro $20/tháng, Max $100/tháng cho heavy use; thế mạnh là context-awareness sâu hơn, nhưng giá cao hơn ở tier cao.

---

## Phần E — Verdict sơ bộ

- **Cursor — verdict sơ bộ**: **Strong**
  - Lý do: Output thực tế, tất cả test pass, UX tối giản, tăng trưởng business xác nhận product-market fit.
- **Claude Code — verdict sơ bộ**: **Promising**
  - Lý do: Context-awareness tốt (không duplicate file), nhưng chưa đánh giá được output độc lập từ test này; phụ thuộc VS Code và Anthropic.
