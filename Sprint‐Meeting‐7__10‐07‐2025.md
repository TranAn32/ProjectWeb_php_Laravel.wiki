# User Story 14: Phát triển RESTful API trong Laravel

### 1. Miêu tả ( What is this ? )
*RESTful API (Representational State Transfer API)* là một **kiến trúc phần mềm** dùng để thiết kế các **dịch vụ web** cho phép **các ứng dụng giao tiếp với nhau** thông qua **giao thức HTTP**.  

Hiểu đơn giản:
> RESTful API là cầu nối giúp **frontend (ứng dụng client)** và **backend (máy chủ Laravel)** trao đổi dữ liệu qua các **điểm cuối (endpoint)** dưới dạng **JSON**.

Laravel hỗ trợ mạnh mẽ cho việc xây dựng RESTful API nhờ vào các công cụ và thành phần sẵn có:

| Thành phần | Mô tả |
|-------------|--------|
| **Route (api.php)** | Định nghĩa các endpoint cho API (ví dụ: `/api/users`, `/api/tours`). |
| **Controller (API Controller)** | Xử lý logic nghiệp vụ cho từng endpoint, thường kế thừa `App\Http\Controllers\Controller`. |
| **Model & Eloquent ORM** | Làm việc với cơ sở dữ liệu dễ dàng và trực quan. |
| **Request & Response** | Laravel cung cấp `Request` để nhận dữ liệu và `Response` để trả về kết quả dưới dạng JSON. |
| **Resource & Resource Collection** | Dùng để **định dạng dữ liệu trả về**, đảm bảo thống nhất cấu trúc API. |
| **Middleware** | Dùng để bảo mật (ví dụ `auth:sanctum`), kiểm tra quyền truy cập, logging,… |

## 2. Code

### Routes API

```php
// routes/api.php
Route::prefix('v1')->group(function () {
    Route::get('tours', [ApiTourController::class, 'index']);
    Route::get('tours/{id}', [ApiTourController::class, 'show']);
    Route::get('tours/destinations', [ApiTourController::class, 'destinations']);
    Route::get('tours/departure-points', [ApiTourController::class, 'departurePoints']);
    Route::get('categories', [ApiCategoryController::class, 'index']);
});
```

### GET API để lấy danh sách tours

```php
// App\Http\Controllers\Api\TourController
public function index()
{
    return response()->json($this->service->paginateWithRelations());
}
```

### GET API để lấy tour cụ thể

```php
public function show(int $id)
{
    $tour = $this->service->findDetailed($id);
    abort_if(!$tour, 404);
    return response()->json($tour);
}
```

### GET API để lấy destinations

```php
public function destinations()
{
    return response()->json($this->service->destinations());
}
```

## 3. Demo

Truy cập `http://127.0.0.1:8000/api/v1/tours` trả về JSON danh sách tours với pagination.


<img width="1862" height="578" alt="image" src="https://github.com/user-attachments/assets/e3126fd5-5b9d-47d8-9f70-1bcc0af9a1a3" />

---

# User Story 15: API Controller

## 1. Mô tả

API Controllers trong WebBookingTravel xử lý requests từ API endpoints, sử dụng Service để tách logic, trả về JSON responses.

## 2. Code

### ApiTourController

```php
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Services\TourService;

class TourController extends Controller
{
    public function __construct(private TourService $service) {}

    public function index() {
        return response()->json($this->service->paginateWithRelations());
    }

    public function show(int $id) {
        $tour = $this->service->findDetailed($id);
        abort_if(!$tour, 404);
        return response()->json($tour);
    }

    public function destinations() {
        return response()->json($this->service->destinations());
    }

    public function departurePoints() {
        return response()->json($this->service->departurePoints());
    }
}
```

### ApiCategoryController

```php
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Models\Category;

class CategoryController extends Controller
{
    public function index() {
        return response()->json(Category::orderBy('categoryName')->get());
    }
}
```

## 3. Demo

-   `GET /api/v1/tours`: Trả JSON tours với relations.
-   `GET /api/v1/categories`: Trả JSON categories.

<img width="1827" height="566" alt="image" src="https://github.com/user-attachments/assets/4fc5f5c6-e1d0-4ffd-b13f-42e616aec97d" />
