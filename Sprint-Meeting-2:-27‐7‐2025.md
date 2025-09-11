# User story 1: Module 1 - Giới thiệu PHP

## 1.6 Giới thiệu Laravel

**Laravel** là một framework PHP hiện đại, mã nguồn mở, được thiết kế để phát triển ứng dụng web nhanh chóng, an toàn và dễ bảo trì.

**Đặc điểm chính:**
- Cú pháp rõ ràng, dễ đọc.
- Có sẵn hệ thống routing, middleware, session, cache.
- ORM Eloquent mạnh mẽ để làm việc với cơ sở dữ liệu.
- Blade Template Engine để tách HTML và logic.
- Hỗ trợ Queue, Event, Notification, Authentication.

---

## 1.7 Cài đặt môi trường phát triển Laravel

### Yêu cầu hệ thống
- PHP >= 8.1
- Composer (trình quản lý gói PHP)
- Database: MySQL/PostgreSQL/SQLite
- Node.js + npm (nếu cần frontend build)

### Các bước cài đặt
1. **Cài Composer**: [https://getcomposer.org](https://getcomposer.org)
2. **Tạo project Laravel mới:**
```bash
composer create-project laravel/laravel example-app
```
3. **Chạy server phát triển:**
```bash
cd example-app
php artisan serve
```
Truy cập `http://127.0.0.1:8000`

4. **Cấu hình .env:**
```env
APP_NAME="MyApp"
APP_ENV=local
APP_KEY=base64:...
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=myapp
DB_USERNAME=root
DB_PASSWORD=
```

### Công cụ hỗ trợ
- **Laravel Sail**: môi trường Docker cho Laravel.
- **Valet (Mac)** hoặc **Laragon (Windows)**: môi trường dev nhanh gọn.

---

## 1.8 Cấu trúc code Laravel

Sau khi cài đặt, Laravel có cấu trúc thư mục như sau:

```
example-app/
├── app/               # Code chính (Models, Controllers, Policies...)
├── bootstrap/         # File bootstrap ứng dụng
├── config/            # File cấu hình
├── database/          # Migration, Seeder, Factory
├── public/            # Public assets, index.php
├── resources/         # View (Blade), assets, lang
├── routes/            # Định nghĩa route (web.php, api.php...)
├── storage/           # Cache, logs, uploads
├── tests/             # Unit/Feature tests
└── vendor/            # Thư viện Composer
```

### Vai trò chính
- **app/**: chứa logic chính của ứng dụng.
  - `Models`: ánh xạ bảng DB.
  - `Http/Controllers`: xử lý request.
  - `Http/Middleware`: lọc request/response.
- **routes/web.php**: định nghĩa URL cho web.
- **resources/views**: chứa Blade template.
- **database/migrations**: định nghĩa cấu trúc DB.

-------------------------------------------------
# User story 2:

