# User Story 13: Kết nối Aiven và Deploy với Railway

## Kết nối Aiven (Database đám mây)

Dự án sử dụng **Aiven** làm dịch vụ database đám mây cho MySQL, thay vì database local. Aiven cung cấp database managed, scalable, bảo mật cao và dễ dàng tích hợp với Laravel.

### Tại sao dùng Aiven?

-   **Managed Service**: Không cần quản lý server database, Aiven tự động backup, scale và bảo mật.
-   **Scalability**: Dễ dàng nâng cấp plan khi ứng dụng phát triển.
-   **Security**: Hỗ trợ SSL, encryption, và tuân thủ GDPR.
-   **Integration**: Tích hợp dễ dàng với Laravel qua PDO.

### Quy trình kết nối chi tiết:

1. **Tạo instance MySQL trên Aiven**:

    - Đăng nhập Aiven console (https://console.aiven.io/).
    - Chọn "Create a new service" > MySQL.
    - Chọn plan (ví dụ: Startup-4 cho development, Business-4 cho production).
    - Chọn region gần nhất (ví dụ: eu-west-1 cho Europe).
    - Đặt tên service (ví dụ: web-booking-travel-db).
    - Click "Create service". Aiven sẽ provision trong vài phút.

2. **Lấy thông tin kết nối**:

    - Sau khi tạo, vào tab "Overview" của service.
    - Sao chép thông tin:
        - Host: Ví dụ `web-booking-travel-db-1234.aivencloud.com`
        - Port: 3306 (mặc định)
        - Username: Ví dụ `avnadmin`
        - Password: Sao chép từ "Service password" (hoặc tạo mới).
        - Database name: Ví dụ `defaultdb` hoặc custom.

3. **Cập nhật file .env**:
    - Trong dự án, tạo hoặc chỉnh sửa `.env` (cho local) hoặc `.env.production` (cho Railway).
    - Thêm cấu hình:

```env
DB_CONNECTION=mysql
DB_HOST=web-booking-travel-db-1234.aivencloud.com
DB_PORT=3306
DB_DATABASE=defaultdb
DB_USERNAME=avnadmin
DB_PASSWORD=your-secure-password-here
```

-   Lưu ý: Không commit `.env` vào Git (đã có trong .gitignore).

4. **Chạy migration để tạo bảng**:

    - Trong terminal, chạy:
        ```bash
        php artisan migrate
        ```
    - Laravel sẽ kết nối Aiven qua PDO, tạo các bảng từ file migration (Users, Tours, Bookings, v.v.).
    - Nếu có lỗi SSL, Aiven hỗ trợ tự động; thêm `DB_SSL_MODE=require` nếu cần.

5. **Kiểm tra kết nối**:
    - Chạy `php artisan tinker` và test query:
        ```php
        DB::select('SELECT 1');
        ```
    - Hoặc truy cập ứng dụng và kiểm tra data từ database.

### Lưu ý bảo mật:

-   Sử dụng password mạnh, rotate định kỳ.
-   Enable SSL mode trong Aiven settings.
-   Trong production, sử dụng environment variables của Railway để tránh hardcode.

Trong dự án, Aiven đảm bảo database production bền vững, không phụ thuộc local, và hỗ trợ high availability.

### Sau khi kết nối thành công trên Aiven, cơ sở dữ liệu đã khởi tạo sẽ được hiển thị ở trạng thái `Running`:

<img width="100%" height="auto" alt="Screenshot 2025-10-17 214250" src="https://github.com/user-attachments/assets/5102ebb3-2b73-4003-a418-9bc1ee81a75e" />



## Deploy với Railway

**Railway** là nền tảng deploy ứng dụng web serverless, hỗ trợ Laravel dễ dàng qua GitHub integration. Dự án được deploy trên Railway để tận dụng auto-scaling, zero-config, và tích hợp mượt mà.

### Tại sao dùng Railway?

-   **GitHub Integration**: Deploy tự động từ push code.
-   **Serverless**: Không quản lý server, Railway tự scale.
-   **Laravel Support**: Hỗ trợ PHP, Composer, và database external như Aiven.
-   **Security**: HTTPS tự động, environment isolation.

### Quy trình deploy chi tiết:

1. **Chuẩn bị dự án**:

    - Đảm bảo `composer.json` có dependencies đúng (Laravel, v.v.).
    - Tạo file `Procfile` (tùy chọn, Railway tự detect Laravel):
        ```
        web: vendor/bin/heroku-php-apache2 public/
        ```
    - Commit và push code lên GitHub.

2. **Kết nối Railway**:

    - Đăng nhập Railway (https://railway.app/).
    - Click "New Project" > "Deploy from GitHub repo".
    - Chọn repository `ProjectWeb_php_Laravel`.
    - Railway sẽ clone và build tự động.

3. **Cấu hình Environment Variables**:

    - Trong Railway dashboard, vào tab "Variables" của project.
    - Thêm các biến từ `.env`:

        ```
        APP_NAME=WebBookingTravel
        APP_ENV=production
        APP_KEY=base64-generated-key  # Tạo bằng php artisan key:generate
        APP_DEBUG=false
        APP_URL=https://your-railway-domain.up.railway.app

        DB_CONNECTION=mysql
        DB_HOST=web-booking-travel-db-1234.aivencloud.com
        DB_PORT=3306
        DB_DATABASE=defaultdb
        DB_USERNAME=avnadmin
        DB_PASSWORD=your-secure-password

        SESSION_DRIVER=database
        CACHE_STORE=database
        QUEUE_CONNECTION=database
        ```

    - Railway sẽ restart app sau khi update vars.

4. **Build và Deploy**:

    - Railway tự động chạy `composer install`, `php artisan migrate` (nếu cấu hình).
    - Theo dõi logs trong tab "Logs".
    - Nếu lỗi, check PHP version (Railway dùng PHP 8+), hoặc add `composer.json` scripts.

5. **Xử lý HTTPS và Proxies**:

    - Railway cung cấp HTTPS tự động.
    - Để tránh lỗi CSRF 419, thêm `TrustProxies` middleware (đã có trong dự án):
        - File `app/Http/Middleware/TrustProxies.php`:
            ```php
            protected $proxies = '*';  // Trust all proxies
            ```
    - Đăng ký trong `app/Http/Kernel.php`:
        ```php
        protected $middleware = [
            \App\Http\Middleware\TrustProxies::class,
            // ...
        ];
        ```

6. **Test và Monitor**:
    - Truy cập URL Railway để test app.
    - Kiểm tra database connection qua Aiven.
    - Monitor trong Railway dashboard: CPU, memory, logs.
    - Scale nếu cần (Railway hỗ trợ horizontal scaling).

### Sau khi kết nối với Railway thành công, trang dashboard của Railway sẽ hiển thị như sau:

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e5759f51-04b1-4dcb-a9df-4d45231decd7" />


### Lưu ý:

-   **Cost**: Railway free tier cho small apps, upgrade cho production.
-   **Rollback**: Dễ rollback qua Git commits.
-   **CI/CD**: Tích hợp với GitHub Actions nếu cần custom build.

Trong dự án, Railway + Aiven tạo hệ thống production ổn định, bảo mật, và dễ maintain.




