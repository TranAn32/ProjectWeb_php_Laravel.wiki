# User Story 8: Database Model

## Database Model là gì?

Trong **Laravel**, *Model* là một lớp (class) dùng để tương tác với bảng dữ liệu trong cơ sở dữ liệu (database). Mỗi model thường ánh xạ tới **một bảng** trong database, giúp lập trình viên:

- Thực hiện các truy vấn (SELECT, INSERT, UPDATE, DELETE) một cách dễ dàng mà không cần viết SQL thủ công.
- Quản lý **quan hệ** giữa các bảng (ví dụ: one-to-many, many-to-many, belongsTo...).
- Định nghĩa các **quy ước đặc biệt** như: tên bảng, khóa chính, timestamp.
- Tách biệt rõ ràng giữa **business logic** và **cấu trúc dữ liệu**, giúp mã nguồn dễ bảo trì.

## Quy ước trong chương trình

-   **Tên bảng**: số nhiều, viết hoa đầu (Users, Tours, Categories).
-   **Khóa chính**: Không dùng `id` mặc định, dùng `userID`, `tourID`, v.v.
-   **Khai báo trong model**:
    ```php
    protected $table = 'Users';
    protected $primaryKey = 'userID';
    ```

## Các bảng chính

### 1. Users

-   **Cột**: userID (PK), username, email, password, phone_number, address, gender, role, status.
-   **Model**:
    ```php
    class User extends Authenticatable {
        protected $table = 'users';
        protected $primaryKey = 'user_id';
        protected $fillable = ['username', 'email', 'password', 'phone_number', 'address', 'gender', 'role', 'status'];
        public function getNameAttribute() { return $this->username; }
        public function bookings() { return $this->hasMany(Booking::class, 'user_id', 'user_id'); }
    }
    ```

### 2. Categories

-   **Cột**: categoryID (PK), categoryName, description, type, imageURL, slug, status, sort_order.
-   **Model**:
    ```php
    class Category extends Model {
        protected $table = 'categories';
        protected $primaryKey = 'categoryID';
        protected $fillable = ['categoryName', 'description', 'type', 'imageURL', 'slug', 'status', 'sort_order'];
        public function getNameAttribute() { return $this->categoryName; }
        public function tours() { return $this->hasMany(Tour::class, 'categoryID', 'categoryID'); }
    }
    ```

### 3. Tours

-   **Cột**: tourID (PK), categoryID (FK), title, description, image_path, images (JSON), prices (JSON), itinerary (JSON), pickupPoint, departurePoint, destinationPoint, hotels (JSON), status.
-   **Model**:
    ```php
    class Tour extends Model {
        protected $table = 'tours';
        protected $primaryKey = 'tourID';
        protected $fillable = ['categoryID', 'title', 'description', 'image_path', 'images', 'prices', 'itinerary', 'pickupPoint', 'departurePoint', 'destinationPoint', 'hotels', 'status'];
        protected $casts = ['images' => 'array', 'prices' => 'array', 'itinerary' => 'array', 'hotels' => 'array'];
        public function getNameAttribute() { return $this->title; }
        public function getImagePathAttribute($value) { /* logic xử lý ảnh */ }
        public function category() { return $this->belongsTo(Category::class, 'categoryID', 'categoryID'); }
        public function bookings() { return $this->hasMany(Booking::class, 'tour_id', 'tourID'); }
    }
    ```

### 4. Bookings

-   **Cột**: booking_id (PK), tour_id (FK), user_id (FK), booking_date, departure_date, num_adults, num_children, total_price, status, payment_status, special_request, pickup_point, phone_number.
-   **Model**:
    ```php
    class Booking extends Model {
        protected $table = 'bookings';
        protected $primaryKey = 'booking_id';
        protected $fillable = ['tour_id', 'user_id', 'booking_date', 'departure_date', 'num_adults', 'num_children', 'total_price', 'status', 'payment_status', 'special_request', 'pickup_point', 'phone_number'];
        public function tour() { return $this->belongsTo(Tour::class, 'tour_id', 'tourID'); }
        public function user() { return $this->belongsTo(User::class, 'user_id', 'user_id'); }
    }
    ```

---

# User Story 9: Migration

## Migration là gì?

**Migration** trong Laravel là cơ chế định nghĩa và thay đổi cấu trúc database bằng code PHP, thay vì SQL thủ công. Giống "version control" cho database.

## Lệnh Migration thường dùng

-   `php artisan make:migration create_users_table` → tạo migration mới.
-   `php artisan migrate` → chạy migrations chưa thực hiện.
-   `php artisan migrate:rollback` → quay lại migration gần nhất.
-   `php artisan migrate:fresh` → xóa DB và migrate lại.

## Code Migration trong chương trình

### Migration Users

```php
return new class extends Migration {
    public function up(): void {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('user_id');
            $table->string('username', 50)->unique();
            $table->string('email', 100)->unique();
            $table->string('password', 100);
            $table->string('phone_number', 20)->nullable();
            $table->string('address', 200)->nullable();
            $table->enum('gender', ['Male', 'Female', 'Other'])->nullable();
            $table->enum('role', ['admin', 'staff', 'customer'])->default('customer');
            $table->enum('status', ['Active', 'Inactive'])->default('Active');
            $table->timestamp('created_at')->useCurrent();
            $table->timestamp('updated_at')->useCurrent()->useCurrentOnUpdate();
        });
    }
    public function down(): void { Schema::dropIfExists('users'); }
};
```

### Migration Categories

```php
return new class extends Migration {
    public function up(): void {
        Schema::create('categories', function (Blueprint $table) {
            $table->increments('categoryID');
            $table->string('categoryName', 100);
            $table->text('description')->nullable();
            $table->enum('type', ['domestic', 'international'])->default('domestic');
            $table->string('imageURL', 255)->nullable();
            $table->string('slug', 150)->unique()->nullable();
            $table->enum('status', ['Active', 'Inactive'])->default('Active');
            $table->integer('sort_order')->default(0);
            $table->timestamps();
        });
    }
    public function down(): void { Schema::dropIfExists('categories'); }
};
```

### Migration Tours

```php
return new class extends Migration {
    public function up(): void {
        Schema::create('tours', function (Blueprint $table) {
            $table->increments('tourID');
            $table->unsignedInteger('categoryID');
            $table->string('title');
            $table->text('description');
            $table->string('image_path')->nullable();
            $table->json('images')->nullable();
            $table->json('prices')->nullable();
            $table->json('itinerary')->nullable();
            $table->string('pickupPoint')->nullable();
            $table->string('departurePoint');
            $table->string('destinationPoint')->nullable();
            $table->json('hotels')->nullable();
            $table->enum('status', ['Active', 'Inactive'])->default('Active');
            $table->timestamps();
            $table->foreign('categoryID')->references('categoryID')->on('categories')->onDelete('cascade');
        });
    }
    public function down(): void { Schema::dropIfExists('tours'); }
};
```

### Migration Bookings

```php
return new class extends Migration {
    public function up(): void {
        Schema::create('bookings', function (Blueprint $table) {
            $table->increments('booking_id');
            $table->unsignedInteger('tour_id');
            $table->unsignedInteger('user_id');
            $table->timestamp('booking_date')->useCurrent();
            $table->date('departure_date');
            $table->integer('num_adults');
            $table->integer('num_children')->default(0);
            $table->decimal('total_price', 12, 2)->nullable();
            $table->enum('status', ['Pending', 'Confirmed', 'Cancelled'])->default('Pending');
            $table->enum('payment_status', ['Unpaid', 'Paid', 'Refunded'])->default('Unpaid');
            $table->text('special_request')->nullable();
            $table->string('pickup_point')->nullable();
            $table->string('phone_number')->nullable();
            $table->foreign('tour_id')->references('tourID')->on('tours')->onDelete('cascade');
            $table->foreign('user_id')->references('user_id')->on('users')->onDelete('cascade');
        });
    }
    public function down(): void { Schema::dropIfExists('bookings'); }
};
```

---

# User Story 10: Eloquent ORM

## Eloquent ORM là gì?

**Eloquent ORM** là hệ thống ORM tích hợp Laravel, cung cấp Active Record pattern để tương tác database qua code PHP hướng đối tượng.

## Đặc điểm chính

-   Mapping model ↔ bảng.
-   Quan hệ: hasOne, hasMany, belongsTo, belongsToMany.
-   Accessors/Mutators xử lý dữ liệu.
-   Truy vấn fluent, expressive.

## Các Model và hàm trong chương trình

### User Model

```php
class User extends Authenticatable {
    protected $table = 'users';
    protected $primaryKey = 'user_id';
    protected $fillable = ['username', 'email', 'password', 'phone_number', 'address', 'gender', 'role', 'status'];
    public function getNameAttribute() { return $this->username; } // Accessor
    public function bookings() { return $this->hasMany(Booking::class, 'user_id', 'user_id'); } // Quan hệ
}
```

**Ví dụ**: `$user->bookings` → lấy tất cả bookings của user.

### Category Model

```php
class Category extends Model {
    protected $table = 'categories';
    protected $primaryKey = 'categoryID';
    protected $fillable = ['categoryName', 'description', 'type', 'imageURL', 'slug', 'status', 'sort_order'];
    public function getNameAttribute() { return $this->categoryName; }
    public function tours() { return $this->hasMany(Tour::class, 'categoryID', 'categoryID'); }
}
```

**Ví dụ**: `$category->tours` → lấy tours thuộc category.

### Tour Model

```php
class Tour extends Model {
    protected $table = 'tours';
    protected $primaryKey = 'tourID';
    protected $casts = ['images' => 'array', 'prices' => 'array', 'itinerary' => 'array', 'hotels' => 'array'];
    public function getNameAttribute() { return $this->title; }
    public function getImagePathAttribute($value) { /* logic xử lý ảnh phức tạp */ }
    public function category() { return $this->belongsTo(Category::class, 'categoryID', 'categoryID'); }
    public function bookings() { return $this->hasMany(Booking::class, 'tour_id', 'tourID'); }
}
```

**Ví dụ**: `$tour->image_path` → accessor trả về URL ảnh đầu tiên từ JSON.

### Booking Model

```php
class Booking extends Model {
    protected $table = 'bookings';
    protected $primaryKey = 'booking_id';
    protected $fillable = ['tour_id', 'user_id', 'booking_date', 'departure_date', 'num_adults', 'num_children', 'total_price', 'status', 'payment_status', 'special_request', 'pickup_point', 'phone_number'];
    public function tour() { return $this->belongsTo(Tour::class, 'tour_id', 'tourID'); }
    public function user() { return $this->belongsTo(User::class, 'user_id', 'user_id'); }
}
```

**Ví dụ**: `$booking->tour->title` → lấy tên tour đã đặt.

## Truy vấn Eloquent thường dùng

-   **Eager Loading**: `Tour::with('category')->get()`
-   **Query**: `Booking::where('status', 'Pending')->get()`
-   **Pagination**: `Tour::paginate(12)`
-   **Quan hệ**: `User::with('bookings')->find(1)`

Eloquent giúp code sạch, bảo mật và dễ maintain.

    protected $hidden = [
        'password',
        'remember_token',
    ];

    // Back-compat accessor: $user->name returns username
    public function getNameAttribute()
    {
        return $this->username;
    }

    // Quan hệ: User hasMany Bookings
    public function bookings()
    {
        return $this->hasMany(Booking::class, 'user_id', 'user_id');
    }

}

````

**Ví dụ sử dụng:**

```php
// Tìm user theo ID
$user = User::find(1);

// Lấy tất cả bookings của user
$bookings = $user->bookings;

// Tạo user mới
$user = User::create([
    'username' => 'john_doe',
    'email' => 'john@example.com',
    'password' => bcrypt('password'),
    'role' => 'customer'
]);

// Query với điều kiện
$activeUsers = User::where('status', 'Active')->get();
````

### 2. Category Model

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Category extends Model
{
    protected $table = 'categories';
    protected $primaryKey = 'categoryID';
    public $timestamps = true;

    protected $fillable = [
        'categoryName',
        'description',
        'type',
        'imageURL',
        'slug',
        'status',
        'sort_order',
    ];

    // Accessor: $category->name returns categoryName
    public function getNameAttribute()
    {
        return $this->categoryName;
    }

    // Accessor: $category->id returns categoryID
    public function getIdAttribute()
    {
        return $this->categoryID;
    }

    // Quan hệ: Category hasMany Tours
    public function tours()
    {
        return $this->hasMany(Tour::class, 'categoryID', 'categoryID');
    }
}
```

**Ví dụ sử dụng:**

```php
// Lấy category với tours
$category = Category::with('tours')->find(1);

// Lấy tên category
$name = $category->name; // sử dụng accessor

// Lấy tất cả tours của category
$tours = $category->tours;

// Tạo category mới
$category = Category::create([
    'categoryName' => 'Du lịch biển',
    'type' => 'domestic',
    'status' => 'Active'
]);
```

### 3. Tour Model

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Tour extends Model
{
    protected $table = 'tours';
    protected $primaryKey = 'tourID';
    public $timestamps = true;

    protected $fillable = [
        'categoryID',
        'title',
        'description',
        'image_path',
        'images',
        'prices',
        'itinerary',
        'pickupPoint',
        'departurePoint',
        'destinationPoint',
        'hotels',
        'status',
    ];

    protected $casts = [
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
        'startDate'  => 'date',
        'endDate'    => 'date',
        'images'     => 'array',
        'prices'     => 'array',
        'itinerary'  => 'array',
        'hotels'     => 'array',
    ];

    // Back-compat accessors
    public function getNameAttribute()
    {
        return $this->title;
    }

    public function getIdAttribute()
    {
        return $this->tourID;
    }

    // Accessor phức tạp cho image_path
    public function getImagePathAttribute($value)
    {
        // Logic xử lý ảnh từ JSON hoặc string
        // ... (code đầy đủ như trong file)
    }

    // Accessors cho giá từ JSON
    public function getPriceAdultAttribute()
    {
        $prices = $this->attributes['prices'] ?? null;
        if ($prices) {
            if (is_string($prices)) $prices = json_decode($prices, true);
            if (is_array($prices) && isset($prices['adult'])) return (float)$prices['adult'];
        }
        return $this->attributes['priceAdult'] ?? null;
    }

    public function getPriceChildAttribute()
    {
        // Tương tự cho child price
    }

    // Quan hệ: Tour belongsTo Category
    public function category()
    {
        return $this->belongsTo(Category::class, 'categoryID', 'categoryID');
    }

    // Quan hệ: Tour hasMany Bookings
    public function bookings()
    {
        return $this->hasMany(Booking::class, 'tour_id', 'tourID');
    }
}
```

**Ví dụ sử dụng:**

```php
// Lấy tour với category và bookings
$tour = Tour::with(['category', 'bookings'])->find(1);

// Lấy giá người lớn
$adultPrice = $tour->priceAdult; // sử dụng accessor

// Lấy đường dẫn ảnh đầu tiên
$image = $tour->image_path; // sử dụng accessor phức tạp

// Lấy category của tour
$category = $tour->category;

// Lấy tất cả bookings của tour
$bookings = $tour->bookings;

// Query tours theo category
$domesticTours = Tour::whereHas('category', function($q) {
    $q->where('type', 'domestic');
})->get();

// Tạo tour mới
$tour = Tour::create([
    'categoryID' => 1,
    'title' => 'Tour Phú Quốc 3 ngày',
    'prices' => json_encode(['adult' => 5000000, 'child' => 3000000]),
    'status' => 'Active'
]);
```

### 4. Booking Model

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Booking extends Model
{
    protected $table = 'bookings';
    protected $primaryKey = 'booking_id';
    public $timestamps = false;

    protected $fillable = [
        'tour_id',
        'user_id',
        'booking_date',
        'departure_date',
        'num_adults',
        'num_children',
        'total_price',
        'status',
        'payment_status',
        'special_request',
        'pickup_point',
        'phone_number',
    ];

    // Quan hệ: Booking belongsTo Tour
    public function tour()
    {
        return $this->belongsTo(Tour::class, 'tour_id', 'tourID');
    }

    // Quan hệ: Booking belongsTo User
    public function user()
    {
        return $this->belongsTo(User::class, 'user_id', 'user_id');
    }
}
```

**Ví dụ sử dụng:**

```php
// Lấy booking với tour và user
$booking = Booking::with(['tour', 'user'])->find(1);

// Lấy thông tin tour đã đặt
$tour = $booking->tour;
$tourName = $tour->title;

// Lấy thông tin user đã đặt
$user = $booking->user;
$userName = $user->username;

// Query bookings theo status
$pendingBookings = Booking::where('status', 'Pending')->get();

// Tạo booking mới
$booking = Booking::create([
    'tour_id' => 1,
    'user_id' => 1,
    'num_adults' => 2,
    'total_price' => 10000000,
    'status' => 'Pending'
]);
```

## Các truy vấn Eloquent thường dùng trong chương trình

### 1. Eager Loading (Nạp trước quan hệ)

```php
// Nạp tours với category
$tours = Tour::with('category')->get();

// Nạp bookings với tour và user
$bookings = Booking::with(['tour', 'user'])->get();

// Nạp nested relationships
$tours = Tour::with(['category', 'bookings.user'])->get();
```

### 2. Query Builder

```php
// Lọc tours theo category type
$domesticTours = Tour::whereHas('category', function($q) {
    $q->where('type', 'domestic');
})->get();

// Lọc bookings theo user và status
$userBookings = Booking::where('user_id', 1)
    ->where('status', 'Confirmed')
    ->orderBy('booking_date', 'desc')
    ->get();

// Đếm số lượng
$totalBookings = Booking::where('status', 'Pending')->count();
```

### 3. Mutators và Accessors

```php
// Accessor: tự động format dữ liệu khi truy xuất
public function getNameAttribute() {
    return $this->username; // User model
}

public function getImagePathAttribute($value) {
    // Logic phức tạp xử lý ảnh trong Tour model
}

// Mutator: xử lý dữ liệu trước khi lưu
public function setPasswordAttribute($value) {
    $this->attributes['password'] = bcrypt($value);
}
```

### 4. Quan hệ và Eager Loading Constraints

```php
// Lấy categories có tours active
$categories = Category::with(['tours' => function($q) {
    $q->where('status', 'Active');
}])->get();

// Lấy users có bookings trong tháng này
$users = User::with(['bookings' => function($q) {
    $q->whereMonth('booking_date', now()->month);
}])->get();
```

### 5. Pagination

```php
// Phân trang tours
$tours = Tour::paginate(12); // 12 tours per page

// Phân trang với relationships
$tours = Tour::with('category')->paginate(10);
```

### 6. Scopes (Query Scopes)

```php
// Trong Tour model
public function scopeActive($query) {
    return $query->where('status', 'Active');
}

public function scopeDomestic($query) {
    return $query->whereHas('category', function($q) {
        $q->where('type', 'domestic');
    });
}

// Sử dụng
$activeDomesticTours = Tour::active()->domestic()->get();
```

## Lợi ích của Eloquent trong chương trình

1. **Code sạch và dễ đọc**: Thay vì viết SQL phức tạp, sử dụng phương thức chuỗi.
2. **Tự động xử lý quan hệ**: Dễ dàng truy xuất dữ liệu liên quan.
3. **Bảo mật**: Tự động escape SQL injection.
4. **Linh hoạt**: Hỗ trợ JSON fields, casting, accessors.
5. **Performance**: Eager loading tránh N+1 queries.
6. **Maintainable**: Dễ thay đổi logic mà không ảnh hưởng SQL.

Eloquent giúp chương trình WebBookingTravel quản lý dữ liệu tour, booking, user một cách hiệu quả và dễ bảo trì.

## Sơ đồ database của hệ  được tạo bởi 

<img width="1373" height="990" alt="Untitled" src="https://github.com/user-attachments/assets/d809ce0b-39c1-410d-ae5a-310e1190ff2a" />

