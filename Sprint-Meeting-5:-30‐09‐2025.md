

## User Story 13: Triển khai thư viện PHP trong Laravel

Trong phát triển ứng dụng với Laravel, việc tích hợp các thư viện PHP
bên ngoài đóng vai trò quan trọng nhằm mở rộng chức năng cho hệ thống.
Laravel sử dụng **Composer** làm công cụ quản lý gói, cho phép cài đặt
và quản lý phiên bản thư viện một cách tự động và hiệu quả.

Quy trình triển khai thư viện gồm các bước cơ bản: - Sử dụng lệnh
`composer require <tên-thư-viện>` để cài đặt. - Composer sẽ tải thư viện
về thư mục `vendor/` và cập nhật thông tin trong tập tin
`composer.json`. - Trong trường hợp thư viện yêu cầu, cần đăng ký thêm
**Service Provider** hoặc sử dụng **Facade** để truy cập dễ dàng. -
Laravel cũng hỗ trợ **Dependency Injection**, giúp việc tích hợp thư
viện tuân theo nguyên tắc lập trình hướng đối tượng và dễ bảo trì.

Ưu điểm: 1. Quản lý phụ thuộc tự động, tránh xung đột phiên bản. 2. Cho
phép mở rộng hệ thống linh hoạt. 3. Giảm thiểu rủi ro lỗi khi triển khai
nhiều thư viện trong dự án.

## User Story 14: An toàn session và bảo vệ CSRF

### An toàn session

Trong Laravel, **session** được sử dụng để lưu trữ dữ liệu tạm thời của
người dùng trong suốt quá trình làm việc. Framework hỗ trợ nhiều cơ chế
lưu trữ session như: file, cookie, database, Redis.\
Để đảm bảo an toàn: - Laravel tự động mã hóa và ký dữ liệu session. -
Cookie session được gắn thuộc tính `HttpOnly` và `SameSite`, ngăn chặn
nguy cơ bị tấn công **XSS** hoặc **Session Hijacking**.

### Bảo vệ CSRF

Một trong những mối nguy hiểm phổ biến là tấn công **Cross-Site Request
Forgery (CSRF)**. Laravel cung cấp cơ chế phòng chống mặc định: - Mỗi
form trong ứng dụng Laravel sẽ được gắn một **CSRF Token** ngẫu nhiên. -
Token này được lưu trong session, và mỗi request POST/PUT/DELETE phải
gửi kèm token. - Nếu token không hợp lệ, request sẽ bị từ chối.\
Cơ chế này đảm bảo rằng chỉ những yêu cầu hợp lệ từ phía ứng dụng mới
được chấp nhận, giảm thiểu nguy cơ bị giả mạo yêu cầu từ bên ngoài.


## User Story 15: Kiểm tra dữ liệu người dùng trong Laravel

Việc kiểm tra dữ liệu (Validation) đóng vai trò quan trọng trong bảo mật
và tính ổn định của ứng dụng. Laravel hỗ trợ nhiều phương thức kiểm tra
dữ liệu người dùng:

-   **Form Request Validation**: Tạo một class riêng để định nghĩa các
    quy tắc kiểm tra.\
-   **Controller Validation**: Sử dụng trực tiếp phương thức
    `validate()` trong Controller.

Ví dụ:

``` php
$validated = $request->validate([
    'email' => 'required|email|unique:users',
    'password' => 'required|min:6'
]);
```

Hệ thống Validation của Laravel cung cấp nhiều quy tắc dựng sẵn như
`required`, `email`, `unique`, `min`, `max`, đồng thời cho phép xây dựng
quy tắc tùy chỉnh khi cần.


