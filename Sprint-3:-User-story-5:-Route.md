# Route là gì ?

Trong **Laravel Framework**, *route* (tuyến đường) là cơ chế ánh xạ
**một URL** mà người dùng truy cập tới **một đoạn mã xử lý cụ thể**
trong ứng dụng. Route giúp xác định khi người dùng gõ vào trình duyệt
một đường dẫn (ví dụ `/products`), thì ứng dụng sẽ chạy hàm (controller
hoặc closure) nào để trả về kết quả.

Ví dụ trong Laravel:

``` php
Route::get('/products', function () {
    return view('products.index');
});
```

Ở đây: Khi người dùng truy cập URL `/products` bằng phương thức GET,
ứng dụng sẽ trả về giao diện `products/index.blade.php`.


## Các điểm chính về Route trong Laravel

1.  **Loại route**: Laravel hỗ trợ nhiều HTTP methods (GET, POST, PUT,
    DELETE, PATCH).
    Ví dụ:

    ``` php
    Route::post('/products', [ProductController::class, 'store']);
    ```

2.  **Route parameters**: Cho phép định nghĩa tham số trong URL.

    ``` php
    Route::get('/products/{id}', [ProductController::class, 'show']);
    ```

3.  **Named routes**: Đặt tên cho route để dễ tham chiếu trong code.

    ``` php
    Route::get('/dashboard', [DashboardController::class, 'index'])->name('dashboard');
    ```

4.  **Middleware trong route**: Giúp bảo vệ route và thêm logic xác
    thực, bảo mật.

    ``` php
    Route::get('/admin', [AdminController::class, 'index'])->middleware('auth');
    ```

## Góc nhìn bảo mật

-   Route là điểm **đầu tiên** tiếp nhận request từ client → nếu định
    nghĩa không chặt chẽ có thể gây **lỗ hổng bảo mật**.
-   Các vấn đề bảo mật liên quan đến route:
    -   **Unauthorized access**: Nếu không gắn middleware (ví dụ `auth`,
        `role:admin`) thì người dùng có thể truy cập vào trang không
        được phép.
    -   **Input validation**: Tham số trong route (`/products/{id}`)
        phải được kiểm tra để tránh SQL Injection, XSS.
    -   **CSRF Protection**: Đặc biệt quan trọng với route `POST`,
        `PUT`, `DELETE`. Laravel tích hợp sẵn CSRF token để bảo vệ.

