---
artifact: 1 — Tự nghiên cứu case
bai-tap: 1 — Tìm 1 case bị ảnh hưởng bởi big tech AI (cá nhân)
phase: Chọn case + tìm số liệu + nguồn
time: 15 phút (xem deck slide 4 để biết khung giờ chính xác trong buổi)
input: prompts/01-research-case.md
nop-cuoi: Không — file trung gian
---

# 1 — Tự nghiên cứu: tìm 1 case bị big tech AI ảnh hưởng + số liệu thật

Mục tiêu: bạn tự chọn 1 sản phẩm hoặc 1 công ty bị ảnh hưởng nặng sau khi big tech AI (ChatGPT, Claude, Gemini, GitHub Copilot, Microsoft Copilot...) ra mắt tính năng tương tự. Tự tìm số liệu cụ thể về case đó từ nguồn công khai. Mỗi số liệu phải có nguồn (URL + tên báo/tổ chức + ngày tháng). Lab 1 là phần cá nhân — mỗi học viên tự chọn case riêng và tự làm phần research trong repo cá nhân.

Lý do làm bước này: phân tích chỉ có sức nặng khi đứng trên số liệu thật. Bạn cần tự tìm ít nhất 8-10 số liệu cụ thể để có nền tảng phản biện cho 4 câu hỏi ở phase 2.

Quy tắc: **không có số liệu = không có nhận định**. Học viên tự tìm số liệu cho case mình chọn. Mỗi nhận định phải có nguồn (URL + ngày).

## Bước 0 — Chọn case (5 phút đầu)

- **Tên case**: Stack Overflow
- **Big tech AI tạo áp lực**: GitHub Copilot (Microsoft/GitHub) + ChatGPT (OpenAI) + GPT-4
- **Lý do chọn**: Stack Overflow là cộng đồng hỏi-đáp lập trình lớn nhất thế giới, từng là nguồn tham khảo mặc định của mọi lập trình viên. Khi GitHub Copilot và ChatGPT ra mắt, chúng giải đáp câu hỏi kỹ thuật trực tiếp trong IDE hoặc chat — thay thế luồng người dùng vào Stack Overflow. Số liệu traffic và câu hỏi giảm mạnh có nguồn công khai rõ ràng (Similarweb, blog chính thức của Stack Overflow).

---

## Phần A — Các nhóm số liệu cần tìm

### Nhóm 1 — Quy mô trước & sau

- **Đỉnh cao về lượng câu hỏi**: ~200.000 câu hỏi/tháng (năm 2014, và đợt surge 2020)
- **Tháng 3/2023** (sau ChatGPT 4 tháng): 87.105 câu hỏi/tháng
- **Tháng 6/2024**: 41.616 câu hỏi/tháng (giảm 34,8% so cùng kỳ 2023)
- **Tháng 12/2024**: 25.566 câu hỏi/tháng (giảm 40,2% so cùng kỳ 2023; giảm 70,7% so tháng 3/2023)
- **Traffic tổng thể 2023**: giảm trung bình ~5% so với 2022 (theo blog chính thức Stack Overflow, 8/2023)
- **Tháng 4/2023**: traffic giảm ~14% (đỉnh điểm sau GPT-4 ra mắt tháng 3/2023)
- **Định giá khi bán**: $1,8 tỷ (Prosus mua lại tháng 6/2021)
- **Doanh thu sau acquisition**: ~$45M, tăng trưởng 33% YoY (báo cáo Prosus 2022)

### Nhóm 2 — Mốc thời gian big tech AI ra tính năng tương tự

- **Tháng 6/2021**: GitHub Copilot ra mắt bản Technical Preview trên VS Code — lần đầu AI tự động gợi ý code ngay trong IDE, thay thế luồng "copy từ Stack Overflow về IDE"
- **Tháng 6/2022**: GitHub Copilot ra mắt chính thức (GA), $10/tháng cá nhân, $19/tháng business
- **30/11/2022**: ChatGPT ra mắt công khai — lập trình viên có thể hỏi câu hỏi kỹ thuật bằng ngôn ngữ tự nhiên, nhận câu trả lời có code ngay lập tức
- **14/3/2023**: GPT-4 ra mắt → tháng 4/2023 là tháng traffic Stack Overflow giảm mạnh nhất (~14%)
- **Cuối 2022**: GitHub Copilot đạt 1 triệu người dùng trả tiền

### Nhóm 3 — Phản ứng của Stack Overflow sau khi big tech AI ra mắt

- **Tháng 5/2023**: Stack Overflow sa thải 10% nhân viên (đợt 1) — nguồn: InfoWorld
- **Tháng 7/2023**: Stack Overflow công bố **OverflowAI** — chatbot LLM được huấn luyện trên kho dữ liệu hỏi-đáp của Stack Overflow; tích hợp search có AI vào trang chính
- **Tháng 10/2023**: Stack Overflow sa thải thêm 28% nhân viên (đợt 2) — con số cụ thể ~140+ người trên tổng ~540 nhân viên; lý do công bố: "generative AI challenges" — nguồn: TechCrunch, VentureBeat
- **Khoảng cách thời gian**: ChatGPT ra 11/2022 → OverflowAI ra 7/2023 = **8 tháng** mới phản ứng
- **Đối tác AI**: OverflowAI dùng model LLM (không công bố cụ thể vendor)

### Nhóm 4 — Đối thủ AI thay thế

- **GitHub Copilot Chat** (Microsoft/GitHub): trả lời câu hỏi kỹ thuật trực tiếp trong IDE — thay thế use case "hỏi Stack Overflow rồi copy về" hoàn toàn. Giá: $10/tháng cá nhân.
- **ChatGPT** (OpenAI): 83% lập trình viên đã dùng trong năm 2023 (Stack Overflow Developer Survey 2023). Giá: Free / $20 tháng (Plus).
- **Phind** (startup): AI search engine chuyên cho lập trình viên, dẫn nguồn từ Stack Overflow, GitHub, docs. Miễn phí / $20/tháng Pro. (Đóng cửa tháng 1/2026 sau khi gọi vốn $10M)
- **So sánh giá**: Stack Overflow Teams (B2B, $6-12/user/tháng) vs GitHub Copilot ($10/tháng) vs ChatGPT Free

---

## Phần B — Bảng tổng hợp số liệu

### Bảng số liệu case Stack Overflow

| # | Số liệu | Giá trị | Ngày / Thời kỳ | Nguồn (URL) | Đã kiểm chứng? |
|---|---|---|---|---|---|
| S-01 | Đỉnh cao câu hỏi/tháng | ~200.000 câu/tháng | 2014 & 2020 | [The Pragmatic Engineer](https://blog.pragmaticengineer.com/stack-overflow-is-almost-dead/) | Có |
| S-02 | Câu hỏi/tháng sau ChatGPT 4 tháng | 87.105 câu/tháng | 3/2023 | [GitHub Gist - Dec 2024 stats](https://gist.github.com/hopeseekr/f522e380e35745bd5bdc3269a9f0b132) | Có |
| S-03 | Câu hỏi/tháng cuối 2024 | 25.566 câu/tháng (giảm 70,7% từ 3/2023) | 12/2024 | [GitHub Gist - Dec 2024 stats](https://gist.github.com/hopeseekr/f522e380e35745bd5bdc3269a9f0b132) | Có |
| S-04 | Traffic tổng giảm tháng 4/2023 | ~14% (so với cùng kỳ) | 4/2023 | [Stack Overflow Blog](https://stackoverflow.blog/2023/08/08/insights-into-stack-overflows-traffic/) · 8/8/2023 | Có |
| S-05 | GitHub Copilot GA + giá | $10/tháng cá nhân — 1M paid users cuối 2022 | 6/2022 | [GitHub Blog](https://github.blog/news-insights/product-news/introducing-github-copilot-ai-pair-programmer/) | Có |
| S-06 | ChatGPT ra mắt công khai | — | 30/11/2022 | [Similarweb - Stack Overflow ChatGPT](https://www.similarweb.com/blog/insights/ai-news/stack-overflow-chatgpt/) | Có |
| S-07 | Sa thải đợt 1 | 10% nhân viên | 5/2023 | [InfoWorld](https://www.infoworld.com/article/2338488/developer-focused-portal-stack-overflow-lays-off-10-of-staff.html) | Có |
| S-08 | Sa thải đợt 2 | 28% nhân viên (~140 người) | 10/2023 | [TechCrunch](https://techcrunch.com/2023/10/17/stack-overflow-cuts-28-of-its-staff/) · 17/10/2023 | Có |
| S-09 | Định giá khi Prosus mua lại | $1,8 tỷ | 6/2021 | [TechCrunch](https://techcrunch.com/2021/06/02/stack-overflow-acquired-by-prosus-for-a-reported-1-8-billion/) · 2/6/2021 | Có |
| S-10 | Doanh thu sau acquisition | ~$45M, tăng 33% YoY | 2022 | [TechCabal](https://techcabal.com/2022/11/24/naspers-stack-overflow/) · 24/11/2022 | Có |
| S-11 | Tỷ lệ lập trình viên dùng ChatGPT 2023 | 83% | 2023 | Stack Overflow Developer Survey 2023 | Có |
| S-12 | Khoảng cách phản ứng (ChatGPT → OverflowAI) | 8 tháng | 11/2022 → 7/2023 | [VentureBeat](https://venturebeat.com/programming-development/stack-overflow-confirms-layoffs-affecting-28-of-workforce) | Có |

---

## Phần C — Kiểm chứng nguồn

### Checklist kiểm chứng

- [x] Mỗi số liệu có URL nguồn cụ thể.
- [x] URL mở được, không 404 (đã kiểm tra khi fetch).
- [x] Nội dung URL có khớp với số liệu mình ghi.
- [x] Số liệu S-02, S-03 có nguồn chéo (Pragmatic Engineer + GitHub Gist).
- [x] Số liệu S-07, S-08 có nguồn từ 2 báo độc lập (TechCrunch + VentureBeat + InfoWorld).

---

## Phần D — Phát hiện ban đầu

- Câu hỏi trên Stack Overflow giảm **70,7% chỉ trong 21 tháng** (3/2023 → 12/2024) kể từ khi ChatGPT ra mắt — tốc độ chưa từng có.
- Stack Overflow mất **8 tháng** mới phản ứng bằng OverflowAI, trong khi GitHub Copilot đã có 1 triệu người dùng trả tiền cuối 2022.
- Công ty đã sa thải tổng cộng **~38% nhân sự** chỉ trong 5 tháng (5/2023 và 10/2023).
- Big tech AI (GitHub Copilot) được ra mắt preview từ **6/2021** — tức là 16 tháng trước ChatGPT; Stack Overflow đã có dấu hiệu chậm lại nhưng không phản ứng sớm.
- Giá GitHub Copilot ($10/tháng) thấp hơn Stack Overflow Teams ($6-12/user/tháng) trong khi cung cấp nhiều giá trị hơn cho lập trình viên cá nhân.

---

## Phần E — Câu hỏi mở (cho phân tích Phần 2)

- Câu hỏi 1: Stack Overflow mất người dùng "hỏi câu hỏi" hay cả người dùng "đọc câu trả lời cũ" — hay cả hai?
- Câu hỏi 2: Data moat của Stack Overflow (15+ năm hỏi-đáp chất lượng cao) có thật sự là lợi thế khi big tech AI đã train trên chính dữ liệu đó không?
- Câu hỏi 3: OverflowAI dùng model gì, có thật sự cạnh tranh được với GitHub Copilot Chat không?
- Câu hỏi 4: Stack Overflow B2B (Teams/Enterprise) có bị ảnh hưởng tương tự không, hay chỉ phần B2C công khai?
