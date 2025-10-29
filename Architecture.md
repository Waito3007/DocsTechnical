# Xây dựng Unit Test cho Service OutcomeManagement
## 1. Mục tiêu
   Xây dựng hệ thống unit test sử dụng xUnit nhằm kiểm thử tự động các nghiệp vụ của service OutcomeManagementService
   Đảm bảo code test có tổ chức rõ ràng, dễ maintain, tái sử dụng.

## 2. Kiến trúc dự án và tổ chức thư mục
###   2.1. Cấu trúc solution

OutcomeManagementService/
* ├── BackgroundLogService // Project ghi log
* ├── OutcomeManagementService // Project chính: source code
* └── OutcomeManagementServiceTests // Project test xUnit (test logic nghiệp vụ của AccountService)

### 2.2. Tổ chức thư mục project test

* OutcomeManagementServiceTests/
* ├── Mocks/ # Mock các repository, service phụ trợ
* ├── Fixtures/ # Setup môi trường test, mock dùng chung
* ├── Helpers/ # Hàm trợ giúp tạo dữ liệu mẫu, so sánh, xử lý tiện ích
* └── UnitTests/ # Các test case cho service



## 3. Phân tách chức năng từng thư mục
   Mocks: Tạo các mock object giả lập cho repository, external service.
   Fixtures: Chuẩn bị mock, cấu hình service với mock, tái sử dụng cho nhiều test case.
   Helpers: Viết các hàm tiện ích tạo dữ liệu test có tham số hóa, hàm so sánh, hỗ trợ giữ code test gọn và tránh lặp lại.
   UnitTests: Viết các unit test riêng biệt gọi đến service, dùng fixture mock và helper tạo dữ liệu.

## 4. Quy trình phát triển unit test
   Viết Helpers để tạo dữ liệu linh hoạt, reusable.
   Tạo Fixture khởi tạo mock repository và cấu hình service cho môi trường test ổn định.
   Viết Test case ứng dụng fixture và helper kiểm thử từng chức năng nghiệp vụ.
   Chạy và verify test qua lệnh dotnet test.

## 5. Ưu điểm giải pháp hiện tại
   Tách biệt môi trường mock (mocks, fixtures) và trợ giúp code (helpers) rõ ràng, dễ duy trì.
   Test code chung phục vụ nhiều test case giúp tiết kiệm công sức và nâng cao độ ổn định test.
   Linh hoạt tạo tài khoản mẫu, profile mẫu qua helper tham số hóa, dễ mở rộng.

## 6. Hướng phát triển tiếp
   Mở rộng các test case hướng tới các nghiệp vụ phức tạp, scenario xấu, exception.
   Tích hợp CI/CD để tự động build và chạy test mỗi lần push code.
   Viết Integration Test bổ sung, kiểm thử toàn bộ luồng từ service đến database thực.

## 7. Tham khảo tài liệu & quy ước
   Unit Testing Best Practices - Microsoft
   Repo mẫu xUnit tổ chức test rõ ràng
   Snapshot testing mẫu email template

