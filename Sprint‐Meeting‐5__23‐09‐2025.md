# User Story 11: CRUD

## 1. Mô tả

Trong hệ thống WebBookingTravel, thao tác CRUD (Create – Read – Update – Delete) là nền tảng cho admin quản lý Tours, Categories, Bookings. Admin có thể thêm mới, xem danh sách, chỉnh sửa và xóa dữ liệu qua giao diện web.

## 2. Lý thuyết

-   **Create**: Thêm bản ghi mới (ví dụ: tạo tour mới).
-   **Read**: Hiển thị danh sách với pagination.
-   **Update**: Chỉnh sửa thông tin tour.
-   **Delete**: Xóa tour không cần thiết.
    Triển khai bằng Resource Controller, Eloquent, Blade forms với CSRF protection.

## 3. Chi tiết kỹ thuật trong chương trình

### Create (Thêm mới)

-   Sử dụng form với `@csrf`, validation trong controller.
-   Ví dụ: Thêm tour trong `AdminTourController@store`.

```php
// routes/web.php
Route::post('/admin/tours', [AdminTourController::class, 'store'])->name('admin.tours.store');

// AdminTourController.php
public function store(Request $request) {
    $request->validate([
        'title' => 'required|string|max:255',
        'categoryID' => 'required|exists:categories,categoryID',
        'images.*' => 'image|mimes:jpg,jpeg,png|max:2048',
    ]);
    $tour = Tour::create($request->all());
    // Upload ảnh...
    return redirect()->route('admin.tours.index')->with('success', 'Tour created');
}
```

```blade
<!-- resources/views/admin/tours/create.blade.php -->
<form action="{{ route('admin.tours.store') }}" method="POST" enctype="multipart/form-data">
    @csrf
    <input type="text" name="title" required>
    <select name="categoryID" required>
        @foreach($categories as $cat)
            <option value="{{ $cat->categoryID }}">{{ $cat->categoryName }}</option>
        @endforeach
    </select>
    <input type="file" name="images[]" multiple>
    <button type="submit">Thêm Tour</button>
</form>
```

### Read (Xem danh sách)

-   Hiển thị với pagination, có thể lọc.
-   Ví dụ: `AdminTourController@index`.

```php
public function index() {
    $tours = Tour::with('category')->paginate(10);
    return view('admin.tours.index', compact('tours'));
}
```

```blade
<!-- resources/views/admin/tours/index.blade.php -->
@foreach($tours as $tour)
    <tr>
        <td>{{ $tour->title }}</td>
        <td>{{ $tour->category->categoryName }}</td>
        <td><a href="{{ route('admin.tours.edit', $tour) }}">Sửa</a></td>
    </tr>
@endforeach
{{ $tours->links() }}
```

### Update (Chỉnh sửa)

-   Form edit với `@method('PUT')`.
-   Ví dụ: `AdminTourController@update`.

```php
public function update(Request $request, Tour $tour) {
    $request->validate([...]);
    $tour->update($request->all());
    return redirect()->route('admin.tours.index')->with('success', 'Updated');
}
```

```blade
<!-- resources/views/admin/tours/edit.blade.php -->
<form action="{{ route('admin.tours.update', $tour) }}" method="POST">
    @csrf @method('PUT')
    <input type="text" name="title" value="{{ $tour->title }}" required>
    <button type="submit">Cập nhật</button>
</form>
```

### Delete (Xóa)

-   Form với `@method('DELETE')`, confirm.
-   Ví dụ: `AdminTourController@destroy`.

```php
public function destroy(Tour $tour) {
    $tour->delete();
    return redirect()->back()->with('success', 'Deleted');
}
```

```blade
<form action="{{ route('admin.tours.destroy', $tour) }}" method="POST" onsubmit="return confirm('Xóa tour này?')">
    @csrf @method('DELETE')
    <button type="submit">Xóa</button>
</form>
```

CRUD trong chương trình sử dụng Eloquent, validation, và toast notifications cho UX tốt.

---

# User Story 12: Authentication

## 1. Mô tả

Authentication trong WebBookingTravel chia thành 2 guards: 'web' cho client (khách hàng) và 'admin' cho quản trị. Sử dụng logic custom, không dùng Laravel Breeze, với login/logout thủ công và validation qua service.

## 2. Lý thuyết

-   **Guards**: Laravel hỗ trợ multiple guards để phân biệt authentication contexts.
-   **Custom Auth**: Thay vì package, tự implement login logic với validation.
-   Bảo mật: CSRF, session, password hashing.

## 3. Chi tiết kỹ thuật trong chương trình

### Guards Setup

-   Trong `config/auth.php`, định nghĩa guards 'web' và 'admin' dùng cùng provider 'users' nhưng middleware khác nhau.

```php
// config/auth.php
'guards' => [
    'web' => ['driver' => 'session', 'provider' => 'users'],
    'admin' => ['driver' => 'session', 'provider' => 'users'],
],
```

### Client Authentication (Guard 'web')

-   Controller: `App\Http\Controllers\Client\AuthController`
-   Login: So sánh password plain (theo yêu cầu học tập), check role 'customer'.

```php
public function login(Request $request) {
    $request->validate([
        'email' => 'required|email',
        'password' => 'required',
    ]);
    $user = User::where('email', $request->email)->first();
    if ($user && $user->password === $request->password && $user->role === 'customer') {
        Auth::guard('web')->login($user);
        return redirect()->route('home');
    }
    return back()->withErrors(['login' => 'Invalid credentials']);
}
```

-   Logout: Invalidate session, regenerate token.

```php
public function logout(Request $request) {
    Auth::guard('web')->logout();
    $request->session()->invalidate();
    $request->session()->regenerateToken();
    return redirect()->route('home');
}
```

-   Routes: `Route::post('/logout', [AuthController::class, 'logout'])->middleware('auth:web');`

### Admin Authentication (Guard 'admin')

-   Controller: `App\Http\Controllers\Admin\AuthController`
-   Login: Sử dụng `AdminValidationService` để validate admin credentials.

```php
public function login(Request $request) {
    $validation = AdminValidationService::validateAdminCredentials($request->email, $request->password);
    if ($validation['valid']) {
        Auth::guard('admin')->login($validation['user']);
        return redirect()->route('admin.dashboard');
    }
    return back()->withErrors(['login' => $validation['message']]);
}
```

-   Logout: Tương tự client nhưng guard 'admin'.

```php
public function logout(Request $request) {
    Auth::guard('admin')->logout();
    $request->session()->invalidate();
    $request->session()->regenerateToken();
    return redirect()->route('admin.login');
}
```

-   Routes: Trong middleware group với `CheckAdmin`.

### AdminValidationService

-   Service để validate admin user và credentials.

```php
class AdminValidationService {
    public static function validateAdminCredentials($email, $password) {
        $admin = User::where('email', $email)->where('role', 'admin')->first();
        if (!$admin || $admin->password !== $password) {
            return ['user' => null, 'valid' => false, 'message' => 'Invalid'];
        }
        return ['user' => $admin, 'valid' => true, 'message' => ''];
    }
}
```

### Bảo mật

-   CSRF: Tất cả forms dùng `@csrf`.
-   Session: Lưu trong file/database, secure cookies trên production.
-   Middleware: `auth:web` và `CheckAdmin` bảo vệ routes.

Authentication custom giúp kiểm soát chặt chẽ cho 2 user types khác nhau.


