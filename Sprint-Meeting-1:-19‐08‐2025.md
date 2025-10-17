# User story 1: Module 1 - Giới thiệu PHP


## 1.1 Giới thiệu PHP

**PHP (Hypertext Preprocessor)** là ngôn ngữ lập trình phía server (server‑side) phổ biến để phát triển ứng dụng web. Một số điểm chính:

- Được thiết kế để nhúng vào HTML và xử lý request trên server.
- Thường chạy trong ngăn xếp LAMP/LEMP (Linux, Apache/Nginx, MySQL/MariaDB, PHP).
- Phiên bản hiện đại (PHP 7, PHP 8) có hiệu năng tốt, hỗ trợ kiểu tường minh, arrow functions, match expression...
- Laravel là một framework PHP hiện đại dựa trên nhiều đặc tính của PHP và khuyến khích lập trình theo mô hình MVC.


## 1.2 Cú pháp PHP

### Thẻ mở / đóng

- Dùng thẻ đầy đủ: `<?php ... ?>` (khuyến nghị).
- Short echo: `<?= $var ?>` tương đương `<?php echo $var ?>` (an toàn, bật theo mặc định).
- Tránh dùng `<? ... ?>` (short open tag) vì có thể bị tắt trong cấu hình.

### Biến và kiểu cơ bản

- Biến bắt đầu bằng dấu `$`, phân biệt hoa thường: `$name` ≠ `$Name`.
- Kiểu: `int`, `float`, `string`, `bool`, `array`, `object`, `null`, `resource`.

```php
<?php
$age = 25; // int
$name = "An"; // string
$isActive = true; // boolean
$items = ["apple", "banana"]; // array

echo "Tên: $name, tuổi: $age"; // chuỗi nội suy
echo 'Tên: ' . $name . ', tuổi: ' . $age; // nối chuỗi với .

var_dump($items);
print_r($items);
```

### Comment

```php
// comment 1 dòng
/* comment nhiều dòng */
# cũng comment 1 dòng
```

### Heredoc & Nowdoc (dạng chuỗi nhiều dòng)

```php
$text = <<<EOT
Dòng 1
Dòng 2: $name
EOT;

$raw = <<<'EOT'
Dòng raw, biến không nội suy: $name
EOT;
```

---

## 1.3 Cấu trúc điều khiển

### If / Else

```php
if ($age >= 18) {
    echo "Người lớn";
} elseif ($age >= 13) {
    echo "Thiếu niên";
} else {
    echo "Trẻ em";
}

// Toán tử 3 ngôi
$status = ($age >= 18) ? 'adult' : 'minor';

// Null coalescing (PHP 7+)
$username = $_GET['user'] ?? 'guest';
```

### Switch

```php
switch ($role) {
    case 'admin':
        echo 'Quản trị';
        break;
    case 'user':
        echo 'Người dùng';
        break;
    default:
        echo 'Khác';
}

// PHP 8: match expression
$result = match ($status) {
    'ok' => 'Thành công',
    'error' => 'Lỗi',
    default => 'Không rõ',
};
```

### Vòng lặp

```php
// for
for ($i = 0; $i < 5; $i++) {
    echo $i;
}

// while
$i = 0;
while ($i < 5) {
    echo $i++;
}

// do-while
do {
    echo "thực hiện ít nhất 1 lần";
} while (false);

// foreach
$fruits = ['apple', 'banana'];
foreach ($fruits as $index => $fruit) {
    echo "$index - $fruit";
}
```


---

## 1.4 Hàm

### Định nghĩa hàm

```php
function sum(int $a, int $b = 0): int {
    return $a + $b;
}

echo sum(2, 3); // 5
```

### Kiểu tham số & kiểu trả về

- PHP hỗ trợ type hinting cho scalar (int, string, float, bool), kiểu đối tượng, `array`, `callable`.
- PHP 7.1+ hỗ trợ `nullable` (`?Type`), PHP 8 hỗ trợ `union types`.

```php
function maybeString(?string $s): ?string {
    return $s;
}
```

### Tham số biến động (variadic) & named args (PHP 8)

```php
function addAll(...$numbers) {
    return array_sum($numbers);
}

echo addAll(1,2,3);

// Named args (PHP 8+)
function greet(string $first, string $last) {
  return "Hello $first $last";
}

echo greet(last: 'Nguyen', first: 'An');
```

### Hàm vô danh, arrow function

```php
$mul = function($a, $b) {
    return $a * $b;
};

echo $mul(2,3);

// Arrow (PHP 7.4+)
$sum = fn($a, $b) => $a + $b;
```


## 1.5 Vai trò của PHP trong phát triển ứng dụng web

### 1) Phía server (server-side)
- PHP xử lý logic, truy vấn DB, quản lý phiên (session), xác thực (auth), trả JSON cho frontend.

### 2) Tích hợp cơ sở dữ liệu
- Thông dụng: MySQL/MariaDB, PostgreSQL.
- Dùng PDO hoặc MySQLi. PDO có hỗ trợ prepared statements (khuyến nghị để chống SQL Injection).

**Ví dụ: kết nối và truy vấn an toàn bằng PDO**

```php
<?php
// db.php
$dsn = 'mysql:host=127.0.0.1;dbname=testdb;charset=utf8mb4';
$user = 'dbuser';
$pass = 'dbpass';

try {
    $pdo = new PDO($dsn, $user, $pass, [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    ]);

    $stmt = $pdo->prepare('SELECT * FROM users WHERE email = :email');
    $stmt->execute(['email' => 'an@example.com']);
    $user = $stmt->fetch();
    print_r($user);
} catch (PDOException $e) {
    echo 'Lỗi kết nối: ' . $e->getMessage();
}
```

### 3) Xử lý form và bảo mật cơ bản
- Luôn validate dữ liệu đầu vào.
- Escape dữ liệu khi in ra HTML: `htmlspecialchars($str, ENT_QUOTES, 'UTF-8')` để tránh XSS.
- Dùng prepared statements để tránh SQL injection.
- Dùng `password_hash()` và `password_verify()` để lưu mật khẩu an toàn.
- Sử dụng CSRF token khi xử lý form (framework thường xử lý giúp).

**Ví dụ xử lý form đơn giản**

```php
<!-- form.html -->
<form method="post" action="submit.php">
  <input name="name" />
  <button type="submit">Gửi</button>
</form>

<?php
// submit.php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $name = htmlspecialchars($_POST['name'] ?? '', ENT_QUOTES, 'UTF-8');
  echo "Xin chào, " . $name;
}
```

### 4) PHP và Framework (Laravel)
- Laravel là framework PHP phổ biến.
- Laravel cung cấp: routing, middleware, ORM (Eloquent), templating (Blade), queue, events, authentication.
- Khi biết PHP cơ bản, học Laravel sẽ giúp bạn xây app thực tế nhanh hơn.

**Ví dụ route đơn giản trong Laravel (file `routes/web.php`)**

```php
Route::get('/hello', function () {
    return 'Hello, world!';
});
```

**Ví dụ dùng Eloquent**

```php
$user = App\Models\User::find(1);
echo $user->name;
```

### 5) Vai trò thực tế
- Backend cho ứng dụng web.
- Tạo API cho SPA/mobile.
- Xử lý tác vụ nền (queues), gửi email, upload file.

---------------------------------------------------------------
# User story 2:

### 1. **Chường trình demo:**

Tạo file `test.php` trong thư mục dự án `example-app`, tạo các hàm, cấu trúc điều khiển, cú pháp... và chạy file `test.php`

```bash
cd example-app
echo ^<?php > test.php
php test.php
```

```php
<?php


declare(strict_types=1);

// -------------------------
// 1.2 CÚ PHÁP CƠ BẢN
// -------------------------
$name = 'An';           // string
$age  = 25;             // int
$isActive = true;       // bool
$items = ['apple', 'banana']; // array

$interpolated = "Tên: $name, tuổi: $age";       // Nội suy chuỗi
$concatenated  = 'Tên: ' . $name . ', tuổi: ' . $age; // Nối chuỗi

$heredoc = <<<EOT
Ví dụ Heredoc
Tên ở trên: $name
EOT;

$nowdoc = <<<'EOT'
Ví dụ Nowdoc
Biến không nội suy: $name
EOT;

// -------------------------
// 1.3 CẤU TRÚC ĐIỀU KHIỂN
// -------------------------
function classifyAge(int $age): string
{
    if ($age >= 18) return 'Người lớn';
    if ($age >= 13) return 'Thiếu niên';
    return 'Trẻ em';
}

function demoConditionals(int $age, ?string $user): array
{
    $category = classifyAge($age);
    $status   = ($age >= 18) ? 'adult' : 'minor';       // Ternary
    $username = $user ?? 'guest';                       // Null coalescing
    $matchResult = match ($status) {                    // match expression (PHP 8+)
        'adult' => 'Đủ 18+',
        'minor' => 'Chưa đủ 18',
        default => 'Không rõ'
    };
    return compact('category', 'status', 'username', 'matchResult');
}

function demoLoops(int $n): array
{
    $for = [];
    for ($i = 0; $i < $n; $i++) {
        $for[] = $i;
    }

    $while = [];
    $i = 0;
    while ($i < $n) {
        $while[] = $i++;
    }

    $doWhile = [];
    $j = 0;
    do {
        $doWhile[] = $j;
        $j++;
    } while ($j < $n && $j < 1); // đảm bảo chạy ít nhất 1 lần

    $fruits = ['apple', 'banana'];
    $foreachOut = [];
    foreach ($fruits as $index => $fruit) {
        $foreachOut[] = "$index-$fruit";
    }

    return compact('for', 'while', 'doWhile', 'foreachOut');
}

// -------------------------
// 1.4 HÀM
// -------------------------
function sum(int $a, int $b = 0): int
{
    return $a + $b;
}
function maybeString(?string $s): ?string
{
    return $s;
}
function addAll(int ...$numbers): int
{
    return array_sum($numbers);
}

$mul = function (int $a, int $b): int {
    return $a * $b;
};           // Anonymous function
$sumArrow = fn(int $a, int $b): int => $a + $b;                      // Arrow function

// -------------------------
// ĐỌC THAM SỐ DÒNG LỆNH
// -------------------------
$opts = getopt('', [
    'age::',
    'role::',
    'name::',
    'a::',
    'b::',
    'optional::',
    'numbers::'
]);

// Ghi đè giá trị mặc định nếu người dùng truyền
if (isset($opts['name'])) $name = (string)$opts['name'];
if (isset($opts['age']))  $age  = (int)$opts['age'];

$a = isset($opts['a']) ? (int)$opts['a'] : 2;
$b = isset($opts['b']) ? (int)$opts['b'] : 3;
$optional = $opts['optional'] ?? null; // nullable
$numbersInput = $opts['numbers'] ?? null;
$numbers = [1, 2, 3];
if ($numbersInput) {
    $numbers = array_values(array_filter(array_map('intval', explode(',', $numbersInput)), fn($v) => $v !== 0 || $v === 0));
}

// Chạy các phần demo
$conds = demoConditionals($age, $opts['name'] ?? null);
$loop  = demoLoops(5);
$sumVal = sum($a, $b);
$mulVal = $mul($a, $b);
$sumArrowVal = $sumArrow($a, $b);
$maybeVal = maybeString($optional !== '' ? $optional : null);
$variadic = addAll(...array_merge($numbers, [$a]));

// -------------------------
// IN KẾT QUẢ
// -------------------------
function title(string $t)
{
    echo "\n==== $t ====\n";
}

title('1.2 CÚ PHÁP');
echo "$interpolated\n$concatenated\n";
echo "Heredoc:\n$heredoc\n";
echo "Nowdoc:\n$nowdoc\n";

// var_dump ví dụ
ob_start();
var_dump($items);
$dumpItems = trim(ob_get_clean());
echo "Array items var_dump:\n$dumpItems\n";

// Control structures
title('1.3 CẤU TRÚC ĐIỀU KHIỂN');
echo "Tuổi: $age => {$conds['category']} (status={$conds['status']}, match={$conds['matchResult']}, user={$conds['username']})\n";
echo 'for:      ' . implode(',', $loop['for']) . "\n";
echo 'while:    ' . implode(',', $loop['while']) . "\n";
echo 'do-while: ' . implode(',', $loop['doWhile']) . "\n";
echo 'foreach:  ' . implode(' | ', $loop['foreachOut']) . "\n";

// Functions
title('1.4 HÀM');
echo "sum($a,$b) = $sumVal\n";
echo "mul($a,$b) = $mulVal\n";
echo "arrow sum($a,$b) = $sumArrowVal\n";
echo 'maybeString(optional) = ' . ($maybeVal === null ? 'NULL' : $maybeVal) . "\n";
echo 'addAll(numbers..., a) = ' . $variadic . "\n";


```
### 2. **Kết quả chạy chương trình:**

Kết quả chạy file `test.php`

<img width="70%" height="auto" alt="Screenshot 2025-09-28 233854" src="https://github.com/user-attachments/assets/dfafd42c-70d0-433d-8807-cfa84f5aa640" />