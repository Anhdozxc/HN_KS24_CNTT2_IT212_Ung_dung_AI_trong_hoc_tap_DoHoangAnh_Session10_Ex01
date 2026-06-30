# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Phương án được chọn: Phương án B

Khởi tạo workspace trong Antigravity, index toàn bộ thư mục `Guai-api` và dùng prompt yêu cầu phân tích luồng từ endpoint `/api/v1/checkout` qua các service, repository và JWT Security Filter để tạo Use Case theo định dạng SRS.

## Lý do chọn Phương án B

- Antigravity có thể phân tích mã nguồn ở phạm vi workspace đã được index, nên giữ được ngữ cảnh xuyên suốt giữa Controller, Service, Repository và JWT Security Filter.
- Công cụ có thể lần theo đầy đủ Checkout Flow từ API endpoint đến xử lý nghiệp vụ, truy cập dữ liệu và kiểm tra xác thực/phân quyền; từ đó hạn chế bỏ sót bước hoặc sai quan hệ giữa các thành phần.
- Prompt đã xác định rõ vai trò `System Analyst`, phạm vi phân tích và cấu trúc đầu ra gồm `Pre-conditions`, `Main flow`, `Exceptions`, nên phù hợp để sinh tài liệu SRS có tổ chức.
- Phương án này giảm thao tác sao chép thủ công, giảm nguy cơ thiếu file liên quan và thuận lợi cho việc chỉnh sửa, bổ sung prompt khi cần.
- Đây là cách phát huy đúng thế mạnh của Antigravity trong Session 10: phân tích dự án có nhiều tệp và tổng hợp thành tài liệu SRS theo ngữ cảnh toàn hệ thống.

## Lý do không chọn Phương án A

- Mỗi lần chỉ bôi đen một đoạn code nên AI chủ yếu hiểu ngữ cảnh cục bộ, khó nhìn được toàn bộ Checkout Flow.
- Người thực hiện phải tự ghép các phần giải thích từ nhiều file; dễ bỏ sót bước gọi service, truy cập repository hoặc kiểm tra JWT.
- Có nguy cơ thất thoát ngữ cảnh khi tổng hợp thủ công, dẫn đến tài liệu SRS không nhất quán giữa điều kiện đầu vào, luồng chính và ngoại lệ.

## Lý do không chọn Phương án C

- Chỉ dán 5 file Java không bảo đảm đã bao quát hết các thành phần liên quan như cấu hình route, DTO, exception handler hoặc dependency bảo mật.
- Nội dung dài có thể bị cắt giảm hoặc AI mất liên kết giữa các đoạn code, gây thất thoát ngữ cảnh.
- ChatGPT/Gemini trên giao diện web không trực tiếp index và lần theo cấu trúc toàn bộ workspace như Antigravity, nên việc truy vết luồng nghiệp vụ kém đầy đủ hơn.
- Sao chép code thủ công dễ nhầm phiên bản, thiếu đoạn code hoặc lộ thông tin nhạy cảm nếu dự án có dữ liệu cấu hình bí mật.

## Lưu ý kiểm chứng

Sau khi AI tạo SRS, cần đối chiếu lại với code thực tế và kiểm tra các trường hợp lỗi, xác thực JWT, giao dịch thanh toán và xử lý ngoại lệ trước khi sử dụng tài liệu.
