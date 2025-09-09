# User story 5: Route

## Route là gì ?

Route (định tuyến) là bảng hướng dẫn: mỗi (URL + HTTP METHOD) sẽ được chuyển tới đúng nơi xử lý. Bạn có thể hình dung nó giống quầy lễ tân trong một tòa nhà – nhận yêu cầu và chỉ bạn tới đúng phòng (controller). Nói ngắn gọn: (URL + METHOD) → (Controller / Closure).

Ví dụ đơn giản:

```php
Route::get('/hello', function() { return 'Xin chào'; });
```

Ví dụ dùng Controller + đặt tên:

```php
Route::get('/products/{id}', [ProductController::class,'show'])->name('products.show');
```

## Các điểm chính

1. HTTP method: `get` (lấy dữ liệu), `post` (gửi form/tạo), `put`/`patch` (cập nhật), `delete` (xóa).
2. Tham số động: `{id}` trong URL tự map vào tham số hàm.
3. Named route: Gắn “nhãn” giúp gọi bằng `route()` thay vì viết chuỗi URL → dễ bảo trì.
4. Middleware: Lớp lọc/bảo vệ chạy trước (auth, throttle...).
5. Gom nhóm: `prefix`, `name`, `middleware` giúp tránh lặp khi có nhiều route cùng ngữ cảnh.


----------------------------------------------------------------------------------------

# User story 6: Controller

## Controller là gì?

Controller là “người điều phối”: nhận request (từ route), gọi Model / Service để xử lý nghiệp vụ, sau đó trả về phản hồi (View / JSON / redirect). Mục tiêu: giữ route gọn, gom logic theo chủ đề và tạo điểm mở rộng sạch sẽ.

Ví dụ :

```php
class ProductController extends Controller {
    public function index() { return view('products.index'); }
    public function show($id) { return Product::findOrFail($id); }
}
```

Khai báo route:

```php
Route::get('/products', [ProductController::class,'index']);
Route::get('/products/{id}', [ProductController::class,'show']);
```

## Các điểm chính

1. Gom nhóm logic theo resource (UserController, TourController...).
2. Route chỉ điều hướng – không viết query/HTML tại route.
3. Dependency Injection: Laravel tự cung cấp `Request`, service custom vào tham số hàm.
4. Middleware cấp controller: đặt trong `__construct()` để áp dụng chung.
5. Giữ mỗi action làm một việc rõ ràng (dễ test / đọc).


-----------------------------------------------------------

# User story 7: View

## View là gì?

View là tầng trình bày: nhận dữ liệu đã chuẩn hóa từ controller rồi tạo HTML cho trình duyệt. View không nên tự truy vấn DB hay chứa nghiệp vụ phức tạp – điều đó giúp thay đổi giao diện mà không ảnh hưởng logic.

Ví dụ :

```blade
<!-- resources/views/products/index.blade.php -->
<h1>Danh sách sản phẩm</h1>
<ul>
    @foreach($products as $p)
        <li>{{ $p->name }} - {{ number_format($p->price) }} VND</li>
    @endforeach
</ul>
```

Controller cung cấp dữ liệu:

```php
public function index() {
    $products = Product::all();
    return view('products.index', compact('products'));
}
```

## Các điểm chính

1. Layout tái sử dụng: `@extends()` + `@section()`.
2. Escape mặc định: `{{ }}` an toàn XSS; `{!! !!}` chỉ khi tin tưởng nguồn.
3. Tái sử dụng: `@include`, components cho các khối lặp.
4. Phân trang: `{{ $list->links() }}` tạo sẵn HTML.
5. Giảm logic: Chuẩn bị dữ liệu đầy đủ ở controller (ví dụ format số, gắn cờ trạng thái).

