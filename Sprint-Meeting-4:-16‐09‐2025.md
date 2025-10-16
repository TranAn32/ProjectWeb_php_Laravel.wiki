# User Story 8: Database Model

## Database Model là gì?

Trong **Laravel**, *Model* là một lớp (class) dùng để tương tác với bảng dữ liệu trong cơ sở dữ liệu (database). Mỗi model thường ánh xạ tới **một bảng** trong database, giúp lập trình viên:

- Thực hiện các truy vấn (SELECT, INSERT, UPDATE, DELETE) một cách dễ dàng mà không cần viết SQL thủ công.
- Quản lý **quan hệ** giữa các bảng (ví dụ: one-to-many, many-to-many, belongsTo...).
- Định nghĩa các **quy ước đặc biệt** như: tên bảng, khóa chính, timestamp.
- Tách biệt rõ ràng giữa **business logic** và **cấu trúc dữ liệu**, giúp mã nguồn dễ bảo trì.

> **Ví dụ**: Model `User` ánh xạ tới bảng `Users`. Khi gọi `$user->bookings`, Laravel sẽ tự động truy vấn dữ liệu từ bảng `Booking` nhờ quan hệ đã được định nghĩa.

## Quy ước chung

- **Tên bảng**: Dùng dạng số nhiều, viết hoa chữ cái đầu (ví dụ: `Users`, `Tours`, `Categories`).
- **Khóa chính**: Không sử dụng `id` mặc định, mà lần lượt là `userID`, `tourID`, `categoryID`, v.v.
- **Trong model cần khai báo**:
  ```php
  protected $table = 'Users';
  protected $primaryKey = 'userID';
  ```
- Sử dụng `created_at` và `updated_at` làm timestamp mặc định của Laravel.

## Các bảng chính

### 1. Users

- **Cột chính**:
  - `userID` (INT, PK, AUTO_INCREMENT)
  - `userName` (VARCHAR, unique)
  - `password` (VARCHAR, plaintext theo yêu cầu học tập)
  - `email` (VARCHAR, unique)
  - `phoneNumber` (VARCHAR)
  - `address` (TEXT, nullable)
  - `gender` (ENUM: 'Male', 'Female', 'Other')
  - `role` (ENUM: 'admin', 'staff', 'customer', mặc định 'customer')
  - `status` (ENUM: 'Active', 'Inactive')
  - `created_at`, `updated_at` (TIMESTAMP)

- **Đặc điểm**: Bảng này dùng chung cho cả admin, nhân viên và khách hàng (phân biệt bằng cột `role`).
- **Code**:
  ```php
  class User extends Authenticatable
  {
      protected $table = 'Users';
      protected $primaryKey = 'userID';
      public $timestamps = true;

      protected $fillable = [
          'userName',
          'password',
          'email',
          'phoneNumber',
          'address',
          'gender',
          'role',
          'status',
      ];

      protected $hidden = [
          'password',
          'remember_token',
      ];

      public function bookings()
      {
          return $this->hasMany(Booking::class, 'userID', 'userID');
      }
  }
  ```

### 2. Category

- **Cột chính**:
  - `categoryID` (INT, PK, AUTO_INCREMENT)
  - `categoryName` (VARCHAR)
  - `description` (TEXT, nullable)
  - `created_at`, `updated_at` (TIMESTAMP)

- **Quan hệ**:
  - `Category hasMany Tour`
- **Code**:
  ```php
  use Illuminate\Database\Eloquent\Model;

  class Category extends Model
  {
      protected $table = 'Categories';
      protected $primaryKey = 'categoryID';
      public $timestamps = true;

      protected $fillable = [
          'categoryName',
          'description',
      ];

      // Accessor to keep using $category->name in views
      public function getNameAttribute()
      {
          return $this->categoryName;
      }

      // Accessor for $category->id compatibility
      public function getIdAttribute()
      {
          return $this->categoryID;
      }

      public function tours()
      {
          return $this->hasMany(Tour::class, 'categoryID', 'categoryID');
      }
  }
  ```

### 3. Tour

- **Cột chính**:
  - `tourID` (INT, PK, AUTO_INCREMENT)
  - `categoryID` (INT, FK → Category.categoryID)
  - `title` (VARCHAR)
  - `description` (TEXT)
  - `departurePoint` (VARCHAR)
  - `image_path` (JSON hoặc VARCHAR, sử dụng accessor để lấy ảnh đầu tiên)
  - `tourType` (ENUM: 'domestic', 'international')
  - `priceAdult` (DECIMAL)
  - `priceChild` (DECIMAL)
  - `days` (INT)
  - `created_at`, `updated_at` (TIMESTAMP)

- **Quan hệ**:
  - `Tour belongsTo Category`
  - `Tour hasMany Booking`
- **Code**:
  ```php
  use Illuminate\Database\Eloquent\Model;

  class Tour extends Model
  {
      protected $table = 'Tours';
      protected $primaryKey = 'tourID';
      public $timestamps = true;

      protected $fillable = [
          'categoryID',
          'title',
          'description',
          'departurePoint',
          'image_path',
          'tourType',
          'priceAdult',
          'priceChild',
          'days',
      ];

      // Accessor to get first image from image_path
      public function getFirstImageAttribute()
      {
          $images = is_string($this->image_path) ? json_decode($this->image_path, true) : $this->image_path;
          return is_array($images) && !empty($images) ? $images[0] : null;
      }

      // Back-compat accessor for $tour->name
      public function getNameAttribute()
      {
          return $this->title;
      }

      public function category()
      {
          return $this->belongsTo(Category::class, 'categoryID', 'categoryID');
      }

      public function bookings()
      {
          return $this->hasMany(Booking::class, 'tourID', 'tourID');
      }
  }
  ```

### 4. Booking

- **Cột chính**:
  - `bookingID` (INT, PK, AUTO_INCREMENT)
  - `tourID` (INT, FK → Tour.tourID)
  - `userID` (INT, FK → Users.userID)
  - `adultCount` (INT)
  - `childCount` (INT)
  - `totalPrice` (DECIMAL)
  - `status` (ENUM: 'Pending', 'Confirmed', 'Cancelled')
  - `bookingDate` (DATE)
  - `created_at`, `updated_at` (TIMESTAMP)

- **Quan hệ**:
  - `Booking belongsTo User`
  - `Booking belongsTo Tour`
  - `User hasMany Booking`
  - `Tour hasMany Booking`
- **Code**:
  ```php
  use Illuminate\Database\Eloquent\Model;

  class Booking extends Model
  {
      protected $table = 'Bookings';
      protected $primaryKey = 'bookingID';
      public $timestamps = true;

      protected $fillable = [
          'tourID',
          'userID',
          'adultCount',
          'childCount',
          'totalPrice',
          'status',
          'bookingDate',
      ];

      public function tour()
      {
          return $this->belongsTo(Tour::class, 'tourID', 'tourID');
      }

      public function user()
      {
          return $this->belongsTo(User::class, 'userID', 'userID');
      }
  }
  ```
# User Story 9: Migration

## Migration là gì?

- Trong **Laravel Framework**, **Migration** là một cơ chế cho phép **định nghĩa, quản lý và thay đổi cấu trúc cơ sở dữ liệu (Database Schema) bằng mã nguồn PHP** thay vì phải viết các câu lệnh SQL thủ công.

- Migration thường được ví như **“Version Control cho cơ sở dữ liệu”** (giống như Git đối với source code), giúp lập trình viên theo dõi, quản lý, và chia sẻ các thay đổi trong cơ sở dữ liệu một cách dễ dàng, đồng bộ và an toàn.

## Lệnh Migration thường dùng: 

- `php artisan make:migration create_users_table` → tạo file migration mới.

- `php artisan migrate` → chạy tất cả các migration chưa thực hiện.

- `php artisan migrate:rollback` → quay lại migration gần nhất.

- `php artisan migrate:fresh` → xóa toàn bộ DB và migrate lại từ đầu.

- `php artisan migrate:status` → xem trạng thái các migration.

## Code 

**Migration `Tours`:**

```php
return new class extends Migration {
    public function up(): void
    {
        Schema::create('Users', function (Blueprint $table) {
            $table->increments('userID');
            $table->string('userName', 50)->unique();
            $table->string('password', 100);
            $table->string('email', 100)->unique();
            $table->string('phoneNumber', 30)->nullable();
            $table->string('address', 255)->nullable();
            $table->enum('gender', ['Male', 'Female', 'Other'])->nullable();
            $table->enum('role', ['admin', 'staff', 'customer'])->default('customer');
            $table->enum('status', ['Active', 'Inactive'])->default('Active');
            $table->rememberToken();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('Users');
    }
};

```

**Migration `Users`:**

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('userID');
            $table->string('userName', 50)->unique();
            $table->string('password', 100);
            $table->string('email', 100)->unique();
            $table->string('phoneNumber', 20)->nullable();
            $table->string('address', 200)->nullable();
            $table->enum('gender', ['Male', 'Female', 'Other'])->nullable();
            $table->enum('role', ['admin', 'staff', 'customer'])->default('customer');
            $table->enum('status', ['Active', 'Inactive'])->default('Active');
            $table->timestamp('created_at')->useCurrent();
            $table->timestamp('updated_at')->useCurrent()->useCurrentOnUpdate();
        });
    }

    public function down(): void {
        Schema::dropIfExists('users');
    }
};
```

**Migration `Categories`:**

```php 
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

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
            $table->timestamp('created_at')->useCurrent();
            $table->timestamp('updated_at')->useCurrent()->useCurrentOnUpdate();
        });
    }

    public function down(): void {
        Schema::dropIfExists('categories');
    }
};
```

**Migration `Booking`:**

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void {
        Schema::create('bookings', function (Blueprint $table) {
            $table->increments('bookingID');
            $table->unsignedInteger('tourID');
            $table->unsignedInteger('userID');

            $table->timestamp('bookingDate')->useCurrent();
            $table->date('departureDate');

            $table->integer('numAdults');
            $table->integer('numChildren')->default(0);

            $table->decimal('totalPrice', 12, 2)->nullable();
            $table->enum('status', ['Pending', 'Confirmed', 'Cancelled'])->default('Pending');
            $table->enum('paymentStatus', ['Unpaid', 'Paid', 'Refunded'])->default('Unpaid');

            $table->text('specialRequest')->nullable();

            $table->foreign('tourID')
                ->references('tourID')->on('tours')
                ->onUpdate('cascade')
                ->onDelete('cascade');

            $table->foreign('userID')
                ->references('userID')->on('users')
                ->onUpdate('cascade')
                ->onDelete('cascade');
        });
    }

    public function down(): void {
        Schema::dropIfExists('bookings');
    }
};
```

# User Story 10: Eloquent ORM

## Eloquent ORM là gì?

**Eloquent ORM** là **hệ thống Object Relational Mapping (ORM) tích hợp trong Laravel**, cung cấp một lớp **Active Record** để làm việc với cơ sở dữ liệu.

Mỗi **model** Eloquent đại diện cho **một bảng** trong cơ sở dữ liệu, còn mỗi **instance (đối tượng)** của model tương ứng với **một dòng (record)** trong bảng.

Nhờ Eloquent, lập trình viên có thể:

- Truy vấn dữ liệu (SELECT, INSERT, UPDATE, DELETE) thông qua cú pháp hướng đối tượng trong PHP.

- Quản lý và ánh xạ **quan hệ giữa các bảng** (one-to-one, one-to-many, many-to-many, …) dễ dàng.

- Tận dụng cú pháp **expressive, fluent (mạch lạc, dễ đọc)** thay vì phải viết SQL thủ công.

##  Đặc điểm chính

1. **Mapping bảng ↔ model**: mỗi model ánh xạ tới một bảng.

2. **Active Record pattern**: mỗi đối tượng model tương ứng với một bản ghi.

3. **Quan hệ rõ ràng**: hỗ trợ `hasOne`, `hasMany`, `belongsTo`, `belongsToMany`.

4. **Truy vấn mạch lạc**: sử dụng các phương thức thay cho câu lệnh SQL.

5. **Hỗ trợ Mutators & Accessors**: xử lý dữ liệu trước khi lưu hoặc trả về.

6. **Tích hợp với Migration, Seeder, Factory**: dễ dàng xây dựng database hoàn chỉnh.

