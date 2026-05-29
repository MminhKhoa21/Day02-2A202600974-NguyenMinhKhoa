

## Đóng góp của Khoa trong nhóm

Hoạt động | Khoa đã làm gì? | Kết quả
:---|:---|:---
Scan cá nhân | Đưa ra 10 problems liên quan đến workflow/reporting và learning-flow của học viên AI | Nhóm có nhiều candidate về reporting/workflow, làm nền cho lựa chọn cuối cùng
Pitch | Chuẩn bị và pitch ý tưởng "Weekly Report" trong phiên Pitch | Ý tưởng được shortlist vào top candidates
Challenge | Hỏi nhóm trên Slack về việc có truy cập data hay không để thu thập evidence | Giúp nhóm thu hẹp scope, loại bớt các ý quá rộng
Workflow | Vẽ và so sánh current/future workflow cho giải pháp Weekly Report (dùng Mermaid qua AI) | Nhóm dùng flow này làm baseline cho phần design và decision
Research | Tìm các product tương tự: Atlassian Jira Reports, Slack AI, Gemini Drive, Fellow | Cung cấp bằng chứng tham khảo, giúp nhóm nhận ra không cần build agent từ đầu
Rule / Workflow / Agent | Lập luận chọn hướng "Workflow" thay vì "Agent" dựa trên boundary và risk | Nhóm thống nhất decision: triển khai workflow (pilot nhỏ)

## Bảng dùng AI trong reflection

Phase | Tôi dùng AI để làm gì? | AI hữu ích ở đâu? | AI sai/hời hợt ở đâu? | Tôi sửa gì
:---|:---|:---|:---|:---
Scan | Gợi ý thêm problems theo các role (PM, learner) | Giúp nhớ các nguồn ý tưởng (Slack Search, PRD review) | Đôi khi gợi ý quá rộng hoặc chung chung | Lọc bỏ những ý không có workflow thực tế
Workflow | Chuyển mô tả thành Mermaid diagram và flow narrative | Nhanh khi vẽ luồng, visualize workflow | Gộp bước narrative và review, bỏ qua ranh giới responsibility | Tách lại narrative vs review, nhấn mạnh bottleneck là narrative
Research | Tìm các công cụ tương tự và link chính thức | Nhanh trong việc liệt kê tên tool và link | Đôi khi kèm claim về tiết kiệm thời gian không có nguồn xác thực | Giữ lại link chính thức, loại bỏ số liệu/claim không verify
Problem Statement | Nhờ AI phản biện mục field và metric | Hữu ích để phát hiện metric mơ hồ, đưa ra câu hỏi kiểm chứng | Đề xuất agent quá sớm hoặc giải pháp quá phức tạp | Hạ scope về Workflow, thêm metric rõ ràng (thời gian baseline)

## Bài học của Khoa

Khi dùng AI để brainstorm problem, tôi nhận ra nhiều ý tưởng nghe rất “AI” nhưng lại thiếu workflow thật hoặc không đo được impact. Vì vậy, problem tốt không nằm ở việc nghe hiện đại, mà ở việc có actor, bottleneck và metric rõ ràng.
Trong lúc dùng AI để vẽ workflow, tôi thấy AI thường gộp nhiều responsibility vào cùng một bước. Điều đó giúp tôi hiểu rằng việc visualize workflow rất quan trọng để tách phần nào là manual/rule-based và phần nào AI thực sự tạo ra giá trị.
Khi phản biện Problem Statement, AI nhiều lần đề xuất hướng “Agent” quá sớm. Sau khi nhóm challenge lại scope và risk, tôi học được rằng Agent không phải lựa chọn mặc định; với workflow có đường đi cố định và cần human review thì Workflow approach phù hợp hơn.
Trong phase research, AI giúp tìm tool và pattern rất nhanh nhưng cũng dễ đưa ra các productivity claim không có nguồn xác thực. Điều này làm tôi nhận ra research nên dùng để học pattern sản phẩm và boundary, thay vì copy trực tiếp các claim marketing.

Nếu làm lại:

Tôi sẽ dành nhiều thời gian hơn để validate workflow thật trước khi brainstorm solution AI. Ban đầu tôi có xu hướng nghĩ đến “AI agent” khá sớm, nhưng sau khi nhóm challenge về scope và dữ liệu thực tế, tôi nhận ra problem tốt cần bắt đầu từ bottleneck cụ thể chứ không phải từ công nghệ.
Tôi cũng sẽ đo baseline kỹ hơn ngay từ đầu (thời gian, số bước, effort review) thay vì chỉ mô tả cảm tính “mất nhiều thời gian”. Việc có metric rõ giúp nhóm dễ so sánh before/after và quyết định scope phù hợp hơn.
Trong phần research, tôi sẽ kiểm tra kỹ nguồn và tránh dùng các productivity claims chưa verify từ website marketing của tool. Quan trọng hơn là hiểu pattern sản phẩm và boundary của họ.
Nếu có thêm thời gian, tôi muốn prototype sớm một workflow nhỏ (ví dụ chỉ map 1 slide với 1 file code) thay vì bàn quá lâu về kiến trúc tổng thể. Điều đó sẽ giúp nhóm phát hiện risk hallucination và quality mapping sớm hơn.
Tôi học được rằng AI hiệu quả nhất khi đóng vai trò hỗ trợ một bước rõ ràng trong workflow có human review, thay vì cố gắng tự động hóa toàn bộ quá trình học tập.

