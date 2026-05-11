# 🦅 Swift Cơ Bản — Tổng Hợp Kiến Thức

> Tài liệu học Swift từ cơ bản đến nâng cao, dành cho người mới bắt đầu.

---

## 📑 Mục Lục

1. [Biến & Hằng Số](#1-biến--hằng-số)
2. [Kiểu Dữ Liệu Cơ Bản](#2-kiểu-dữ-liệu-cơ-bản)
3. [String](#3-string)
4. [Tuple](#4-tuple)
5. [Control Flow](#5-control-flow)
6. [Range](#6-range)
7. [Collection](#7-collection)
8. [Function](#8-function)
9. [Closure](#9-closure)
10. [Enum](#10-enum)
11. [Optional](#11-optional)
12. [Struct & Class](#12-struct--class)
13. [Properties & Methods](#13-properties--methods)
14. [Kế Thừa](#14-kế-thừa-inheritance)
15. [Protocol](#15-protocol)
16. [Error Handling](#16-error-handling)
17. [Type Casting](#17-type-casting)
18. [Access Control](#18-access-control)
19. [Lộ Trình Học](#-lộ-trình-học-đề-xuất)

---

## 1. Biến & Hằng Số

| Từ khóa | Ý nghĩa | Thay đổi được? |
|---------|---------|---------------|
| `var` | Biến | ✅ |
| `let` | Hằng số | ❌ |

```swift
var name: String = "Minh"   // biến — có thể thay đổi
let pi: Double = 3.14        // hằng số — không thể thay đổi

var age = 22                 // Swift tự suy ra kiểu (Type Inference)
let city = "HCM"             // Swift suy ra là String
```

> 💡 **Nguyên tắc:** Ưu tiên dùng `let`. Chỉ dùng `var` khi cần thay đổi giá trị.

---

## 2. Kiểu Dữ Liệu Cơ Bản

```swift
var i: Int     = 10          // Số nguyên
var d: Double  = 3.14        // Số thực (64-bit, chính xác hơn)
var f: Float   = 3.14        // Số thực (32-bit)
var b: Bool    = true        // true / false
var s: String  = "Hello"     // Chuỗi ký tự
var c: Character = "A"       // Một ký tự
```

### Chuyển đổi kiểu (Type Conversion)

```swift
let a: Int = 10
let b: Double = Double(a)    // Int → Double
let c: String = String(a)    // Int → String
let d: Int? = Int("123")     // String → Int (trả về Optional)
```

---

## 3. String

### Khởi tạo

```swift
var empty = ""               // chuỗi rỗng
var empty2 = String()        // chuỗi rỗng

// Kiểm tra rỗng
if empty.isEmpty {
    print("Chuỗi rỗng")
}
```

### Chuỗi nhiều dòng

```swift
let multi = """
Dòng 1
Dòng 2
Dòng 3
"""

// Dùng \ để nối dòng (không xuống dòng thật)
let joined = """
Tôi là \
một chuỗi.
"""
// → "Tôi là một chuỗi."
```

### Nối chuỗi

```swift
let s1 = "Hello"
let s2 = " World"
let s3 = s1 + s2             // "Hello World"

var s4 = "look over"
s4 += " there"               // "look over there"
```

### String Interpolation

```swift
let name = "Minh"
let age = 22
print("\(name) năm nay \(age) tuổi")
print("\(3) nhân \(2.5) bằng \(Double(3) * 2.5)")
```

### String là Value Type

```swift
var a = "Hello"
var b = a        // b là bản sao của a
b = "World"
print(a)         // "Hello" — a không bị ảnh hưởng
print(b)         // "World"
```

### Các thao tác thường dùng

```swift
var str = "Hello, Swift!"

print(str.count)                        // 13 — độ dài
print(str.uppercased())                 // "HELLO, SWIFT!"
print(str.lowercased())                 // "hello, swift!"
print(str.contains("Swift"))            // true
print(str.hasPrefix("Hello"))           // true
print(str.hasSuffix("!"))              // true
print(str.replacingOccurrences(of: "Swift", with: "World"))
```

---

## 4. Tuple

Nhóm nhiều giá trị lại thành một đơn vị.

```swift
// Unnamed tuple
var point = (10, 20)
print(point.0)   // 10
print(point.1)   // 20

// Named tuple
var person = (name: "Minh", age: 22)
print(person.name)   // "Minh"
print(person.age)    // 22

// Destructuring
let (x, y) = (10, 20)
print(x)   // 10
print(y)   // 20

// Bỏ qua phần tử
let (_, lastName) = ("Nguyen", "Minh")
print(lastName)   // "Minh"

// Lồng nhau
var data = ("A", "B", ("x", "y"))
print(data.2.0)   // "x"
```

---

## 5. Control Flow

### if / else if / else

```swift
let score = 75

if score >= 90 {
    print("Xuất sắc")
} else if score >= 70 {
    print("Khá")
} else if score >= 50 {
    print("Trung bình")
} else {
    print("Yếu")
}
```

### switch

```swift
let day = "Monday"

switch day {
case "Monday", "Tuesday":
    print("Đầu tuần")
case "Wednesday":
    print("Giữa tuần")
case "Friday":
    print("Cuối tuần rồi!")
default:
    print("Ngày thường")
}

// switch với range
let point = 85
switch point {
case 90...100: print("A")
case 70..<90:  print("B")
case 50..<70:  print("C")
default:       print("F")
}
```

### for / for-in

```swift
// Closed range
for i in 1...5 {
    print(i)   // 1 2 3 4 5
}

// Half-open range
for i in 0..<3 {
    print(i)   // 0 1 2
}

// Bỏ qua biến đếm
for _ in 1...3 {
    print("Lặp!")
}

// Duyệt mảng
let fruits = ["Apple", "Banana", "Orange"]
for fruit in fruits {
    print(fruit)
}

// Duyệt với index
for (index, fruit) in fruits.enumerated() {
    print("\(index): \(fruit)")
}
```

### while / repeat-while

```swift
// while — kiểm tra trước
var count = 0
while count < 3 {
    print(count)
    count += 1
}

// repeat-while — thực thi trước, kiểm tra sau (như do-while)
var n = 0
repeat {
    print(n)
    n += 1
} while n < 3
```

### break / continue

```swift
for i in 1...10 {
    if i == 5 { break }      // dừng vòng lặp
    print(i)                  // in 1 2 3 4
}

for i in 1...5 {
    if i == 3 { continue }   // bỏ qua i = 3
    print(i)                  // in 1 2 4 5
}
```

---

## 6. Range

| Loại | Cú pháp | Ý nghĩa |
|------|---------|---------|
| Closed Range | `1...4` | 1, 2, 3, 4 |
| Half-Open Range | `1..<4` | 1, 2, 3 |
| One-sided (trái) | `..<2` | ..., -1, 0, 1 |
| One-sided (phải) | `2...` | 2, 3, 4, ... |

```swift
// Dùng với Array
let langs = ["Swift", "Java", "C", "PHP"]
print(langs[0...2])       // ["Swift", "Java", "C"]
print(langs[1..<3])       // ["Java", "C"]

// Kiểm tra giá trị trong range
let range = 1...100
print(range.contains(50))  // true
print(range.contains(101)) // false
```

---

## 7. Collection

### Array

```swift
// Khởi tạo
var fruits: [String] = ["Apple", "Banana", "Orange"]
var numbers = [1, 2, 3, 4, 5]
var empty = [Int]()             // mảng rỗng

// Thêm / xóa
fruits.append("Mango")          // thêm cuối
fruits.insert("Kiwi", at: 0)   // thêm vị trí
fruits.remove(at: 1)            // xóa theo index
fruits.removeLast()             // xóa cuối
fruits.removeAll()              // xóa tất cả

// Truy cập
print(fruits[0])                // phần tử đầu
print(fruits.first)             // Optional — phần tử đầu
print(fruits.last)              // Optional — phần tử cuối
print(fruits.count)             // số phần tử
print(fruits.isEmpty)           // có rỗng không

// Duyệt
for fruit in fruits {
    print(fruit)
}

// Tìm kiếm
print(fruits.contains("Apple"))  // true
print(fruits.firstIndex(of: "Banana"))  // Optional(1)

// Sắp xếp
let sorted = fruits.sorted()             // tăng dần
let reversed = fruits.reversed()         // đảo ngược
```

### Dictionary

```swift
// Khởi tạo
var scores: [String: Int] = ["Minh": 90, "An": 85]
var empty = [String: Int]()

// Thêm / cập nhật / xóa
scores["Nam"] = 75                       // thêm mới
scores["Minh"] = 95                      // cập nhật
scores.removeValue(forKey: "An")         // xóa
scores["An"] = nil                       // xóa (cách khác)

// Truy cập
print(scores["Minh"])                    // Optional(95)
print(scores["Minh", default: 0])        // 95 (có giá trị mặc định)

// Duyệt
for (name, score) in scores {
    print("\(name): \(score)")
}

// Keys / Values
print(scores.keys)
print(scores.values)
print(scores.count)
print(scores.isEmpty)
```

### Set

```swift
// Khởi tạo — không trùng, không có thứ tự
var letters: Set<String> = ["A", "B", "C", "A"]
print(letters)   // {"A", "B", "C"} — A chỉ xuất hiện 1 lần

// Thêm / xóa
letters.insert("D")
letters.remove("A")
print(letters.contains("B"))   // true

// Phép toán tập hợp
let a: Set = [1, 2, 3, 4]
let b: Set = [3, 4, 5, 6]

print(a.union(b))              // {1,2,3,4,5,6} — hợp
print(a.intersection(b))       // {3,4} — giao
print(a.subtracting(b))        // {1,2} — hiệu
print(a.symmetricDifference(b))// {1,2,5,6} — hiệu đối xứng
```

---

## 8. Function

### Cơ bản

```swift
// Không tham số, không trả về
func greet() {
    print("Hello!")
}
greet()

// Có tham số & trả về
func add(num1: Int, num2: Int) -> Int {
    return num1 + num2
}
let result = add(num1: 3, num2: 4)   // 7
```

### Default Parameter

```swift
func greet(name: String = "bạn") {
    print("Xin chào \(name)")
}
greet()              // "Xin chào bạn"
greet(name: "Minh") // "Xin chào Minh"
```

### Argument Label

```swift
// Label bên ngoài, tên bên trong
func add(of a: Int, and b: Int) -> Int {
    return a + b
}
add(of: 2, and: 3)

// Bỏ qua label bằng _
func add(_ a: Int, _ b: Int) -> Int {
    return a + b
}
add(2, 3)
```

### Variadic Parameter — Tham số động

```swift
func sum(numbers: Int...) -> Int {
    var total = 0
    for n in numbers { total += n }
    return total
}
sum(numbers: 1, 2, 3)      // 6
sum(numbers: 4, 9, 2, 1)   // 16
```

### inout — Thay đổi biến bên ngoài

```swift
func double(_ n: inout Int) {
    n *= 2
}
var x = 5
double(&x)
print(x)   // 10
```

### Function Overloading

```swift
// Cùng tên, khác tham số — Swift tự chọn đúng hàm
func test() { print("no param") }
func test(value: Int) -> Int { value }
func test(value: String) -> String { value }
func test(value1: Int, value2: Double) -> Double { Double(value1) + value2 }
```

### Hàm trả về nhiều giá trị (dùng Tuple)

```swift
func minMax(array: [Int]) -> (min: Int, max: Int) {
    return (array.min()!, array.max()!)
}

let result = minMax(array: [3, 1, 5, 2])
print(result.min)   // 1
print(result.max)   // 5
```

---

## 9. Closure

Closure là **hàm không tên**, có thể lưu vào biến và truyền như tham số.

```swift
// Cú pháp đầy đủ
{ (parameters) -> ReturnType in
    // body
}

// Không tham số, không trả về
var greet = {
    print("Hello!")
}
greet()

// Có tham số
let greetUser = { (name: String) in
    print("Hey \(name)!")
}
greetUser("Minh")

// Có trả về
let square = { (n: Int) -> Int in
    return n * n
}
print(square(5))   // 25
```

### Trailing Closure & Shorthand

```swift
let numbers = [3, 1, 4, 1, 5, 9]

// Đầy đủ
let sorted1 = numbers.sorted(by: { (a: Int, b: Int) -> Bool in a < b })

// Rút gọn — Swift tự suy ra kiểu
let sorted2 = numbers.sorted(by: { a, b in a < b })

// Trailing closure
let sorted3 = numbers.sorted { a, b in a < b }

// Shorthand argument — $0, $1, ...
let sorted4 = numbers.sorted { $0 < $1 }

// Các hàm hay dùng với closure
let doubled  = numbers.map    { $0 * 2 }        // [6,2,8,2,10,18]
let evens    = numbers.filter { $0 % 2 == 0 }   // [4]
let total    = numbers.reduce(0) { $0 + $1 }     // 23
```

### Capturing Values

```swift
func makeCounter() -> () -> Int {
    var count = 0
    return {
        count += 1      // closure "bắt" biến count từ scope bên ngoài
        return count
    }
}

let counter = makeCounter()
print(counter())   // 1
print(counter())   // 2
print(counter())   // 3
```

---

## 10. Enum

```swift
// Cơ bản
enum Direction {
    case north, south, east, west
}

var dir = Direction.north

switch dir {
case .north: print("Bắc")
case .south: print("Nam")
case .east:  print("Đông")
case .west:  print("Tây")
}
```

### Raw Value — Giá trị gốc

```swift
enum Planet: Int {
    case mercury = 1, venus, earth, mars
}
print(Planet.earth.rawValue)          // 3
print(Planet(rawValue: 2))            // Optional(venus)

enum Color: String {
    case red = "FF0000"
    case green = "00FF00"
    case blue = "0000FF"
}
print(Color.red.rawValue)             // "FF0000"
```

### Associated Value — Giá trị kèm theo

```swift
enum Result {
    case success(String)
    case failure(Int, String)
}

let r1 = Result.success("Thành công!")
let r2 = Result.failure(404, "Không tìm thấy")

switch r1 {
case .success(let message):
    print(message)
case .failure(let code, let message):
    print("Lỗi \(code): \(message)")
}
```

### Enum với Method

```swift
enum Switch {
    case on, off

    mutating func toggle() {
        self = (self == .on) ? .off : .on
    }

    var description: String {
        self == .on ? "Bật" : "Tắt"
    }
}

var light = Switch.off
light.toggle()
print(light.description)   // "Bật"
```

---

## 11. Optional

Biến Optional có thể chứa **giá trị** hoặc **`nil`**.

```swift
var name: String? = nil      // có thể nil
var age: Int? = 25           // có giá trị
```

### Force Unwrap — `!`

```swift
var age: Int? = 25
print(age!)    // 25 ✅

var age: Int? = nil
print(age!)    // 💥 crash — chỉ dùng khi chắc chắn có giá trị
```

### Optional Binding — `if let`

```swift
var username: String? = "Minh"

if let name = username {
    print("Xin chào \(name)")   // vào đây nếu có giá trị
} else {
    print("Không có tên")
}

// Swift 5.7+ shorthand
if let username {
    print("Xin chào \(username)")
}

// Unwrap nhiều cùng lúc
if let first = firstName, let last = lastName, age > 18 {
    print("\(first) \(last)")
}
```

### Guard Let — Thoát sớm

```swift
func showProfile(name: String?, age: Int?) {
    guard let name = name else {
        print("Thiếu tên")
        return                  // bắt buộc thoát
    }
    guard let age = age, age >= 0 else {
        print("Tuổi không hợp lệ")
        return
    }
    // name và age dùng được ở đây
    print("\(name) — \(age) tuổi")
}
```

### Nil Coalescing — `??`

```swift
var city: String? = nil
let result = city ?? "Không rõ"   // "Không rõ"

var score: Int? = 85
print("Điểm: \(score ?? 0)")      // "Điểm: 85"
```

### Optional Chaining — `?.`

```swift
class Person {
    var address: Address?
}
class Address {
    var city: String = "HCM"
    func getZip() -> String { "700000" }
}

let p = Person()
print(p.address?.city)          // nil — không crash
print(p.address?.getZip())      // nil — không crash

p.address = Address()
print(p.address?.city)          // Optional("HCM")
print(p.address?.city ?? "")    // "HCM"
```

### So sánh các cách Unwrap

| Cách | Cú pháp | An toàn | Khi dùng |
|------|---------|---------|----------|
| Force Unwrap | `value!` | ❌ | Chắc chắn không nil |
| `if let` | `if let x = opt` | ✅ | Có 2 nhánh xử lý |
| `guard let` | `guard let x = opt else` | ✅ | Validate, thoát sớm |
| Nil Coalescing | `opt ?? default` | ✅ | Cần giá trị mặc định |
| Optional Chaining | `obj?.prop` | ✅ | Truy cập chuỗi thuộc tính |

---

## 12. Struct & Class

### Struct — Value Type

```swift
struct Point {
    var x: Int
    var y: Int

    // Cần mutating để thay đổi property
    mutating func moveBy(dx: Int, dy: Int) {
        x += dx
        y += dy
    }

    mutating func reset() {
        self = Point(x: 0, y: 0)
    }
}

var p1 = Point(x: 1, y: 2)
var p2 = p1         // copy — p2 là bản sao độc lập
p2.x = 99
print(p1.x)         // 1 — không bị ảnh hưởng
```

### Class — Reference Type

```swift
class Car {
    var speed: Int

    init(speed: Int) {
        self.speed = speed
    }

    deinit {
        print("Car bị hủy")   // tự gọi khi object bị giải phóng
    }
}

var car1 = Car(speed: 60)
var car2 = car1         // cùng tham chiếu — không copy
car2.speed = 100
print(car1.speed)       // 100 — bị ảnh hưởng!

var car3: Car? = Car(speed: 80)
car3 = nil              // "Car bị hủy"
```

### So sánh Struct vs Class

| Tiêu chí | Struct | Class |
|----------|--------|-------|
| Kiểu | Value Type | Reference Type |
| Gán / Truyền | Sao chép (copy) | Tham chiếu (reference) |
| Kế thừa | ❌ | ✅ |
| `deinit` | ❌ | ✅ |
| `mutating` | Cần thiết | Không cần |
| Thread-safe | ✅ | ⚠️ Cần xử lý |
| Conform Protocol | ✅ | ✅ |

> 💡 **Nguyên tắc:** Dùng `struct` làm mặc định. Chỉ dùng `class` khi cần kế thừa hoặc chia sẻ trạng thái.

---

## 13. Properties & Methods

### Stored Property

```swift
class Person {
    var name: String = ""    // stored property
    let id: Int = 0          // constant stored property
}
```

### Computed Property — Tính toán, không lưu

```swift
class Rectangle {
    var width: Double = 0
    var height: Double = 0

    // Chỉ đọc (get)
    var area: Double {
        width * height
    }

    // Có get và set
    var perimeter: Double {
        get { 2 * (width + height) }
        set { width = newValue / 2 - height }
    }
}
```

### Property Observer — Theo dõi thay đổi

```swift
class StepCounter {
    var steps: Int = 0 {
        willSet {
            print("Sắp đổi thành \(newValue)")   // gọi TRƯỚC khi đổi
        }
        didSet {
            print("Vừa đổi từ \(oldValue)")       // gọi SAU khi đổi
            if steps > 10000 { print("Mục tiêu đạt!") }
        }
    }
}
```

### Static Property & Method

```swift
class MathHelper {
    static let pi = 3.14159              // static property — dùng chung

    static func square(_ n: Double) -> Double {   // static method
        return n * n
    }
}

print(MathHelper.pi)               // không cần tạo object
print(MathHelper.square(5))        // 25.0
```

### Instance Method vs Static Method

```swift
class Counter {
    var count = 0

    func increment() {               // instance method — gọi qua object
        count += 1
    }

    static func description() {      // static method — gọi qua class
        print("Đây là Counter")
    }
}

var c = Counter()
c.increment()                        // gọi qua object
Counter.description()                // gọi qua class
```

### Self

```swift
class Marks {
    var score = 0

    func setScore(score: Int) {
        self.score = score    // self.score = property, score = parameter
    }
}
```

---

## 14. Kế Thừa (Inheritance)

```swift
// Superclass (lớp cha)
class Animal {
    var name: String

    init(name: String) {
        self.name = name
    }

    func speak() {
        print("\(name) kêu...")
    }

    func eat() {
        print("\(name) đang ăn")
    }
}

// Subclass (lớp con)
class Dog: Animal {
    var breed: String

    init(name: String, breed: String) {
        self.breed = breed
        super.init(name: name)   // gọi init của lớp cha
    }

    // override — ghi đè method của lớp cha
    override func speak() {
        print("\(name) sủa: Gâu gâu!")
    }

    // Method riêng của Dog
    func fetch() {
        print("\(name) đi lấy bóng")
    }
}

class Cat: Animal {
    override func speak() {
        super.speak()            // gọi method của lớp cha
        print("\(name) kêu: Meo meo!")
    }
}

let dog = Dog(name: "Milo", breed: "Husky")
dog.speak()    // "Milo sủa: Gâu gâu!"
dog.eat()      // "Milo đang ăn" — kế thừa từ Animal
dog.fetch()    // "Milo đi lấy bóng"
```

### final — Ngăn kế thừa / override

```swift
final class Singleton {   // không thể kế thừa
    static let shared = Singleton()
}

class Base {
    final func locked() { }   // không thể override
}
```

---

## 15. Protocol

Protocol định nghĩa **giao kèo** — ai conform thì phải thực hiện.

```swift
protocol Greetable {
    var name: String { get }         // property bắt buộc
    func greet()                     // method bắt buộc
    func bye() -> String
}

// Struct conform Protocol
struct User: Greetable {
    var name: String

    func greet() {
        print("Xin chào, tôi là \(name)")
    }

    func bye() -> String {
        return "Tạm biệt từ \(name)"
    }
}

// Class conform Protocol
class Bot: Greetable {
    var name: String = "Robot"

    func greet() {
        print("Beep boop, tôi là \(name)")
    }

    func bye() -> String { "Bot offline" }
}

// Dùng Protocol như kiểu dữ liệu
let items: [Greetable] = [User(name: "Minh"), Bot()]
for item in items {
    item.greet()
}
```

### Protocol với mutating

```swift
protocol Resettable {
    mutating func reset()
}

struct Score: Resettable {
    var value = 100
    mutating func reset() { value = 0 }    // struct cần mutating
}

class GameScore: Resettable {
    var value = 100
    func reset() { value = 0 }             // class không cần mutating
}
```

### Protocol Extension — Thêm implementation mặc định

```swift
protocol Describable {
    var description: String { get }
}

extension Describable {
    func printDescription() {              // method mặc định cho tất cả
        print(description)
    }
}

struct Product: Describable {
    var description: String = "Sản phẩm A"
    // printDescription() đã có sẵn — không cần viết lại
}

Product().printDescription()
```

---

## 16. Error Handling

### Định nghĩa Error

```swift
enum NetworkError: Error {
    case noConnection
    case timeout
    case serverError(code: Int)
    case invalidData
}
```

### throws & throw

```swift
func fetchData(url: String) throws -> String {
    guard !url.isEmpty else {
        throw NetworkError.invalidData
    }
    guard url.hasPrefix("https") else {
        throw NetworkError.noConnection
    }
    return "Data from \(url)"
}
```

### do-catch

```swift
do {
    let data = try fetchData(url: "https://api.example.com")
    print(data)
} catch NetworkError.noConnection {
    print("Không có kết nối")
} catch NetworkError.serverError(let code) {
    print("Lỗi server: \(code)")
} catch NetworkError.invalidData {
    print("Dữ liệu không hợp lệ")
} catch {
    print("Lỗi không xác định: \(error)")   // bắt tất cả lỗi còn lại
}
```

### try? và try!

```swift
// try? — trả về Optional, nil nếu có lỗi
let data = try? fetchData(url: "")    // nil (không crash)

// try! — crash nếu có lỗi (chỉ dùng khi chắc chắn)
let data2 = try! fetchData(url: "https://api.example.com")
```

---

## 17. Type Casting

### is — Kiểm tra kiểu

```swift
class MediaItem { var name: String; init(name: String) { self.name = name } }
class Movie: MediaItem { var director: String; init(name: String, director: String) { self.director = director; super.init(name: name) } }
class Song: MediaItem  { var artist: String;   init(name: String, artist: String)   { self.artist = artist; super.init(name: name) } }

let item: MediaItem = Movie(name: "Inception", director: "Nolan")

if item is Movie {
    print("Đây là phim")   // ✅ in ra đây
}
if item is Song {
    print("Đây là nhạc")   // không in
}
```

### as? — Downcast an toàn (trả về Optional)

```swift
let library: [MediaItem] = [
    Movie(name: "Inception", director: "Nolan"),
    Song(name: "Shape of You", artist: "Ed Sheeran"),
    Movie(name: "Interstellar", director: "Nolan")
]

for item in library {
    if let movie = item as? Movie {
        print("Phim: \(movie.name), đạo diễn: \(movie.director)")
    } else if let song = item as? Song {
        print("Nhạc: \(song.name), ca sĩ: \(song.artist)")
    }
}
```

### as! — Downcast ép buộc (crash nếu sai)

```swift
let movie = library[0] as! Movie   // chắc chắn là Movie
print(movie.director)
```

### as — Upcast (luôn an toàn)

```swift
let dog = Dog(name: "Milo", breed: "Husky")
let animal: Animal = dog as Animal   // upcast — luôn thành công
```

---

## 18. Access Control

Kiểm soát phạm vi truy cập của code.

```swift
class BankAccount {
    open var ownerPublic: String = ""         // mọi nơi + override ngoài module
    public var owner: String = ""             // mọi nơi
    internal var balance: Double = 0          // trong cùng module (mặc định)
    fileprivate var transactionLog: [String] = [] // trong cùng file
    private var pin: String = "1234"          // chỉ trong class này

    public func deposit(amount: Double) {
        balance += amount
        transactionLog.append("Nạp \(amount)")
    }

    private func validatePin(_ p: String) -> Bool {
        return p == pin
    }
}
```

### Bảng Access Control

| Từ khóa | Phạm vi | Ghi chú |
|---------|---------|---------|
| `open` | Toàn bộ | Override được ngoài module |
| `public` | Toàn bộ | Không override ngoài module |
| `internal` | Trong module | **Mặc định** |
| `fileprivate` | Trong file | Các class cùng file dùng được |
| `private` | Trong block `{ }` | Giới hạn nhất |

> 💡 **Nguyên tắc:** Dùng `private` tối đa, chỉ mở rộng khi cần thiết.

---

## 🗺️ Lộ Trình Học Đề Xuất

```
📦 Bước 1 — Nền tảng
   ├── Kiểu dữ liệu cơ bản (Int, Double, Bool, String)
   ├── Biến & Hằng số (var / let)
   └── Control Flow (if/else, switch, for, while)

📦 Bước 2 — Cấu trúc dữ liệu
   ├── Array
   ├── Dictionary
   ├── Set
   ├── Tuple
   └── Range

📦 Bước 3 — Hàm & Logic
   ├── Function (parameters, return, labels, inout)
   ├── Closure (trailing, shorthand, capturing)
   └── Enum (raw value, associated value)

📦 Bước 4 — Hướng đối tượng
   ├── Struct vs Class (value vs reference)
   ├── Properties (stored, computed, observer, static)
   ├── Methods (instance, static, mutating)
   └── Inheritance & Override

📦 Bước 5 — Swift đặc trưng
   ├── Optional (if let, guard let, ??, ?.)
   ├── Protocol (conform, extension)
   └── Error Handling (throws, do-catch, try?)

📦 Bước 6 — Nâng cao
   ├── Type Casting (is, as?, as!)
   ├── Access Control (private, public, internal)
   ├── Generics
   └── ARC & Memory Management (weak, unowned)
```

---

## 📝 Cheat Sheet Nhanh

```swift
// Biến & Hằng
var x = 10;  let y = 20

// Optional
var n: Int? = nil
let val = n ?? 0                    // nil coalescing
if let n { print(n) }              // optional binding
guard let n else { return }        // guard

// Collection
var arr = [1,2,3];   arr.append(4)
var dict = ["a":1];  dict["b"] = 2
var set: Set = [1,2,3]

// Function
func add(_ a: Int, _ b: Int) -> Int { a + b }

// Closure
let double = { (n: Int) in n * 2 }
[1,2,3].map { $0 * 2 }            // [2,4,6]
[1,2,3].filter { $0 > 1 }         // [2,3]
[1,2,3].reduce(0) { $0 + $1 }     // 6

// Class & Struct
class Ref { var val = 0 }         // reference type
struct Val { var val = 0 }        // value type

// Error
enum E: Error { case bad }
func f() throws { throw E.bad }
let r = try? f()                   // Optional
```

---

*Tài liệu tổng hợp từ Swift Tutorial — Dành cho người mới học Swift*
