# User Story 1
## PHP Programming

## Module 1: Introduction to PHP and Laravel 

### 1. Làm quen với ngôn ngữ PHP – cú pháp cơ bản, biến, hàm, vòng lặp, cấu trúc điều khiển

**Biến (Variables):** Khai báo bằng ký hiệu `$`  

```php
$name = "An";
$age = 21;
$isStudent = true;
```

**Toán tử (Operators):**

- Số học: `+ - * / %`  
- So sánh: `==`, `!=`, `>`, `<`, `===`  
- Logic: `&&`, `||`, `!`  

**Cấu trúc điều khiển (Control Structures):** `if…else`, `switch…case`  

```php
if ($i >= 0) {
    echo "số dương";
} else {
    echo "số âm";
}
```

**Vòng lặp (Loops):** `for`, `while`, `do…while`, `foreach`  

**Hàm (Functions):** Định nghĩa logic có thể tái sử dụng  

```php
function sum($a, $b) {
    return $a + $b;
}
echo sum(5, 7);
```

---

### 2. Cài đặt và thiết lập môi trường Laravel

**Yêu cầu cài đặt:**
- PHP >= 8.1  
- Composer (quản lý thư viện PHP)  
- MySQL/MariaDB  
- Node.js & npm (nếu muốn build frontend assets)  

**Các bước cơ bản:**
1. Cài Composer.  
2. Tạo project mới:  

```bash
composer create-project laravel/laravel myApp
cd myApp
php artisan serve
```

---

### 3. Nắm được cấu trúc dự án Laravel

- `app/` → Logic ứng dụng (Models, Controllers, Middleware)  
- `routes/` → Định nghĩa route (`web.php`, `api.php`)  
- `resources/` → Views (Blade), file CSS/JS  
- `database/` → Migrations, Seeders  
- `public/` → File `index.php` và tài nguyên public  
- `config/` → Cấu hình ứng dụng  
- `artisan` → Công cụ CLI hỗ trợ (tạo model, controller, migration...)  

-------------------------------------------------------------
# User Story 2

 
