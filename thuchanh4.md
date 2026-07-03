# Thực hành 4: Team Health & Growth Plan cho StudyMate AI

## 1. Mục tiêu bài thực hành

Mục tiêu của bài là nhìn lại tình trạng hiện tại của team StudyMate AI, tự chấm nhanh theo 4 khía cạnh quan trọng, sau đó chọn ra năng lực cần nâng cấp sớm nhất và một vị trí nên tuyển/hỗ trợ thêm trong thời gian tới.

Dự án hiện tại: StudyMate AI - trợ lý ôn thi cá nhân hóa cho môn Lập trình Python. Sản phẩm giúp sinh viên tải đề lên, làm bài chẩn đoán, biết điểm yếu, nhận lộ trình học và luyện tập theo từng chủ đề.

## 2. Tự chấm Team Health hiện tại

Thang điểm: 1 = yếu, 5 = rất tốt.

| Khía cạnh | Điểm | Nhận xét |
|---|---:|---|
| Chất lượng AI | 3/5 | Đã có pipeline bóc đề, AI judge, guardrails, cost/eval report. Tuy nhiên cần mở rộng golden dataset, test thêm nhiều đề thật và kiểm soát tốt hơn các lỗi AI trong tutor loop. |
| Tiến độ | 4/5 | Team đã có MVP chạy được với các luồng chính: upload, bóc đề, chẩn đoán, bản đồ điểm yếu, lộ trình, luyện tập, thống kê và giao diện demo. |
| Tinh thần team | 4/5 | Team vẫn đang cải tiến sản phẩm liên tục, phản hồi nhanh với UI/UX, báo cáo, số liệu và demo. Áp lực còn cao do nhiều phần vừa kỹ thuật vừa sản phẩm. |
| Tốc độ ra sản phẩm | 4/5 | Tốc độ ship nhanh, nhiều màn đã được hoàn thiện. Điểm cần cẩn thận là ship nhanh dễ phát sinh lỗi luồng học hoặc chưa test đủ các case AI. |

## 3. Hiện trạng tổng quan

Team đang ở trạng thái tốt cho giai đoạn MVP: đã có sản phẩm chạy được, có demo rõ, có số liệu eval/cost ban đầu và có định vị hẹp cho môn Python. Điểm mạnh của team là tốc độ triển khai nhanh, chịu khó test bằng đề thật và phản ứng nhanh với feedback.

Điểm yếu chính là chất lượng AI và vòng học vẫn cần được kiểm soát chặt hơn. Vì sản phẩm dùng AI trong học tập, chỉ cần một số lỗi như đáp án sai, câu luyện kém chất lượng hoặc luồng giảng/luyện bị nhảy không hợp lý là người dùng sẽ mất niềm tin.

## 4. 2-3 điều cần cải thiện

### Cải thiện 1: Nâng cấp chất lượng AI và eval

Lý do:

Chất lượng AI là yếu tố sống còn của StudyMate AI. Nếu AI bóc sai đề, xác định sai đáp án hoặc sinh câu luyện không chuẩn, toàn bộ trải nghiệm học phía sau sẽ bị ảnh hưởng.

Việc cần làm:

- Mở rộng golden dataset từ 1 đề thật lên 5-10 đề Python thật.
- Review tay câu hỏi và đáp án để có human baseline.
- Đo thêm các metric: accuracy, question validity, latency, cost, parse-fail rate.
- Ghi rõ câu nào là câu gốc, câu nào là AI sinh bù, đáp án nào do AI xác định.

### Cải thiện 2: Làm mượt learning loop

Lý do:

Luồng giảng -> luyện -> phát hiện lỗ hổng -> luyện tiếp là core trải nghiệm học. Nếu người học bị nhảy màn, vào luyện khi chưa hiểu bài, hoặc gặp lỗi “AI bận” không rõ nguyên nhân, sản phẩm sẽ bị cảm giác chưa ổn định.

Việc cần làm:

- Rà lại flow tutor từng bước bằng test case thật.
- Tách rõ khi nào giảng, khi nào luyện, khi nào mở gap mới.
- Ghi log rõ trạng thái session để debug.
- Chỉ sửa luồng sau khi có plan riêng, tránh vá nhỏ rải rác làm khó kiểm soát.

### Cải thiện 3: Chuẩn hóa dashboard vận hành và chi phí

Lý do:

Nếu sản phẩm có nhiều user, team cần biết token dùng ở đâu, chi phí bao nhiêu, lỗi LLM xảy ra ở bước nào và user nào đang dùng nhiều.

Việc cần làm:

- Thiết kế dashboard admin cho user active, upload, phiên học, LLM calls, input/output tokens, cost.
- Theo dõi cost theo user, course, model và loại thao tác.
- Thêm cảnh báo vượt ngưỡng token/chi phí.

## 5. Competency cần nâng cấp sớm nhất

Competency cần nâng cấp sớm nhất là AI Quality / Evaluation.

Lý do chọn:

- Đây là rủi ro lớn nhất của sản phẩm AI học tập.
- Chất lượng AI ảnh hưởng trực tiếp tới niềm tin của sinh viên và giảng viên.
- Team đã có MVP, nên giai đoạn tiếp theo không chỉ cần thêm UI, mà cần chứng minh sản phẩm đúng và đáng tin bằng số liệu.

Kết quả mong muốn:

- Có bộ golden dataset đủ lớn hơn.
- Có báo cáo accuracy/validity/latency/cost rõ ràng.
- Có test hồi quy để khi sửa prompt hoặc logic tutor không làm hỏng luồng cũ.
- Có tiêu chí pass/fail rõ trước khi demo hoặc mở rộng user.

## 6. Vị trí cần tuyển hoặc cần hỗ trợ thêm

Vị trí nên có thêm là AI Quality / Eval Engineer hoặc một người phụ trách QA/Eval chuyên cho AI.

Nhiệm vụ chính:

- Xây và quản lý golden dataset.
- Review tay câu hỏi, đáp án, chủ đề và câu luyện.
- Viết test cho pipeline AI.
- Đo latency, token, cost, reliability.
- Theo dõi lỗi hallucination, parse fail, đáp án sai và câu trùng.
- Làm báo cáo eval dễ hiểu cho giảng viên, mentor và ban giám khảo.

Nếu chưa thể tuyển người mới, team có thể phân công một thành viên kiêm vai trò Eval Owner trong 30 ngày tới.

## 7. Kế hoạch 30 ngày tới

### Tuần 1: Rà lại luồng học và chốt tiêu chí chất lượng

- Viết lại flow tutor: giảng -> luyện -> chấm -> mở gap mới -> qua cửa ải -> test đầu ra.
- Liệt kê các case lỗi từng gặp: AI bận, không sinh được câu, nhảy sai màn, lộ trình không mượt.
- Chốt metric cần đo: accuracy, validity, latency, cost, success rate.

### Tuần 2: Mở rộng golden dataset

- Gom 5-10 đề Python thật.
- Chạy hệ thống để bóc đề.
- Review tay số câu bóc được, đáp án, chủ đề, mức độ khó.
- Ghi lại các lỗi thường gặp để cải thiện prompt/guardrails.

### Tuần 3: Sửa learning loop có kiểm soát

- Chỉ sửa những lỗi đã được mô tả bằng test case.
- Thêm log trạng thái session để debug.
- Test lại từ đầu: upload đề -> chẩn đoán -> bản đồ điểm yếu -> lộ trình -> học -> luyện -> test đầu ra.

### Tuần 4: Chuẩn hóa demo và vận hành

- Cập nhật report eval/cost/guardrails bằng số liệu mới.
- Chuẩn bị demo với một đề Python sạch.
- Viết roadmap: mở rộng đa môn, dashboard admin, rate limit/cost control.
- Thu feedback từ ít nhất vài sinh viên hoặc mentor.

## 8. Kết luận

Team StudyMate AI đang có sức khỏe khá tốt ở giai đoạn MVP: tiến độ nhanh, tinh thần ổn và sản phẩm đã có nhiều luồng chính. Tuy nhiên, phần cần nâng cấp sớm nhất là AI Quality / Evaluation, vì đây là nền để sản phẩm được tin tưởng. Trong 30 ngày tới, team nên tập trung vào mở rộng golden dataset, làm mượt learning loop và chuẩn hóa số liệu chất lượng trước khi mở rộng sang nhiều môn hoặc nhiều user hơn.
