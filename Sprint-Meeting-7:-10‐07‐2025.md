## User Story 14: Phát triển Resful API trong laravel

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


### 2. Code

`Get` API để hiển thị một tour cụ thể theo ID

```php
public function show(int $id)
    {
        $tour = $this->service->findDetailed($id);
        abort_if(!$tour, 404);
        return response()->json($tour);
    }
```

`Post` API để login

```php
public function login(Request $request)
    {
        $data = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        // Sử dụng service 
        $result = AdminValidationService::validateAdminCredentials($data['email'], $data['password']);

        if (!$result['valid']) {
            return back()->withErrors(['email' => $result['message']])->onlyInput('email');
        }

        // Tất cả điều kiện OK - cho phép login
        Auth::guard('admin')->login($result['user'], $request->boolean('remember'));
        $request->session()->regenerate();

        return redirect()->intended(route('admin.dashboard'));
    }
```

### 3. Demo

Truy cập đường dẫn `http://127.0.0.1:8000/api/v1/tours` 

<img width="1862" height="578" alt="image" src="https://github.com/user-attachments/assets/e3126fd5-5b9d-47d8-9f70-1bcc0af9a1a3" />


### User Story 15: API controller 

+ Miêu tả

+ code 

+ Demo 