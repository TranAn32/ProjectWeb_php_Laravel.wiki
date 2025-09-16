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
- cod

### 2. Category

- **Cột chính**:
  - `categoryID` (INT, PK, AUTO_INCREMENT)
  - `categoryName` (VARCHAR)
  - `description` (TEXT, nullable)
  - `created_at`, `updated_at` (TIMESTAMP)

- **Quan hệ**:
  - `Category hasMany Tour`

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


