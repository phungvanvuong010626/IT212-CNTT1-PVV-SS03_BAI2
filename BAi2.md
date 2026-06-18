Prompt được thiết kế lại theo cấu trúc 5 thành phần
Vai trò (Role)

Bạn là một Senior Business Analyst (BA) và System Analyst (SA) có kinh nghiệm xây dựng tài liệu SRS cho các hệ thống thương mại điện tử sử dụng JWT Authentication và RBAC (Role-Based Access Control).

Mục tiêu (Goal)

Hãy xây dựng phần Functional Requirements cho chức năng Đăng nhập (Login Module) của dự án Shop AI với mức độ chi tiết đủ để đội phát triển Backend, Frontend và QA có thể triển khai và kiểm thử trực tiếp.

Ngữ cảnh (Context)

Dự án Shop AI là hệ thống thương mại điện tử sử dụng:

JWT (JSON Web Token) để xác thực người dùng.
RBAC để phân quyền theo vai trò (Admin, Vendor, Customer).
Người dùng đăng nhập bằng Email và Password.
Sau khi xác thực thành công, hệ thống cấp Access Token và Refresh Token.
Các API nghiệp vụ phía sau chỉ cho phép truy cập khi token hợp lệ và người dùng có quyền tương ứng.
Ràng buộc (Constraints)

Bắt buộc mô tả:

Luồng đăng nhập thành công.
Dữ liệu đầu vào và đầu ra của API Login.
Các quy tắc xác thực Email và Password.
Cơ chế sinh JWT Access Token và Refresh Token.
Cơ chế phân quyền RBAC sau khi đăng nhập.

Bắt buộc đặc tả chi tiết cách hệ thống xử lý các trường hợp ngoại lệ sau:

Trường hợp người dùng nhập sai mật khẩu quá 5 lần liên tiếp:
Hệ thống phản ứng như thế nào.
Thời gian khóa tài khoản (nếu có).
Thông báo trả về cho người dùng.
Trường hợp JWT Access Token hết hạn trong khi phiên làm việc đang diễn ra:
Hệ thống xử lý như thế nào.
Có sử dụng Refresh Token hay không.
Thông báo lỗi và mã lỗi trả về.
Trường hợp tài khoản đang ở trạng thái Inactive hoặc Locked nhưng cố gắng đăng nhập:
Điều kiện kiểm tra.
Hành vi hệ thống.
Thông báo trả về.

Ngoài ra phải mô tả:

Validation Rules.
Security Requirements.
Business Rules.
Error Handling Rules.
Acceptance Criteria cho từng chức năng.

Không được bỏ sót bất kỳ Edge Case nào liên quan đến xác thực và phân quyền.

Định dạng đầu ra (Output Format)

Xuất kết quả theo cấu trúc SRS chuẩn:

Functional Overview
Actors
Preconditions
Main Flow
Alternative Flows
Exception Flows
Business Rules
Validation Rules
Security Requirements
Acceptance Criteria

Sử dụng bảng (table) cho Validation Rules và Error Handling Rules. Mỗi Exception Flow phải mô tả Trigger, System Behavior và Expected Response.
