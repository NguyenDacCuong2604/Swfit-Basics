# 🏗️ Cấu Trúc Project iOS

> Tài liệu hướng dẫn hiểu rõ cấu trúc một project iOS — dành cho người mới bắt đầu.

---

## 📑 Mục Lục

1. [Tổng Quan Project](#1-tổng-quan-project)
2. [App Entry Point](#2--app-entry-point--cửa-vào-của-app)
3. [File Structure](#3--file-structure--tổ-chức-file)
4. [Assets.xcassets](#4--assetsxcassets--kho-tài-nguyên)
5. [Info.plist](#5--infoplist--hồ-sơ-của-app)
6. [Xcode Project Settings](#6--xcode-project-settings)
7. [Launch Screen](#7--launch-screen--màn-hình-khởi-động)
8. [Schemes & Configurations](#8--schemes--configurations--môi-trường)
9. [Swift Package Manager](#9--swift-package-manager-spm--quản-lý-thư-viện)
10. [Localizable.strings](#10--localizablestrings--đa-ngôn-ngữ)
11. [xcconfig — Cấu Hình Môi Trường](#11--xcconfig--cấu-hình-môi-trường)
12. [Tất Cả Liên Kết Nhau](#12-tất-cả-liên-kết-với-nhau)

---

## 1. Tổng Quan Project

Khi tạo project mới trong Xcode, bạn sẽ thấy cấu trúc như sau:

```
MyApp/
├── MyApp/
│   ├── MyAppApp.swift       ← Cửa vào của app (Entry Point)
│   ├── ContentView.swift    ← Màn hình đầu tiên
│   ├── Assets.xcassets/     ← Kho hình ảnh, màu sắc
│   └── Info.plist           ← Hồ sơ, cấu hình app
├── MyAppTests/              ← Unit Test
└── MyAppUITests/            ← UI Test
```

| Thành phần | Vai trò | Hình dung |
|-----------|---------|-----------|
| **Entry Point** | Cửa vào app | Cửa chính ngôi nhà |
| **File Structure** | Tổ chức code | Các phòng trong nhà |
| **Assets.xcassets** | Kho tài nguyên | Kho đồ dùng |
| **Info.plist** | Cấu hình & quyền | Giấy tờ tùy thân |

---

## 2. 🚪 App Entry Point — Cửa Vào Của App

Đây là **điểm khởi động đầu tiên** khi người dùng bấm mở app.

### SwiftUI (Hiện đại — từ iOS 14+)

```swift
// MyAppApp.swift
import SwiftUI

@main                          // ← đánh dấu "đây là điểm bắt đầu"
struct MyAppApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()      // ← màn hình đầu tiên hiển thị
        }
    }
}
```

| Thành phần | Ý nghĩa |
|-----------|---------|
| `@main` | Báo Swift: *"Chạy struct này đầu tiên khi app khởi động"* |
| `WindowGroup` | Khung cửa sổ chứa toàn bộ app |
| `ContentView()` | Màn hình đầu tiên người dùng nhìn thấy |

---

### UIKit (Cách cũ — vẫn còn dùng nhiều ở dự án thực tế)

```swift
// AppDelegate.swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        // App vừa khởi động xong — setup ban đầu ở đây
        return true
    }
}
```

```swift
// SceneDelegate.swift
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?

    func scene(_ scene: UIScene,
               willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions) {
        // Tạo cửa sổ và hiển thị ViewController đầu tiên
        guard let windowScene = scene as? UIWindowScene else { return }
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = ViewController()
        window?.makeKeyAndVisible()
    }
}
```

> 💡 **SwiftUI** = cách mới, code ít hơn, trực quan hơn.
> **UIKit** = cách cũ, vẫn dùng nhiều ở dự án thực tế.

---

### So sánh SwiftUI vs UIKit Entry Point

| | SwiftUI | UIKit |
|---|---------|-------|
| File chính | `MyAppApp.swift` | `AppDelegate.swift` + `SceneDelegate.swift` |
| Annotation | `@main` trên `struct` | `@main` trên `class` |
| Màn hình đầu | `ContentView()` trong `WindowGroup` | `rootViewController` trong `SceneDelegate` |
| Độ phức tạp | Đơn giản hơn | Nhiều file, nhiều bước hơn |

---

## 3. 📁 File Structure — Tổ Chức File

Không có quy tắc bắt buộc, nhưng có **cấu trúc chuẩn** mọi người hay dùng:

```
MyApp/
├── App/
│   └── MyAppApp.swift            ← Entry point
│
├── Views/                         ← Giao diện (những gì người dùng thấy)
│   ├── Home/
│   │   ├── HomeView.swift
│   │   └── HomeViewModel.swift
│   ├── Profile/
│   │   ├── ProfileView.swift
│   │   └── ProfileViewModel.swift
│   └── Components/               ← UI dùng chung (Button, Card, ...)
│       └── CustomButton.swift
│
├── Models/                        ← Cấu trúc dữ liệu
│   ├── User.swift
│   └── Product.swift
│
├── Services/                      ← Xử lý logic, API, database
│   ├── APIService.swift
│   └── AuthService.swift
│
├── Utils/                         ← Hàm tiện ích dùng chung
│   ├── Extensions.swift
│   └── Constants.swift
│
├── Assets.xcassets/               ← Hình ảnh, màu sắc
└── Info.plist                     ← Cấu hình app
```

### Vai trò từng thư mục

| Thư mục | Chứa gì | Ví dụ |
|---------|---------|-------|
| `Views/` | Giao diện, màn hình | `HomeView`, `LoginView` |
| `Models/` | Cấu trúc dữ liệu | `User`, `Product`, `Order` |
| `Services/` | Gọi API, xử lý logic | `APIService`, `AuthService` |
| `Utils/` | Hàm dùng chung | `Extensions`, `Constants` |
| `Components/` | UI tái sử dụng | `CustomButton`, `LoadingView` |

### Tại sao cần tổ chức tốt?

| Tổ chức kém ❌ | Tổ chức tốt ✅ |
|--------------|--------------|
| Tìm file mất nhiều thời gian | Biết ngay file nào ở đâu |
| Làm nhóm khó phối hợp | Teamwork dễ dàng |
| Sửa một chỗ ảnh hưởng chỗ khác | Độc lập, dễ bảo trì |
| Code trộn lẫn, khó đọc | Rõ ràng, dễ hiểu |

### Ví dụ file Model

```swift
// Models/User.swift
struct User {
    let id: Int
    var name: String
    var email: String
    var avatarURL: String?
}
```

### Ví dụ file Service

```swift
// Services/APIService.swift
class APIService {
    static let shared = APIService()   // Singleton

    func fetchUsers() async throws -> [User] {
        // Gọi API lấy danh sách users
        let url = URL(string: "https://api.example.com/users")!
        let (data, _) = try await URLSession.shared.data(from: url)
        return try JSONDecoder().decode([User].self, from: data)
    }
}
```

---

## 4. 🎨 Assets.xcassets — Kho Tài Nguyên

Nơi chứa **tất cả hình ảnh, icon, màu sắc** của app. Xcode tự động quản lý, bạn không cần lo đường dẫn file.

### Cấu trúc bên trong

```
Assets.xcassets/
├── AppIcon.appiconset/        ← Icon app (nhiều kích cỡ tự động)
├── AccentColor.colorset/      ← Màu chủ đạo toàn app
├── Images/
│   ├── logo.imageset/         ← Logo app
│   ├── banner.imageset/       ← Ảnh banner
│   └── placeholder.imageset/  ← Ảnh placeholder
└── Colors/
    ├── primaryColor.colorset
    ├── secondaryColor.colorset
    └── backgroundColor.colorset
```

### Tại sao dùng Assets thay vì để file ảnh trực tiếp?

```
Không dùng Assets ❌             Dùng Assets ✅
"images/logo@1x.png"    →       "logo"  ← Xcode tự lo kích cỡ
"images/logo@2x.png"    →       "logo"  ← 1x, 2x, 3x tự động
"images/logo@3x.png"    →       "logo"  ← phù hợp từng thiết bị
```

### Image Sets — 1x, 2x, 3x là gì?

| Scale | Thiết bị | Mật độ điểm ảnh |
|-------|---------|-----------------|
| `1x` | iPhone cũ (không dùng nữa) | 163 ppi |
| `2x` | iPhone Retina thông thường | 326 ppi |
| `3x` | iPhone Pro, màn hình cao | 460 ppi |

> 💡 Bạn chỉ cần kéo ảnh vào đúng ô 1x / 2x / 3x, Xcode tự chọn đúng ảnh cho từng thiết bị.

### Cách dùng trong code

```swift
// ── SwiftUI ──────────────────────────────────
// Hình ảnh từ Assets
Image("logo")
    .resizable()
    .frame(width: 100, height: 100)

// Màu từ Assets
Color("primaryColor")
Rectangle().fill(Color("backgroundColor"))

// SF Symbols — icon hệ thống của Apple (miễn phí, hàng nghìn icon)
Image(systemName: "heart.fill")
Image(systemName: "star.circle")
Image(systemName: "person.crop.circle")

// ── UIKit ────────────────────────────────────
// Hình ảnh
let image = UIImage(named: "logo")
imageView.image = UIImage(named: "banner")

// Màu
view.backgroundColor = UIColor(named: "primaryColor")
label.textColor = UIColor(named: "secondaryColor")
```

### AppIcon — Icon App

```
AppIcon.appiconset/
├── icon-20@2x.png     (40x40)    ← Notification
├── icon-20@3x.png     (60x60)    ← Notification
├── icon-29@2x.png     (58x58)    ← Settings
├── icon-29@3x.png     (87x87)    ← Settings
├── icon-60@2x.png    (120x120)   ← Home Screen
├── icon-60@3x.png    (180x180)   ← Home Screen
└── icon-1024.png    (1024x1024)  ← App Store
```

> 💡 Dùng tool như **AppIconGenerator** hoặc **MakeAppIcon** — chỉ cần 1 ảnh 1024x1024, tool tự tạo tất cả kích cỡ.

---

## 5. 📋 Info.plist — Hồ Sơ Của App

File **cấu hình quan trọng nhất** — như "giấy tờ tùy thân" của app, khai báo app là ai, cần quyền gì, hoạt động thế nào.

### Các thông tin cơ bản

| Key | Ý nghĩa | Ví dụ |
|-----|---------|-------|
| `CFBundleName` | Tên hiển thị trên màn hình | `MyApp` |
| `CFBundleIdentifier` | Định danh duy nhất (như CMND) | `com.company.myapp` |
| `CFBundleShortVersionString` | Phiên bản hiển thị | `1.0.0` |
| `CFBundleVersion` | Build number nội bộ | `42` |
| `MinimumOSVersion` | iOS thấp nhất hỗ trợ | `16.0` |
| `UILaunchScreen` | Cấu hình màn hình khởi động | `{}` |

### Dạng XML (thực chất bên trong file)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
    <!-- Tên app -->
    <key>CFBundleName</key>
    <string>MyApp</string>

    <!-- Bundle ID — phải unique trên toàn App Store -->
    <key>CFBundleIdentifier</key>
    <string>com.company.myapp</string>

    <!-- Phiên bản hiển thị cho người dùng -->
    <key>CFBundleShortVersionString</key>
    <string>1.0.0</string>

    <!-- Build number — tăng mỗi lần submit lên App Store -->
    <key>CFBundleVersion</key>
    <string>1</string>

    <!-- iOS thấp nhất hỗ trợ -->
    <key>MinimumOSVersion</key>
    <string>16.0</string>

    <!-- Màn hình launch trắng (mặc định) -->
    <key>UILaunchScreen</key>
    <dict/>
</dict>
</plist>
```

### Khai báo quyền truy cập (Permissions)

Nếu app cần dùng camera, vị trí, microphone... **bắt buộc phải khai báo** ở đây kèm lý do rõ ràng. Apple sẽ **từ chối app** nếu thiếu hoặc lý do không hợp lệ.

```xml
<!-- 📷 Camera -->
<key>NSCameraUsageDescription</key>
<string>We need camera access to let you take profile photos</string>

<!-- 📍 Vị trí khi đang dùng app -->
<key>NSLocationWhenInUseUsageDescription</key>
<string>We use your location to show nearby restaurants</string>

<!-- 📍 Vị trí kể cả khi không dùng app -->
<key>NSLocationAlwaysUsageDescription</key>
<string>We track your location to notify deals nearby</string>

<!-- 🎙️ Microphone -->
<key>NSMicrophoneUsageDescription</key>
<string>We need microphone to record voice messages</string>

<!-- 🖼️ Thư viện ảnh (đọc) -->
<key>NSPhotoLibraryUsageDescription</key>
<string>We need access to your photos to set a profile picture</string>

<!-- 🖼️ Thư viện ảnh (lưu) -->
<key>NSPhotoLibraryAddUsageDescription</key>
<string>We save edited photos to your library</string>

<!-- 📒 Danh bạ -->
<key>NSContactsUsageDescription</key>
<string>We access contacts to help you find friends</string>

<!-- 🔔 Thông báo (xử lý trong code, không cần plist) -->
```

> ⚠️ Người dùng sẽ thấy **đúng đoạn text này** trong hộp thoại xin quyền. Viết rõ ràng, trung thực bằng tiếng Anh (hoặc ngôn ngữ của app).

### Cấu hình thêm hay dùng

```xml
<!-- Cho phép kết nối HTTP (mặc định iOS chặn, chỉ cho HTTPS) -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>

<!-- Hỗ trợ xoay màn hình -->
<key>UISupportedInterfaceOrientations</key>
<array>
    <string>UIInterfaceOrientationPortrait</string>
    <string>UIInterfaceOrientationLandscapeLeft</string>
    <string>UIInterfaceOrientationLandscapeRight</string>
</array>

<!-- Ẩn thanh trạng thái -->
<key>UIStatusBarHidden</key>
<false/>

<!-- Yêu cầu thiết bị có camera -->
<key>UIRequiredDeviceCapabilities</key>
<array>
    <string>camera</string>
</array>
```

---

## 6. ⚙️ Xcode Project Settings

Đây là **bảng điều khiển trung tâm** của project — nơi cấu hình mọi thứ liên quan đến app trước khi build và phát hành.

Mở bằng cách: **Click vào tên project** (file `.xcodeproj`) ở sidebar trái Xcode.

### General — Cấu hình chung

```
App project settings
├── Identity
│   ├── Display Name       ← Tên hiển thị trên màn hình thiết bị
│   ├── Bundle Identifier  ← com.company.appname (phải duy nhất)
│   ├── Version            ← 1.0.0 (người dùng thấy)
│   └── Build              ← 1 (tăng mỗi lần submit App Store)
│
├── Deployment Info
│   ├── iOS Target         ← Phiên bản iOS thấp nhất hỗ trợ
│   ├── iPhone / iPad      ← Hỗ trợ thiết bị nào
│   └── Orientation        ← Portrait / Landscape
│
└── App Icons and Launch Screen
    ├── App Icon           ← Trỏ đến AppIcon trong Assets
    └── Launch Screen      ← File LaunchScreen.storyboard
```

### Signing & Capabilities — Ký và Quyền hạn

```swift
// Signing — Bắt buộc để chạy trên thiết bị thật và submit App Store
Automatically manage signing: ✅ (để Xcode tự lo)
Team:                          Chọn Apple Developer Account
Bundle Identifier:             com.company.appname
Provisioning Profile:          Xcode Managed Profile
```

**Capabilities** — Bật tính năng đặc biệt của Apple:

| Capability | Dùng khi |
|-----------|---------|
| `Push Notifications` | Gửi thông báo đẩy |
| `Sign in with Apple` | Đăng nhập bằng Apple ID |
| `iCloud` | Đồng bộ dữ liệu qua iCloud |
| `In-App Purchase` | Mua hàng trong app |
| `Background Modes` | Chạy nền (location, audio, fetch...) |
| `HealthKit` | Truy cập dữ liệu sức khỏe |
| `Maps` | Tích hợp bản đồ |
| `Game Center` | Leaderboard, Achievements |

> ⚠️ Thêm Capability trong Xcode sẽ tự động cập nhật Provisioning Profile — không cần làm thủ công.

### Build Phases — Các bước build

```
Build Phases (thứ tự thực hiện khi build)
├── 1. Dependencies          ← Build các target phụ thuộc trước
├── 2. Compile Sources       ← Biên dịch tất cả file .swift
├── 3. Link Binary Libraries ← Liên kết các framework/library
├── 4. Copy Bundle Resources ← Copy Assets, Storyboard, plist...
└── 5. Run Script (tuỳ chọn) ← Chạy script tùy chỉnh (SwiftLint, v.v.)
```

---

## 7. 🖼️ Launch Screen — Màn Hình Khởi Động

Màn hình hiển thị **ngay khi bấm mở app**, trước khi ContentView load xong.

### Cách 1: LaunchScreen.storyboard (UIKit / cũ)

Khai báo trong Info.plist:
```xml
<key>UILaunchStoryboardName</key>
<string>LaunchScreen</string>
```

### Cách 2: UILaunchScreen trong Info.plist (iOS 14+)

```xml
<key>UILaunchScreen</key>
<dict>
    <key>UIColorName</key>
    <string>LaunchBackgroundColor</string>

    <key>UIImageName</key>
    <string>LaunchLogo</string>
</dict>
```

### Nguyên tắc thiết kế Launch Screen

```
✅ Nên:                              ❌ Không nên:
- Màu nền đơn giản                  - Loading spinner / animation
- Logo app ở giữa                   - Thông tin thay đổi (ngày giờ)
- Không có text động                - Quá nhiều thành phần
- Chuyển mượt sang màn hình đầu    - Khác hẳn theme của app
```

---

## 8. 🔀 Schemes & Configurations — Môi Trường

Giúp chạy app với **cấu hình khác nhau** — dev, staging, production — mà không cần sửa code.

### Configuration mặc định

| Configuration | Dùng khi | Đặc điểm |
|--------------|---------|---------|
| `Debug` | Phát triển, test | Có log, dễ debug, chạy chậm hơn |
| `Release` | Build App Store | Tối ưu tốc độ, không có log |

Tự tạo thêm:
```
Xcode → Project Settings → Info → Configurations → (+) → Duplicate "Debug" → Đặt tên "Staging"
```

### Scheme = kịch bản build

```
Scheme "MyApp-Dev"
├── Run      → Debug configuration   → API: https://dev.api.com
├── Test     → Debug configuration
└── Archive  → Release configuration → API: https://api.com
```

### Phân biệt môi trường trong code

```swift
struct APIConfig {
    static var baseURL: String {
        #if DEBUG
        return "https://dev.api.com"
        #elseif STAGING
        return "https://staging.api.com"
        #else
        return "https://api.com"
        #endif
    }
}

// Chỉ in log khi DEBUG
func log(_ message: String) {
    #if DEBUG
    print("🐛 \(message)")
    #endif
}
```

---

## 9. 📦 Swift Package Manager (SPM) — Quản Lý Thư Viện

SPM là công cụ **quản lý thư viện bên thứ 3** chính thức của Apple, tích hợp sẵn trong Xcode.

### Thêm thư viện

```
Xcode → File → Add Package Dependencies
→ Nhập URL GitHub → Chọn version → Add to Target
```

### Thư viện phổ biến

| Thư viện | GitHub | Dùng để |
|---------|--------|---------|
| Alamofire | `Alamofire/Alamofire` | Gọi API dễ hơn URLSession |
| Kingfisher | `onevcat/Kingfisher` | Load & cache ảnh từ URL |
| SnapKit | `SnapKit/SnapKit` | AutoLayout bằng code (UIKit) |
| Lottie | `airbnb/lottie-ios` | Animation JSON |
| SwiftLint | `realm/SwiftLint` | Kiểm tra code style tự động |

### So sánh SPM vs CocoaPods

| | SPM | CocoaPods |
|---|-----|-----------|
| Tích hợp Xcode | ✅ Sẵn có | ❌ Cần cài thêm |
| File cấu hình | `Package.swift` | `Podfile` |
| Tốc độ build | Nhanh hơn | Chậm hơn |
| Số thư viện hỗ trợ | Đang tăng | Nhiều nhất hiện tại |
| Khuyến nghị | ✅ Project mới | Khi SPM chưa có thư viện cần |

---

## 10. 🌏 Localizable.strings — Đa Ngôn Ngữ

Giúp app hiển thị **nhiều ngôn ngữ** khác nhau tùy thiết bị người dùng.

### Cấu trúc file

```
MyApp/
├── en.lproj/
│   └── Localizable.strings    ← Tiếng Anh
└── vi.lproj/
    └── Localizable.strings    ← Tiếng Việt
```

### Nội dung file

```
// en.lproj/Localizable.strings
"welcome_title" = "Welcome to MyApp";
"login_button"  = "Log In";
"error_network" = "No internet connection";

// vi.lproj/Localizable.strings
"welcome_title" = "Chào mừng đến MyApp";
"login_button"  = "Đăng Nhập";
"error_network" = "Không có kết nối mạng";
```

### Dùng trong code

```swift
// SwiftUI — tự nhận LocalizedStringKey
Text("welcome_title")
Text("login_button")

// UIKit
label.text = NSLocalizedString("welcome_title", comment: "Title on welcome screen")

// Có tham số động
// "greeting" = "Hello, %@!";
String(format: NSLocalizedString("greeting", comment: ""), "Minh")
// → "Hello, Minh!"
```

### Bật Localization

```
Xcode → Project Settings → Info → Localizations → (+) → Chọn ngôn ngữ
```

> 💡 iOS 16+ dùng **String Catalog** (`.xcstrings`) — quản lý tất cả ngôn ngữ trong một file trực quan hơn, ít lỗi hơn.

---

## 11. 🔧 xcconfig — Cấu Hình Môi Trường

File `.xcconfig` định nghĩa **biến cấu hình** cho từng môi trường — an toàn hơn khi làm nhóm vì không cần commit API key lên Git.

### Cấu trúc

```
Config/
├── Base.xcconfig        ← Cấu hình chung
├── Debug.xcconfig       ← Ghi đè cho Debug
├── Staging.xcconfig     ← Ghi đè cho Staging
└── Release.xcconfig     ← Ghi đè cho Release
```

### Nội dung file

```bash
// Base.xcconfig
APP_NAME = MyApp

// Debug.xcconfig
#include "Base.xcconfig"
API_BASE_URL = https:\/\/dev.api.com
APP_NAME = MyApp (Dev)

// Release.xcconfig
#include "Base.xcconfig"
API_BASE_URL = https:\/\/api.com
APP_NAME = MyApp
```

### Đọc biến trong Info.plist và Swift

```xml
<!-- Info.plist -->
<key>API_BASE_URL</key>
<string>$(API_BASE_URL)</string>
```

```swift
// Swift đọc từ Info.plist
enum AppConfig {
    static var apiBaseURL: String {
        Bundle.main.object(forInfoDictionaryKey: "API_BASE_URL") as? String ?? ""
    }
}

let url = AppConfig.apiBaseURL   // tự lấy đúng URL theo môi trường
```

> ⚠️ Thêm file chứa secret vào `.gitignore` để tránh lộ thông tin:
> ```
> Secrets.xcconfig
> ```

---

## 12. Tất Cả Liên Kết Với Nhau

```
Người dùng bấm mở app
          ↓
  @main — Entry Point               (MyAppApp.swift / AppDelegate.swift)
          ↓
  Đọc cấu hình                      (Info.plist + xcconfig)
  → Bundle ID, version, permissions
  → API URL theo môi trường (Debug / Staging / Release)
          ↓
  Hiển thị Launch Screen            (LaunchScreen / UILaunchScreen)
          ↓
  Hiển thị màn hình đầu tiên        (ContentView / ViewController)
  → Load hình ảnh, màu sắc từ      (Assets.xcassets)
  → Hiển thị đúng ngôn ngữ từ      (Localizable.strings)
          ↓
  Điều hướng các màn hình           (Views/)
  → Lấy dữ liệu từ                 (Models/)
  → Gọi API qua                    (Services/)
  → Dùng thư viện từ               (Swift Package Manager)
  → Dùng hàm tiện ích từ           (Utils/)
```

---

## 📝 Checklist Khi Tạo Project Mới

```
□ Đặt Bundle Identifier đúng format: com.tenconty.tenapp
□ Chọn đúng Minimum iOS Version
□ Cấu hình Signing & Capabilities (Team, Provisioning Profile)
□ Thêm AppIcon đủ kích cỡ vào Assets
□ Thiết kế Launch Screen đơn giản, đúng theme
□ Tổ chức thư mục: Views / Models / Services / Utils
□ Khai báo permissions trong Info.plist trước khi dùng
□ Đặt AccentColor trong Assets cho màu chủ đạo
□ Tạo Schemes cho từng môi trường (Dev / Staging / Prod)
□ Tạo xcconfig để tách biệt API URL theo môi trường
□ Thêm Localizable.strings nếu app hỗ trợ đa ngôn ngữ
□ Thêm thư viện qua SPM thay vì CocoaPods nếu có thể
□ Kiểm tra entry point (@main) trỏ đúng màn hình đầu
```

---

## 💡 Tóm Tắt Nhanh

| File / Thư mục | Làm gì | Khi nào đụng vào |
|---------------|--------|-----------------|
| `MyAppApp.swift` | Khởi động app | Khi đổi màn hình đầu tiên |
| `ContentView.swift` | Màn hình đầu tiên | Khi build UI ban đầu |
| `Views/` | Chứa tất cả màn hình | Mỗi khi tạo màn hình mới |
| `Models/` | Cấu trúc dữ liệu | Khi định nghĩa data |
| `Services/` | Gọi API, logic | Khi kết nối backend |
| `Assets.xcassets` | Hình ảnh, màu, icon | Khi thêm ảnh hoặc màu |
| `Info.plist` | Cấu hình, quyền | Khi cần quyền mới hoặc cài đặt app |
| `Project Settings` | Signing, Capabilities | Khi thêm tính năng Apple |
| `LaunchScreen` | Màn hình chờ khởi động | Khi thiết kế branding |
| `Schemes` | Môi trường Dev/Prod | Khi setup môi trường |
| `Package.swift / SPM` | Quản lý thư viện | Khi thêm dependency |
| `Localizable.strings` | Đa ngôn ngữ | Khi app cần nhiều ngôn ngữ |
| `xcconfig` | Biến môi trường | Khi tách config Dev/Prod |

---

*Tài liệu hướng dẫn cấu trúc Project iOS — Dành cho người mới học iOS Development*
