
# User Story 11: CRUD  

## 1. Mô tả  
Trong một hệ thống quản lý, thao tác CRUD (Create – Read – Update – Delete) là nền tảng cơ bản cho việc xử lý dữ liệu. Người dùng (thường là admin) cần có khả năng thêm mới, xem, chỉnh sửa và xóa dữ liệu trong hệ thống.  

## 2. Lý thuyết  
- **Create**: Cho phép thêm bản ghi mới vào cơ sở dữ liệu.  
- **Read**: Truy vấn và hiển thị dữ liệu đã lưu.  
- **Update**: Cập nhật thông tin của bản ghi hiện có.  
- **Delete**: Xóa bản ghi không cần thiết khỏi hệ thống.  

Trong Laravel, CRUD thường được triển khai bằng mô hình **MVC** với sự hỗ trợ của **Eloquent ORM**, **Migration**, **Resource Controller** và **Blade Template**.  

## 3. Chi tiết kỹ thuật  

### Create  
- **CSRF Protection**: Laravel sử dụng CSRF token (`@csrf`) trong form để ngăn chặn tấn công Cross-Site Request Forgery.  
- **User Validation**: Trước khi thêm dữ liệu, Laravel cung cấp cơ chế validation đảm bảo dữ liệu hợp lệ.  

```blade
<form action="{{ route('products.store') }}" method="POST">
    @csrf
    <input type="text" name="name" required>
    <input type="number" name="price" required>
    <button type="submit">Thêm sản phẩm</button>
</form>
```

```php
$request->validate([
    'name' => 'required|string|max:255',
    'price' => 'required|numeric|min:0',
]);
```

### Read  
- Cho phép người dùng xem dữ liệu với **pagination**.  
- **Authorization (quyền truy cập)** có thể được áp dụng để đảm bảo chỉ những người dùng có quyền mới được đọc dữ liệu.  

```php
$products = Product::paginate(10);
return view('products.index', compact('products'));
```

### Edit (Update)  
- **CSRF Protection**: Form cập nhật dữ liệu cũng cần CSRF token.  
- **User Validation**: Dữ liệu đầu vào được kiểm tra lại trước khi lưu thay đổi.  

```blade
<form action="{{ route('products.update', $product->id) }}" method="POST">
    @csrf
    @method('PUT')
    <input type="text" name="name" value="{{ $product->name }}" required>
    <input type="number" name="price" value="{{ $product->price }}" required>
    <button type="submit">Cập nhật</button>
</form>
```

### Delete  
- Việc xóa bản ghi được bảo vệ bằng CSRF token.  
- Cần có xác nhận (confirmation) để tránh xóa nhầm.  

```blade
<form action="{{ route('products.destroy', $product->id) }}" method="POST" onsubmit="return confirm('Bạn có chắc chắn muốn xóa?')">
    @csrf
    @method('DELETE')
    <button type="submit">Xóa</button>
</form>
```

---

# User Story 12: Authentication  

## 1. Mô tả  
Authentication (xác thực) là quá trình kiểm tra danh tính người dùng, đảm bảo chỉ những ai có tài khoản hợp lệ mới có thể truy cập hệ thống. Đây là một chức năng cốt lõi trong mọi ứng dụng web hiện đại.  

## 2. Lý thuyết  
- **Authentication**: Kiểm tra “Ai đang đăng nhập?”.  
- **Authorization**: Kiểm tra “Người đó có quyền gì?”.  
- Trong Laravel, Authentication thường được triển khai thông qua:  
  - **Guard**: Xác định phương thức xác thực (session, token).  
  - **Provider**: Xác định nguồn dữ liệu người dùng (bảng `users`).  
  - **Middleware `auth`**: Bảo vệ route.  
  - **Package hỗ trợ**: Laravel Breeze, Jetstream, hoặc Fortify.  

## 3. Chi tiết kỹ thuật  

### Laravel Breeze  
- Breeze cung cấp sẵn chức năng **đăng ký, đăng nhập, đăng xuất** với Blade/React/Vue.  
- Cài đặt:  
  ```bash
  composer require laravel/breeze --dev
  php artisan breeze:install
  npm install && npm run dev
  php artisan migrate
  ```

### An toàn Session  
- Laravel lưu thông tin đăng nhập trong **session**.  
- Mỗi lần đăng nhập, Laravel tạo session ID duy nhất và thay đổi session ID khi cần để chống **session fixation attack**.  
- Session có thể lưu trữ ở file, database hoặc Redis.  

### CRUD User → Validation  
- Người dùng được quản lý thông qua bảng `users`.  
- Khi tạo mới (đăng ký), hệ thống phải kiểm tra dữ liệu:  
  - Email: duy nhất.  
  - Password: đủ độ dài và được mã hóa (`bcrypt`).  

```php
$request->validate([
    'name' => 'required|string|max:255',
    'email' => 'required|email|unique:users',
    'password' => 'required|min:8|confirmed',
]);

User::create([
    'name' => $request->name,
    'email' => $request->email,
    'password' => Hash::make($request->password),
]);
```

