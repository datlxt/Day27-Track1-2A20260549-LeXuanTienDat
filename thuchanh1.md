# Thực hành 1: Sơ đồ stakeholder + chiến lược cho StudyMate AI

## 1. Plan làm bài

Mục tiêu của bài là xác định những người/nhóm có ảnh hưởng tới dự án StudyMate AI, sau đó chọn ra các stakeholder quan trọng nhất để có chiến lược tiếp cận phù hợp.

Cách làm:

1. Liệt kê các stakeholder liên quan đến sản phẩm: người dùng, người hướng dẫn, đội phát triển, người đánh giá, bên vận hành và bên cung cấp hạ tầng.
2. Xếp stakeholder vào 4 nhóm theo 2 tiêu chí: mức ảnh hưởng tới dự án và mức ủng hộ với sản phẩm.
3. Chọn Top 2 Champion là nhóm/người có ảnh hưởng cao và ủng hộ cao.
4. Chọn Top 2 Blocker là nhóm/người có ảnh hưởng cao nhưng còn lo ngại hoặc có thể cản trở.
5. Viết chiến lược tiếp cận cụ thể cho từng Champion và Blocker.

## 2. Bối cảnh dự án

StudyMate AI là trợ lý ôn thi cá nhân hóa cho môn Lập trình Python. Người học tải đề hoặc tài liệu lên, hệ thống dùng AI để bóc câu hỏi, xác định chủ đề, chẩn đoán điểm yếu, tạo lộ trình ôn tập và luyện đến khi nắm vững từng phần kiến thức.

Pain point chính:

- Sinh viên ôn thi Python thường không biết mình yếu phần nào.
- Ôn dàn trải, học lại cả phần đã biết, trong khi bỏ sót phần quan trọng.
- Đề/tài liệu nhiều định dạng, khó tự tổng hợp thành lộ trình học.
- Giảng viên khó nhìn nhanh lớp đang yếu chủ đề nào nếu không có dữ liệu tổng hợp.

## 3. Sơ đồ stakeholder

### Nhóm 1: Champion - ảnh hưởng cao, ủng hộ cao

Đây là nhóm nên kéo vào sớm vì họ giúp chứng minh giá trị sản phẩm và tạo niềm tin cho dự án.

- Sinh viên đang học hoặc sắp thi môn Python.
- Giảng viên/mentor môn Lập trình Python.
- Ban giám khảo hoặc mentor chương trình AI Thực Chiến.

### Nhóm 2: Blocker - ảnh hưởng cao, còn lo ngại

Đây là nhóm có thể làm chậm hoặc chặn dự án nếu sản phẩm không giải thích rõ về độ tin cậy, dữ liệu và chi phí.

- Giảng viên lo AI chấm sai, sinh câu sai hoặc làm sinh viên phụ thuộc vào AI.
- Admin/vận hành lo chi phí API, token, lỗi hệ thống và lạm dụng tài nguyên.
- Nhà trường/đơn vị triển khai lo bảo mật tài liệu, quyền riêng tư và bản quyền nội dung.

### Nhóm 3: Supporter - ảnh hưởng thấp hơn, ủng hộ cao

Đây là nhóm giúp lan truyền, test sản phẩm và góp ý trải nghiệm.

- Thành viên trong team phát triển.
- Bạn học cùng lớp đang cần công cụ ôn thi.
- Người dùng thử trong giai đoạn demo.

### Nhóm 4: Observer / Neutral - ảnh hưởng thấp, chưa rõ ủng hộ

Đây là nhóm cần được cập nhật thông tin, nhưng chưa phải ưu tiên xử lý ngay.

- Sinh viên chưa học Python hoặc chưa có nhu cầu ôn thi.
- Người dùng các môn khác ngoài Python.
- Nhà đầu tư tiềm năng ở giai đoạn đầu, chưa có đủ dữ liệu traction.
- Nhà cung cấp API/LLM như OpenAI, chỉ ảnh hưởng gián tiếp qua giá, tốc độ và quota.

## 4. Top 2 Champion và chiến lược tiếp cận

### Champion 1: Sinh viên đang ôn thi Python

Lý do chọn:

Đây là người dùng trực tiếp và là bằng chứng quan trọng nhất cho giá trị MVP. Nếu sinh viên dùng xong thấy rõ mình yếu phần nào và biết cần ôn gì tiếp, sản phẩm có cơ sở để thuyết phục giảng viên và ban giám khảo.

Chiến lược tiếp cận:

- Cho dùng thử với đề Python thật trong lớp hoặc đề mẫu.
- Tập trung demo 3 khoảnh khắc giá trị: tải đề, làm bài chẩn đoán, nhận bản đồ điểm yếu/lộ trình học.
- Sau khi dùng, hỏi 3 câu ngắn: có biết mình yếu đâu không, lộ trình có dễ hiểu không, có muốn dùng tiếp trước kỳ thi không.
- Dùng feedback này làm bằng chứng trong pitch: số người test, mức độ hài lòng, điểm họ thấy hữu ích nhất.

### Champion 2: Giảng viên/mentor môn Python

Lý do chọn:

Giảng viên có ảnh hưởng lớn tới độ tin cậy của sản phẩm. Nếu giảng viên thấy hệ thống bám đúng đề, không lộ đáp án sớm và giúp sinh viên ôn đúng điểm yếu, họ có thể giới thiệu sản phẩm cho cả lớp.

Chiến lược tiếp cận:

- Demo bằng một đề Python thật, không dùng ví dụ quá chung chung.
- Nhấn mạnh hệ thống không thay thế giảng viên, mà giúp phát hiện điểm yếu và cá nhân hóa luyện tập.
- Cho giảng viên xem phần guardrails: validate câu hỏi, AI giám khảo, không lộ đáp án, xử lý lỗi LLM.
- Xin giảng viên review tay một số câu bóc từ đề để tăng độ tin cậy của báo cáo.

## 5. Top 2 Blocker và chiến lược tiếp cận

### Blocker 1: Giảng viên lo độ đúng của AI

Lý do là blocker:

Nếu AI bóc sai câu, xác định sai đáp án hoặc sinh câu luyện không chuẩn, giảng viên sẽ khó chấp nhận cho sinh viên dùng. Đây là rủi ro lớn vì sản phẩm liên quan trực tiếp tới học tập và đánh giá kiến thức.

Chiến lược tiếp cận:

- Không nói chung là AI chính xác, mà đưa số đo eval cụ thể: số câu bóc được, số câu hợp lệ, tỷ lệ đáp án qua AI giám khảo.
- Gắn nhãn rõ câu gốc từ đề và câu AI sinh bù.
- Cho phép review/sửa/xóa câu trước khi bắt đầu bài chẩn đoán.
- Mở rộng golden dataset 5-10 đề Python thật và có review tay để giảm tranh cãi về chất lượng.

### Blocker 2: Admin/vận hành lo chi phí và lỗi hệ thống

Lý do là blocker:

Sản phẩm dùng LLM nên nếu không kiểm soát token, tần suất gọi AI và lỗi timeout, chi phí có thể tăng nhanh khi nhiều sinh viên dùng. Nếu hệ thống lỗi hoặc treo, trải nghiệm học sẽ bị ảnh hưởng.

Chiến lược tiếp cận:

- Trình bày cost report theo user/tháng dựa trên token đo thật và kịch bản sử dụng.
- Ưu tiên dùng model rẻ như gpt-4o-mini cho tác vụ sinh nội dung lặp lại.
- Thêm dashboard admin trong roadmap: số user active, số lượt upload, số lần gọi AI, token input/output, chi phí theo user/course/model.
- Có cơ chế cảnh báo vượt ngưỡng, giới hạn token/chi phí và retry/timeout rõ ràng.

## 6. Kết luận

Stakeholder quan trọng nhất của StudyMate AI ở giai đoạn MVP là sinh viên học Python và giảng viên/mentor Python. Hai nhóm này giúp chứng minh sản phẩm có giải quyết đúng pain point hay không. Rủi ro lớn nhất nằm ở độ tin cậy của AI và chi phí vận hành, nên chiến lược tiếp cận cần dựa trên số liệu đo thật, guardrails rõ ràng và khả năng kiểm soát của người dùng/giảng viên.
