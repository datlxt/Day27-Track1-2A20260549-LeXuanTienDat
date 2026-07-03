# Thực hành 2: Pitch kết luận trước + RACI Matrix

## 1. Ý tưởng được chọn

Ý tưởng được chọn là StudyMate AI: trợ lý ôn thi cá nhân hóa cho môn Lập trình Python. Người học tải đề hoặc tài liệu lên, hệ thống dùng AI để bóc câu hỏi, xác định chủ đề, chẩn đoán điểm yếu và tạo lộ trình ôn tập theo mức độ nắm vững của từng chủ đề.

Mục tiêu của pitch là thuyết phục stakeholder chính rằng nhóm nên tập trung MVP vào môn Python trước, thay vì mở rộng đa môn ngay từ đầu.

## 2. Pitch theo cấu trúc kết luận trước

### Kết luận

StudyMate AI nên tập trung MVP vào môn Lập trình Python trước, vì đây là phạm vi đủ hẹp để làm tốt, đo được chất lượng và chứng minh giá trị rõ ràng cho sinh viên trước kỳ thi.

### Lý do

Sinh viên học Python thường không biết chính xác mình yếu phần nào. Khi gần thi, nhiều bạn ôn lại toàn bộ giáo trình, học dàn trải và mất thời gian vào phần đã biết, trong khi vẫn bỏ sót phần then chốt như kiểu dữ liệu, vòng lặp, hàm, xử lý lỗi hoặc lập trình hướng đối tượng.

StudyMate AI giải quyết vấn đề này bằng cách cho người học tải đề Python lên, làm bài chẩn đoán, sau đó hệ thống chỉ ra điểm yếu theo từng chủ đề và tạo lộ trình ôn tập ưu tiên phần yếu trước. Như vậy, sản phẩm không chỉ là một chatbot trả lời câu hỏi, mà là một luồng học có đo lường: đề thật -> chẩn đoán -> bản đồ điểm yếu -> lộ trình -> luyện tập -> kiểm tra đầu ra.

### Số liệu / bằng chứng

Nhóm đã đo thử trên một đề Python thật gồm 30 câu.

- Hệ thống bóc được 30/30 câu trong đề.
- 30/30 câu đạt hợp lệ hình thức: đủ lựa chọn, không thiếu đáp án, answer_index hợp lệ.
- AI giám khảo chấp nhận 29/30 đáp án.
- Luồng import đề thật có 35/35 LLM calls thành công.
- Chi phí xử lý một đề 30 câu bằng gpt-4o-mini dưới 0.5 cent cho bước import/bóc đề.
- Một phiên học bình thường ước tính khoảng 0.02-0.03 USD nếu dùng gpt-4o-mini.

Các số liệu này cho thấy hướng làm theo đề Python thật có thể đo được và đủ rẻ để thử nghiệm với nhiều sinh viên.

### Phản biện thường gặp và cách trả lời

Phản biện 1: AI có thể xác định sai đáp án hoặc sinh câu sai.

Trả lời: Nhóm không để AI chạy không kiểm soát. Hệ thống có bước xác nhận đề đã bóc, validate hình thức câu hỏi, AI giám khảo kiểm tra đáp án, nhãn nguồn đáp án và khả năng sửa/xóa câu trước khi làm bài chẩn đoán. Ngoài ra, nhóm sẽ tiếp tục mở rộng golden dataset bằng nhiều đề Python thật để đo chất lượng chính xác hơn.

Phản biện 2: Nếu chỉ làm Python thì thị trường có hẹp không?

Trả lời: Python là phạm vi MVP để chứng minh sản phẩm. Nếu làm tốt một môn cụ thể trước, nhóm có thể đo được chất lượng, giảm rủi ro AI sinh sai và có demo rõ ràng. Sau khi luồng học ổn định, roadmap tiếp theo là mở rộng sang nhiều môn khác.

Phản biện 3: Chi phí AI có thể tăng khi nhiều người dùng.

Trả lời: Chi phí phụ thuộc số phiên học và số lần gọi AI. Với gpt-4o-mini, chi phí hiện thấp cho một phiên học bình thường. Về sau có thể kiểm soát bằng dashboard admin, giới hạn token/chi phí, cache kết quả và ưu tiên model rẻ cho các tác vụ lặp lại.

## 3. RACI Matrix cho dự án StudyMate AI

Ký hiệu:

- R = Responsible: người trực tiếp làm việc.
- A = Accountable: người chịu trách nhiệm cuối cùng và phê duyệt. Mỗi hàng chỉ có một A.
- C = Consulted: người cần được hỏi ý kiến trước khi quyết định.
- I = Informed: người cần được cập nhật sau khi quyết định hoặc hoàn thành.

| Công việc | Product/PM | Frontend | Backend/AI | QA/Eval | Mentor/Giảng viên | Sinh viên dùng thử |
|---|---|---|---|---|---|---|
| Chốt phạm vi MVP môn Python | A/R | C | C | C | C | I |
| Thiết kế luồng học chính | A | R | C | C | C | I |
| Xây màn upload, chẩn đoán, lộ trình, luyện tập | C | A/R | C | C | I | I |
| Bóc đề và xác định đáp án bằng AI | C | I | A/R | C | C | I |
| Xây guardrails cho câu hỏi, đáp án và lỗi LLM | C | C | A/R | C | C | I |
| Đo evaluation metrics và cost report | C | I | R | A | C | I |
| Test bằng đề Python thật và golden dataset | C | C | R | A | C | I |
| Chuẩn bị demo và pitch deck | A/R | C | C | C | C | I |
| Thu feedback từ sinh viên/giảng viên | A | C | C | R | C | R |
| Quyết định roadmap sau MVP | A/R | C | C | C | C | I |

## 4. Giải thích một số dòng RACI quan trọng

### Chốt phạm vi MVP môn Python

Product/PM là A/R vì đây là quyết định về hướng sản phẩm và phạm vi demo. Frontend, Backend/AI, QA/Eval và Mentor được Consulted để đảm bảo phạm vi vừa có giá trị, vừa khả thi trong thời gian ngắn.

### Bóc đề và xác định đáp án bằng AI

Backend/AI là A/R vì đây là phần lõi kỹ thuật của sản phẩm. Mentor/Giảng viên là Consulted vì cần góp ý về tính đúng của câu hỏi, đáp án và chủ đề Python.

### Đo evaluation metrics và cost report

QA/Eval là A vì phần này cần tính độc lập và có số liệu rõ ràng. Backend/AI là R vì token, latency, LLM calls và judge result đến từ hệ thống kỹ thuật.

### Chuẩn bị demo và pitch deck

Product/PM là A/R vì pitch cần kể được câu chuyện sản phẩm: pain point, giải pháp, số liệu, demo và roadmap. Các role khác là Consulted để đảm bảo nội dung pitch đúng với phần đã làm.

## 5. Kết luận

Pitch chính của nhóm là: StudyMate AI nên thắng ở một phạm vi hẹp trước, cụ thể là ôn thi Python bằng đề thật. Cách này giúp nhóm có số liệu đo được, demo rõ ràng và giảm rủi ro AI trả lời sai. RACI Matrix giúp chia rõ ai làm, ai quyết định, ai cần góp ý và ai chỉ cần được cập nhật, tránh tình trạng nhiều người cùng chịu trách nhiệm nhưng không ai chịu trách nhiệm cuối cùng.
