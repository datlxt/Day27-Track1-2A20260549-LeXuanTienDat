# Thực hành 3: Thiết kế AI Team cho StudyMate AI

## 1. Mô hình team được chọn

Mô hình phù hợp nhất cho StudyMate AI ở giai đoạn hiện tại là Hybrid AI Team.

Hybrid nghĩa là team vẫn làm sản phẩm theo một squad chung, nhưng có một phần năng lực AI lõi được quản lý tập trung hơn: prompt, pipeline bóc đề, AI judge, guardrails, eval metrics, cost và latency. Cách này giúp AI không bị tách khỏi sản phẩm, nhưng vẫn có người chịu trách nhiệm rõ về chất lượng AI.

## 2. Vì sao không chọn Centralized hoặc Embedded hoàn toàn

### Không chọn Centralized hoàn toàn

Centralized AI Team có ưu điểm là kiểm soát tốt chất lượng AI, nhưng với StudyMate AI thì sản phẩm còn đang ở giai đoạn MVP. Nếu AI bị tách thành một nhóm riêng, team dễ rơi vào tình trạng làm mô hình/prompt tốt trên giấy nhưng không bám sát trải nghiệm thật của sinh viên: upload đề, làm bài chẩn đoán, xem điểm yếu, học theo lộ trình và làm test đầu ra.

### Không chọn Embedded hoàn toàn

Embedded AI Team có ưu điểm là AI đi rất sát từng màn hình và từng luồng người dùng. Tuy nhiên, nếu mỗi phần tự xử lý AI riêng, sản phẩm dễ thiếu chuẩn chung về eval, guardrails, cost tracking và chất lượng câu hỏi. Với StudyMate AI, phần AI ảnh hưởng trực tiếp tới niềm tin của người học, nên không thể để logic AI bị phân tán quá nhiều.

### Lý do chọn Hybrid

StudyMate AI cần vừa chạy nhanh như một product squad, vừa giữ chuẩn chất lượng AI. Hybrid phù hợp vì:

- AI là lõi sản phẩm, không chỉ là tính năng phụ.
- Team cần đo chất lượng bằng số liệu: accuracy, validity, latency, cost.
- Luồng người dùng vẫn phải được thiết kế end-to-end, không thể chỉ tối ưu prompt.
- MVP hiện tại tập trung vào môn Python, nhưng về sau có thể mở rộng đa môn.

## 3. Sơ đồ AI Team đề xuất

```text
StudyMate AI Squad
│
├── Product / PM
│   └── Chốt pain point, MVP scope, demo, roadmap, stakeholder
│
├── Frontend Engineer
│   └── Upload, chẩn đoán, dashboard, bản đồ điểm yếu, lộ trình, luyện tập
│
├── Backend Engineer
│   └── API, database, auth, job xử lý tài liệu, lưu trạng thái học
│
├── AI / LLM Engineer
│   └── Bóc đề, xác định đáp án, tutor, prompt, judge, guardrails
│
└── QA / Eval Owner
    └── Golden dataset, test đề thật, eval metrics, latency, cost report
```

Trong team nhỏ, một người có thể kiêm nhiều vai trò. Điều quan trọng là vai trò phải rõ, không phải mỗi việc đều do “cả team” chịu trách nhiệm.

## 4. Vai trò Core cần có hiện tại

### 1. Product / PM

Nhiệm vụ:

- Chốt bài toán chính: ôn thi Python theo điểm yếu.
- Xác định phạm vi MVP.
- Ưu tiên tính năng.
- Chuẩn bị pitch, demo, báo cáo.
- Làm việc với stakeholder như sinh viên, giảng viên, mentor.

Lý do cần có:

Nếu không có Product/PM, team dễ bị cuốn vào làm nhiều tính năng nhưng không rõ tính năng nào chứng minh giá trị chính của sản phẩm.

### 2. Frontend Engineer

Nhiệm vụ:

- Xây giao diện upload tài liệu.
- Xây màn bài chẩn đoán, bản đồ điểm yếu, lộ trình học, luyện tập, thống kê.
- Đảm bảo luồng học dễ hiểu và không làm người học bị rối.
- Tối ưu trải nghiệm trên desktop và mobile.

Lý do cần có:

StudyMate AI là sản phẩm học tập. Nếu giao diện khó dùng, người học sẽ không cảm nhận được giá trị dù backend AI tốt.

### 3. Backend Engineer

Nhiệm vụ:

- Xây API cho course, document, question, diagnostic, practice, final test.
- Quản lý database, auth, ownership, validation.
- Điều phối job xử lý tài liệu.
- Đảm bảo hệ thống không treo khi LLM lỗi.

Lý do cần có:

Backend là nền để sản phẩm chạy ổn định, lưu được tiến độ học và bảo vệ dữ liệu người dùng.

### 4. AI / LLM Engineer

Nhiệm vụ:

- Thiết kế pipeline bóc đề.
- Prompt để xác định đáp án, gắn chủ đề, sinh bài giảng, sinh câu luyện.
- Thiết kế AI judge và guardrails.
- Theo dõi lỗi parse JSON, timeout, câu sai, câu trùng.

Lý do cần có:

AI là điểm khác biệt chính của StudyMate AI. Vai trò này chịu trách nhiệm để AI không chỉ “trả lời được”, mà còn đủ tin cậy để dùng trong học tập.

### 5. QA / Eval Owner

Nhiệm vụ:

- Tạo golden dataset từ đề Python thật.
- Review tay câu hỏi và đáp án.
- Đo accuracy, question validity, latency, cost, reliability.
- Viết báo cáo eval và guardrails.

Lý do cần có:

Sản phẩm AI không thể chỉ nói “cảm giác đúng”. Cần có số liệu đo được để thuyết phục giảng viên, ban giám khảo và người dùng.

## 5. Vai trò Extended trong 6 tháng tới

### 1. AI Quality / Eval Engineer

Tập trung chuyên sâu vào đánh giá chất lượng AI, mở rộng golden dataset, kiểm tra hallucination, đo judge accuracy và chuẩn hóa test tự động cho pipeline AI.

### 2. Learning Designer / Python Content Specialist

Giúp chuẩn hóa taxonomy Python, mức độ nhận thức, lộ trình học và cách giải thích sao cho đúng sư phạm. Vai trò này đặc biệt quan trọng nếu muốn sản phẩm được giảng viên tin tưởng.

### 3. Data / Analytics Engineer

Xây dashboard admin để theo dõi user active, số lượt upload, số phiên học, token usage, chi phí, retention và hiệu quả học tập.

### 4. DevOps / Infra Engineer

Phụ trách deploy, monitoring, logging, queue worker, rate limit, backup, cảnh báo lỗi LLM và kiểm soát chi phí hạ tầng.

### 5. UI/UX Designer

Chuẩn hóa trải nghiệm học, cải thiện onboarding, mobile, accessibility và tăng mức độ tin tưởng của người học khi dùng AI.

### 6. Customer Success / School Partnership

Làm việc với lớp học, giảng viên, trường hoặc trung tâm để chạy pilot, thu feedback và hỗ trợ triển khai thực tế.

## 6. Priority hire sequence

Thứ tự ưu tiên nếu có thể tuyển/hỗ trợ thêm trong 6 tháng tới:

### Ưu tiên 1: AI Quality / Eval Engineer

Lý do: rủi ro lớn nhất của StudyMate AI là AI sai câu hỏi, sai đáp án hoặc đánh giá sai điểm yếu. Nếu không kiểm soát chất lượng AI, sản phẩm sẽ mất niềm tin rất nhanh.

### Ưu tiên 2: Learning Designer / Python Content Specialist

Lý do: sản phẩm đang tập trung vào môn Python. Cần người hiểu nội dung học để chuẩn hóa chủ đề, mức độ khó và lộ trình ôn.

### Ưu tiên 3: Data / Analytics Engineer

Lý do: sau MVP, team cần biết người dùng có thật sự học tiếp không, chi phí mỗi user là bao nhiêu, luồng nào bị rớt và phần nào giúp cải thiện readiness.

### Ưu tiên 4: DevOps / Infra Engineer

Lý do: khi số người dùng tăng, hệ thống cần ổn định hơn: queue xử lý tài liệu, retry, rate limit, monitoring và cảnh báo chi phí.

### Ưu tiên 5: UI/UX Designer

Lý do: khi core learning loop đã ổn, UI/UX Designer giúp sản phẩm dễ dùng, đẹp hơn và phù hợp với người học hơn.

### Ưu tiên 6: Customer Success / School Partnership

Lý do: vai trò này quan trọng ở giai đoạn mở rộng pilot với lớp/trường, nhưng chưa phải ưu tiên số một khi core AI và learning loop còn cần hoàn thiện.

## 7. Squad ownership

Nếu tổ chức theo mô hình squad, squad hiện tại nên là:

### StudyMate Python Exam Squad

Squad này sở hữu toàn bộ luồng ôn thi Python từ lúc người học tải đề lên đến khi làm test đầu ra.

Phạm vi sở hữu:

- Upload đề/tài liệu Python.
- Bóc câu hỏi và xác định đáp án.
- Xác nhận đề đã bóc.
- Làm bài chẩn đoán đầu vào.
- Bản đồ điểm yếu.
- Lộ trình học theo mức độ ưu tiên.
- Gia sư AI và vòng luyện tập.
- Test đầu ra để đo cải thiện.
- Eval metrics, guardrails và cost report.

Mục tiêu của squad:

Giúp sinh viên biết rõ mình yếu phần nào trong Python và học đúng phần cần cải thiện trước kỳ thi.

North Star Metric:

Tỷ lệ sinh viên sau khi dùng StudyMate AI trả lời được: “Tôi biết mình yếu phần nào và cần học gì tiếp”.

Các metric phụ:

- Tỷ lệ đề bóc được câu hỏi hợp lệ.
- Tỷ lệ đáp án qua AI judge.
- Tỷ lệ sinh viên hoàn thành bài chẩn đoán.
- Tỷ lệ sinh viên bắt đầu học theo lộ trình.
- Readiness trước và sau khi học.
- Cost/user/month.
- Latency khi import đề và sinh nội dung học.

## 8. Kết luận

StudyMate AI nên dùng mô hình Hybrid AI Team vì sản phẩm vừa cần tốc độ triển khai của một squad nhỏ, vừa cần chuẩn chất lượng AI rõ ràng. Ở giai đoạn hiện tại, team cần tập trung vào một squad duy nhất: StudyMate Python Exam Squad. Squad này chịu trách nhiệm chứng minh giá trị cốt lõi của sản phẩm: sinh viên ôn thi Python biết mình yếu đâu, học đúng phần cần học và có thể đo được mức cải thiện sau quá trình luyện tập.
