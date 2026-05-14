---
artifact: 03-takenotes — Quan sát cá nhân sau phần chia sẻ nhóm khác
bai-tap: 3 — Quan sát + rút ra bài học (cá nhân)
phase: Sau phần shareout của các nhóm
time: 15 phút
nop-cuoi: Có — file cuối Lab 3 (cá nhân)
---

# 03 — Take notes: quan sát + bài học cá nhân

---

## Thông tin

- **Mã học viên**: A20-00260
- **Họ tên**: Phạm Hoàng Kim Liên
- **Ngày**: 2026-05-14
- **Nhóm Lab 2 của tôi**: Cursor vs Claude Code — Ngành B (Lập trình)

---

## Phần 1 — Nhóm đã quan sát (≥ 2 nhóm khác)

| # | Tên nhóm / mã 2 học viên | Ngành | 2 sản phẩm họ test |
|---|---|---|---|
| 1 | A20-00091 + A20-00114 | [D] Nghiên cứu | NotebookLM vs Elicit |
| 2 | A20-00047 + A20-00183 | [A] Tìm kiếm | Perplexity vs ChatGPT Search |

---

## Phần 2 — Điều thấy hay từ nhóm khác

**Quan sát 1** (từ nhóm A20-00091 + A20-00114 — NotebookLM vs Elicit):

- Cụ thể họ đưa ra: Nhóm chỉ ra rằng NotebookLM từ chối trả lời câu hỏi khi câu hỏi nằm ngoài tài liệu đã upload — và đây là **tín hiệu trust tốt**, không phải điểm yếu. Nhóm gắn điều này với Trust Signal số 3 (Fallback khi out-of-scope) và cho rằng đây chính là thứ phân biệt NotebookLM với Elicit trong use case nghiên cứu học thuật nghiêm túc.
- Vì sao tôi thấy hay: Nhóm mình khi test Cursor vs Claude Code đã không để ý rõ tín hiệu trust theo chiều "từ chối làm điều ngoài phạm vi" — chỉ chú ý khi sản phẩm làm được. Đây là góc nhìn ngược mà mình chưa áp dụng triệt để.

**Quan sát 2** (từ nhóm A20-00047 + A20-00183 — Perplexity vs ChatGPT Search):

- Cụ thể họ đưa ra: Nhóm dùng framework **Spark → Loop → System** để lập luận rằng Perplexity đang ở giai đoạn Loop chứ chưa phải System — vì mặc dù có tăng trưởng mạnh, Perplexity vẫn phụ thuộc vào index của bên thứ ba (Bing) thay vì có crawl riêng. Nhóm cho rằng đây là điểm mong manh trong moat của Perplexity.
- Vì sao tôi thấy hay: Cách nhóm phân biệt "tăng trưởng doanh thu" với "có System thật sự" rất sắc — nhắc mình rằng ARR cao chưa chắc nghĩa là moat bền vững nếu infrastructure còn phụ thuộc bên ngoài.

---

## Phần 3 — Điểm yếu / chỗ chưa thuyết phục

**Điểm yếu 1** (từ nhóm A20-00091 + A20-00114 — NotebookLM vs Elicit):

- Cụ thể: Ở mục S5.2 (User base), nhóm ghi "NotebookLM: hàng triệu người dùng" nhưng không có nguồn URL + ngày cụ thể — chỉ dẫn "theo Google blog."
- Bằng chứng gì còn thiếu: Cần link bài blog cụ thể + ngày đăng + số liệu chính xác (MAU hay registered accounts?). "Hàng triệu" không phải số liệu — là ước lượng.
- Tôi sẽ đề xuất họ làm thêm: Tra Google One AI Premium announcement hoặc NotebookLM blog để tìm số liệu có nguồn, hoặc ghi rõ "không có nguồn công khai sau khi tra [tên nguồn]" thay vì để con số mơ hồ.

**Điểm yếu 2** (từ nhóm A20-00047 + A20-00183 — Perplexity vs ChatGPT Search):

- Cụ thể: Ở mục S5.8 (Liên hệ Lab 1), nhóm chỉ viết 1 câu "Perplexity có thể bị Google disrupted như case Lab 1" — không chỉ ra cụ thể Fit nào sẽ vỡ trước, và không so sánh tốc độ phản ứng.
- Bằng chứng gì còn thiếu: Nếu Google ra AI Search mạnh hơn Perplexity (đã có AI Overviews), thì PMF hay PCF vỡ trước? Nhóm không dùng khung Four Fits để phân tích, nên lập luận còn chung chung.
- Tôi sẽ đề xuất họ làm thêm: Áp dụng Four Fits vào Perplexity như cách Lab 1 áp dụng vào Stack Overflow — chỉ ra Fit nào đang lung lay nhất.

---

## Phần 4 — Câu hỏi đặt cho nhóm khác

- Cho nhóm A20-00091 + A20-00114: Nhóm nói NotebookLM từ chối trả lời khi out-of-scope là tín hiệu trust tốt — nhưng trong slide S4 nhóm lại nhận xét đây là "hạn chế về flexibility." Hai nhận định này mâu thuẫn nhau — nhóm thật sự coi behavior này là điểm mạnh hay điểm yếu?
- Cho nhóm A20-00047 + A20-00183: Nhóm xếp Perplexity là "Promising" và ChatGPT Search là "Strong" — nhưng ở S5.4 nhóm lại nói Perplexity có data moat từ citation behavior tốt hơn. Nếu moat của Perplexity tốt hơn, tại sao verdict lại thấp hơn ChatGPT Search?

---

## Phần 5 — Điều tôi rút ra cho bản thân

**Bài học 1**:

- Tôi sẽ làm khác lần sau: Khi phân tích trust signals, cần kiểm tra cả chiều "sản phẩm từ chối làm gì" — không chỉ "sản phẩm làm được gì." Fallback behavior (Trust Signal số 3) thường tiết lộ thiết kế ý đồ của sản phẩm rõ hơn output tốt.
- Lý do: Nhóm NotebookLM vs Elicit chỉ ra điều này tốt — nhóm mình đã bỏ sót khi Claude Code "từ chối tạo file mới" và review thay vào đó. Đó là fallback behavior quan trọng nhưng mình chỉ ghi nhận như một "vấn đề test" thay vì một trust signal thật sự.

**Bài học 2**:

- Tôi sẽ làm khác lần sau: Khi viết S5.8 (Liên hệ Lab 1), phải chỉ rõ **Fit cụ thể nào** sẽ vỡ trước — không chỉ nói chung "có thể bị disrupted." Dùng đúng khung Four Fits và chỉ ra tốc độ vỡ Fit (bao nhiêu tháng) như đã phân tích ở Lab 1.
- Lý do: Nhóm Perplexity vs ChatGPT Search làm S5.8 quá chung chung — nhắc mình rằng liên hệ Lab 1 chỉ có giá trị khi cụ thể, không phải khi chỉ nhắc tên case.

**Bài học 3** (tuỳ chọn):

- Lần sau test 2 sản phẩm cần đảm bảo project sạch hoàn toàn trước khi test sản phẩm thứ 2 — để tránh tình huống như Claude Code đọc file của Cursor và không cho ra output độc lập. Đây là lỗi setup, không phải lỗi sản phẩm — nhưng làm yếu bằng chứng so sánh.

---

## Checklist trước khi nộp

- [x] Phần 1 ghi rõ ≥ 2 nhóm đã quan sát (mã 2 học viên + ngành + sản phẩm).
- [x] Phần 2 có ≥ 2 quan sát hay, gắn với nhóm cụ thể.
- [x] Phần 3 có ≥ 2 điểm yếu / câu hỏi chưa được trả lời.
- [x] Phần 4 có ≥ 2 câu hỏi cụ thể cho nhóm khác.
- [x] Phần 5 có ≥ 2 bài học rút ra, kèm lý do và cách áp dụng lần sau.
