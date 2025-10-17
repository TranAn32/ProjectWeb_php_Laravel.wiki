# User story 5: Route

## 1. Route là gì ?

Route (định tuyến) là bảng hướng dẫn: mỗi (URL + HTTP METHOD) sẽ được chuyển tới đúng nơi xử lý. Bạn có thể hình dung nó giống quầy lễ tân trong một tòa nhà – nhận yêu cầu và chỉ bạn tới đúng phòng (controller). Nói ngắn gọn: (URL + METHOD) → (Controller / Closure).

Ví dụ đơn giản:

```php
Route::get('/hello', function() { return 'Xin chào'; });
```

## Các điểm chính

1. HTTP method: `get` (lấy dữ liệu), `post` (gửi form/tạo), `put`/`patch` (cập nhật), `delete` (xóa).
2. Tham số động: `{id}` trong URL tự map vào tham số hàm.
3. Named route: Gắn "nhãn" giúp gọi bằng `route()` thay vì viết chuỗi URL → dễ bảo trì.
4. Middleware: Lớp lọc/bảo vệ chạy trước (auth, throttle...).
5. Gom nhóm: `prefix`, `name`, `middleware` giúp tránh lặp khi có nhiều route cùng ngữ cảnh.

## 2. Code

```php
// Định nghĩa các routes cho client (khách hàng)
// Routes công khai không cần đăng nhập
Route::get('/', [HomeController::class, 'index'])->name('home'); // Trang chủ
Route::get('/home', [HomeController::class, 'index']); // Alias cho trang chủ
Route::get('/tours', [ClientTourController::class, 'index'])->name('client.tours.index'); // Danh sách tours
Route::get('/tours/{id}', [ClientTourController::class, 'show'])->name('client.tours.show'); // Chi tiết tour
Route::get('/category/{category}', [ClientTourController::class, 'category'])->name('client.tours.category'); // Tours theo danh mục

// Routes yêu cầu đăng nhập (middleware auth:web)
Route::middleware(['auth:web'])->group(function () {
    Route::get('/booking', [ClientTourController::class, 'index']); // Truy cập danh sách tours qua /booking (legacy)
});

Route::middleware(['auth:web'])->group(function () {
    Route::get('/bookings', [ClientBookingController::class, 'index'])->name('client.bookings.index'); // Danh sách bookings của user
    Route::get('/booking/create', [ClientBookingController::class, 'create'])->name('client.booking'); // Form tạo booking
    Route::post('/booking', [ClientBookingController::class, 'store'])->name('client.booking.store'); // Lưu booking mới
    Route::patch('/bookings/{id}/cancel', [ClientBookingController::class, 'cancel'])->name('client.bookings.cancel'); // Hủy booking
});
```

## 3. Demo

khi truy cập router `/home` hoặc `/` chương trình sẽ chuyển người dùng đến giao diện trang `home`:

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/6622e0aa-b154-4d16-810b-eb6b876ca547" />

---

# User story 6: Controller

## Controller là gì?

Controller là **người điều phối**: nhận request (từ route), gọi Model / Service để xử lý nghiệp vụ, sau đó trả về phản hồi (View / JSON / redirect). Mục tiêu: giữ route gọn, gom logic theo chủ đề và tạo điểm mở rộng sạch sẽ.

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

## 2. Code

```php
<?php

namespace App\Http\Controllers\Client; // Namespace cho controllers phía client

use App\Http\Controllers\Controller; // Import base Controller
use App\Models\Tour; // Model Tour
use App\Models\Category; // Model Category

class TourController extends Controller
{
    public function index() // Method hiển thị danh sách tours
    {
        $query = Tour::with('category')->where('status', 'published'); // Query tours đã publish, load category
        // Filtering logic for departure, type, category, keyword... // Logic lọc theo điểm khởi hành, loại tour, danh mục, từ khóa
        // ... (additional filtering code) // Code lọc bổ sung
        $tours = $query->orderByDesc('tourID')->paginate(12); // Sắp xếp theo ID giảm dần, phân trang 12 items
        $departures = Tour::where('status', 'published')->distinct()->pluck('departurePoint'); // Lấy danh sách điểm khởi hành duy nhất
        $filterCategories = Category::select('categoryID', 'categoryName')->get(); // Lấy danh sách categories cho bộ lọc
        $data = compact('tours', 'departures', 'filterCategories'); // Gom dữ liệu vào array
        return view('client.tours.tours', $data); // Trả về view với dữ liệu
    }
}
```

---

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

## 2. Code

```blade
@extends('client.layouts.app') {{-- Kế thừa layout chính cho client --}}
@section('content') {{-- Bắt đầu section content --}}
    <div class="container-fluid py-4"> {{-- Container chính với padding --}}
        <div class="row">
            <div class="col-12">
                <h1 class="h3 mb-4 text-primary">Danh sách Tour</h1> {{-- Tiêu đề trang --}}

                {{-- Form bộ lọc tours --}}
                <form method="GET" action="{{ route('client.tours.index') }}" class="mb-4">
                    {{-- Các trường input cho tìm kiếm và lọc --}}
                </form>

                {{-- Danh sách tours --}}
                <div class="row g-4">
                    @forelse($tours as $tour) {{-- Lặp qua danh sách tours --}}
                        <div class="col-lg-4 col-md-6">
                            <div class="tour-card"> {{-- Card hiển thị tour --}}
                                <div class="tour-thumb"> {{-- Phần hình ảnh --}}
                                    <img src="{{ asset('storage/' . $tour->image_path) }}" alt="{{ $tour->title }}"> {{-- Hiển thị ảnh tour --}}
                                    <div class="tour-badges"> {{-- Badges cho loại tour --}}
                                        @if($tour->tourType == 'domestic')
                                            <span class="badge-soft">Trong nước</span> {{-- Badge cho tour trong nước --}}
                                        @endif
                                    </div>
                                </div>
                                <div class="card-body p-3"> {{-- Nội dung card --}}
                                    <h5 class="card-title mb-2">
                                        <a href="{{ route('client.tours.show', $tour->tourID) }}"> {{-- Link đến chi tiết tour --}}
                                            {{ Str::limit($tour->title, 50) }} {{-- Giới hạn tiêu đề --}}
                                        </a>
                                    </h5>
                                    <p class="card-text text-muted small mb-2">{{ Str::limit($tour->description, 100) }}</p> {{-- Mô tả tour --}}
                                    <div class="d-flex justify-content-between align-items-center">
                                        <span class="text-primary fw-bold">{{ number_format($tour->price) }} VND</span> {{-- Giá tour --}}
                                        <a href="{{ route('client.tours.show', $tour->tourID) }}" class="btn btn-sm btn-outline-primary">Xem chi tiết</a> {{-- Nút xem chi tiết --}}
                                    </div>
                                </div>
                            </div>
                        </div>
                    @empty {{-- Nếu không có tours --}}
                        <div class="col-12">
                            <div class="text-center py-5">
                                <h5 class="text-muted">Không tìm thấy tour nào</h5> {{-- Thông báo không có kết quả --}}
                            </div>
                        </div>
                    @endforelse
                </div>

                {{-- Phân trang --}}
                @if($tours->hasPages())
                    <div class="d-flex justify-content-center mt-4">
                        {{ $tours->links() }} {{-- Hiển thị links phân trang --}}
                    </div>
                @endif
            </div>
        </div>
    </div>
@endsection {{-- Kết thúc section content --}}
```

## 3. Demo

Trang hiển thị tour khi truy cập `/tours`, trang sẽ hiển thị toàn bộ tours được Controller cung cấp dữ liệu:

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/4cfa6ca2-3def-438a-b7a4-d3fffb69d715" />




