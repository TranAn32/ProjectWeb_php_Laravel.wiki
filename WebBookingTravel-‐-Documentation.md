# WebBookingTravel Project – Documentation

## 1. Giới thiệu

WebBookingTravel là hệ thống quản lý & đặt tour du lịch (frontend + admin) xây dựng trên Laravel. Chức năng chính: duyệt tour, lọc (loại nội địa/quốc tế, danh mục, điểm khởi hành), đặt chỗ, quản trị tour, người dùng, khuyến mãi.


## 2. Thông tin dự án

- Tên dự án: WebBookingTravel
- Framework: Laravel 12 (PHP 8.2)
- CSDL: MySQL (có thể đổi cấu hình qua `.env`)
- Thư mục chính backend: `WebBookingTravel/`
- Module chính: Tours, Categories, Users, Bookings, Promotions, Media (placeholder), Reports (placeholder)
- Thời gian thực hiện: 9 Sprint (định hướng)
- Kiến trúc: MVC + Service (TourService cho tổng hợp điểm khởi hành, loại tour)
- Xác thực: Guard web (user), guard admin (bảng Admin)


## 3. Quy trình phát triển

1. Sprint 1: Khởi tạo dự án, cấu trúc thư mục, model Tour/User cơ bản
2. Sprint 2: Trang client – danh sách tour, phân trang, chi tiết
3. Sprint 3: Lọc tour (loại, danh mục, điểm khởi hành), cải thiện hiệu năng truy vấn
4. Sprint 4: Đăng ký / đăng nhập user, session & thông báo
5. Sprint 5: Khu vực admin (layout, guard admin, CRUD Tour)
6. Sprint 6: Quản lý Users, Bookings, Promotions (khung giao diện)
7. Sprint 7: Thêm Media/Reports (placeholder), tối ưu bảo mật middleware
8. Sprint 8: Tối ưu UI/UX, refactor service, bổ sung test
9. Sprint 9: Đóng gói, tài liệu, kiểm thử & chuẩn bị triển khai



## 4. Báo cáo Sprint
- [Báo cáo Sprint 1](./Sprint-1-Report)
- [Báo cáo Sprint 2](./Sprint-2-Report)
- [Báo cáo Sprint 3](./Sprint-3-Report)



## 5. Hướng dẫn cài đặt

1. Clone / copy mã nguồn về máy

2. Tạo file `.env` (sao chép từ `.env.example`) và chỉnh DB\_\*

3. Cài đặt phụ thuộc: `composer install`

4. Generate key: `php artisan key:generate`

5. Chạy migration (nếu có schema): `php artisan migrate`

6. Seed (nếu có): `php artisan db:seed`

7. Phân quyền thư mục: `storage/` & `bootstrap/cache/`

8. Chạy server: `php artisan serve`

9. Truy cập:

   - Client: [http://127.0.0.1:8000/](vscode-file://vscode-app/c:/Users/Dell/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
   - Admin: [http://127.0.0.1:8000/admin](vscode-file://vscode-app/c:/Users/Dell/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-browser/workbench/workbench.html) (redirect tới /admin/login)
   -
