# 📱 SwiftUI Cơ Bản — Tài Liệu Học Nhanh

> **Dành cho:** Người mới bắt đầu học SwiftUI  
> **Mục tiêu:** Nắm vững các khái niệm nền tảng để xây dựng ứng dụng iOS/macOS

---

## 🗺️ Sơ Đồ Tổng Quan

```
SwiftUI
├── Giao diện          → View, Modifier, Layout, GeometryReader
├── Quản lý trạng thái → @State, @Binding
├── Chia sẻ dữ liệu    → @ObservableObject / @Observable
├── Kiến trúc          → Dependency Injection, MVVM
├── Tương tác          → Gesture, Animation
├── Dữ liệu & lưu trữ → Async/Await, @AppStorage, SwiftData
└── Nâng cao           → ViewBuilder, Custom Modifier, Combine
```

---

## 1. 🧱 View — Viên Gạch Giao Diện

**View** là mọi thứ hiển thị trên màn hình. Mỗi View là một `struct` tuân thủ protocol `View`.

```swift
struct MyView: View {
    var body: some View {
        VStack {
            Text("Xin chào SwiftUI!")
            Image(systemName: "star.fill")
            Button("Bấm vào đây") { }
        }
    }
}
```

### Các View hay dùng

| Loại | View | Mô tả |
|------|------|-------|
| **Hiển thị** | `Text`, `Image`, `Label` | Chữ, hình, nhãn |
| **Tương tác** | `Button`, `Toggle`, `Slider`, `TextField` | Nút, công tắc, thanh trượt, ô nhập |
| **Layout** | `VStack`, `HStack`, `ZStack`, `Grid` | Xếp dọc, ngang, chồng, lưới |
| **Danh sách** | `List`, `ForEach`, `ScrollView` | Cuộn, danh sách |
| **Điều hướng** | `NavigationStack`, `TabView`, `Sheet` | Chuyển màn hình |
| **Form** | `Form`, `Section`, `Picker`, `DatePicker` | Nhập liệu có cấu trúc |

> 💡 **Ghi nhớ:** `VStack` = xếp dọc (Vertical), `HStack` = xếp ngang (Horizontal), `ZStack` = chồng lên nhau (Z-axis)

---

## 2. 🎨 Modifier — Trang Trí View

**Modifier** là các hàm chain (nối tiếp nhau) để thay đổi giao diện của View.

```swift
Text("Hello")
    .font(.title)              // Cỡ chữ
    .fontWeight(.bold)         // In đậm
    .foregroundColor(.blue)    // Màu chữ
    .padding(16)               // Khoảng cách trong
    .background(Color.yellow)  // Màu nền
    .cornerRadius(10)          // Bo góc
    .shadow(radius: 4)         // Đổ bóng
```

### ⚠️ Thứ tự Modifier quan trọng!

```swift
// Kết quả KHÁC NHAU:
Text("A").padding().background(.blue)   // Nền bao bọc cả padding
Text("A").background(.blue).padding()  // Nền chỉ bao chữ, padding ở ngoài
```

### Modifier phổ biến

| Modifier | Tác dụng |
|----------|----------|
| `.font()`, `.fontWeight()` | Kiểu chữ, độ đậm |
| `.foregroundColor()` / `.foregroundStyle()` | Màu chữ / icon |
| `.padding()`, `.frame()` | Khoảng cách, kích thước |
| `.background()`, `.overlay()` | Nền, lớp phủ |
| `.cornerRadius()`, `.clipShape()` | Bo góc, cắt hình dạng |
| `.shadow()`, `.border()` | Đổ bóng, viền |
| `.opacity()`, `.scaleEffect()` | Trong suốt, phóng to/thu nhỏ |
| `.onTapGesture {}` | Xử lý chạm |
| `.onAppear {}` / `.onDisappear {}` | Khi View xuất hiện / biến mất |
| `.disabled()`, `.hidden()` | Vô hiệu hóa, ẩn View |

---

## 3. 📐 Layout Nâng Cao

### Spacer & Divider

```swift
HStack {
    Text("Trái")
    Spacer()          // Đẩy 2 bên ra xa nhau
    Text("Phải")
}

Divider()             // Đường kẻ ngang phân cách
```

### alignment & spacing

```swift
VStack(alignment: .leading, spacing: 12) {  // Căn trái, khoảng cách 12
    Text("Dòng 1")
    Text("Dòng 2")
}

HStack(alignment: .top) {   // Căn theo đỉnh
    Text("A")
    Image(systemName: "star")
}
```

### GeometryReader — Đọc Kích Thước Thực Tế

`GeometryReader` cho phép lấy kích thước của không gian mà View đang chiếm để tính toán layout linh hoạt.

```swift
GeometryReader { geometry in
    VStack {
        Text("Chiều rộng: \(geometry.size.width)")
        Text("Chiều cao: \(geometry.size.height)")

        // View chiếm đúng 50% chiều rộng màn hình
        Rectangle()
            .frame(width: geometry.size.width * 0.5, height: 100)
            .foregroundColor(.blue)
    }
}
```

> 💡 **Lưu ý:** `GeometryReader` chiếm toàn bộ không gian được cấp. Chỉ dùng khi thực sự cần đọc kích thước động.

### LazyVGrid / LazyHGrid — Dàn Lưới

```swift
// 2 cột linh hoạt — hay dùng cho danh sách ảnh, card
let columns = [GridItem(.flexible()), GridItem(.flexible())]

LazyVGrid(columns: columns, spacing: 16) {
    ForEach(items) { item in
        ItemCard(item: item)
    }
}
```

---

## 4. 🔄 @State — Bộ Nhớ Riêng Của View

`@State` lưu trữ dữ liệu **bên trong** View. Khi giá trị thay đổi → UI **tự động cập nhật**.

```swift
struct CounterView: View {
    @State private var count = 0
    @State private var name = ""
    @State private var isShowingAlert = false

    var body: some View {
        VStack(spacing: 20) {
            Text("Số đếm: \(count)")
                .font(.largeTitle)

            Button("Tăng") {
                count += 1              // Thay đổi → UI tự reload
            }

            TextField("Nhập tên", text: $name)  // Dùng $ để binding
        }
        .alert("Thông báo", isPresented: $isShowingAlert) {
            Button("OK") { }
        }
    }
}
```

### Khi nào dùng @State?
- ✅ Dữ liệu **đơn giản**: số, chuỗi, bool
- ✅ Dữ liệu **chỉ dùng trong 1 View**
- ❌ Không dùng để chia sẻ giữa nhiều View

---

## 5. 🔗 @Binding — Cầu Nối Giữa View Cha và Con

`@Binding` cho phép View con **đọc và sửa** dữ liệu của View cha. Dùng `$` khi truyền.

```swift
// ===== VIEW CHA =====
struct ParentView: View {
    @State private var isLoggedIn = false  // Dữ liệu gốc ở đây

    var body: some View {
        VStack {
            Text(isLoggedIn ? "Đã đăng nhập" : "Chưa đăng nhập")
            LoginButton(isLoggedIn: $isLoggedIn)  // Truyền bằng $
        }
    }
}

// ===== VIEW CON =====
struct LoginButton: View {
    @Binding var isLoggedIn: Bool  // Nhận vào, không tạo mới

    var body: some View {
        Button("Đăng nhập") {
            isLoggedIn = true   // Thay đổi ở đây = thay đổi ở cha!
        }
    }
}
```

### @State vs @Binding

| | `@State` | `@Binding` |
|-|----------|------------|
| **Tạo dữ liệu** | ✅ Có | ❌ Không (nhận từ ngoài) |
| **Sở hữu** | View này sở hữu | Trỏ đến dữ liệu của cha |
| **Khai báo** | `@State var x = 0` | `@Binding var x: Int` |
| **Truyền vào** | — | Dùng `$x` |

---

## 6. 📦 @ObservableObject — Kho Dữ Liệu Dùng Chung (iOS 13+)

Khi dữ liệu cần **chia sẻ giữa nhiều View**, tạo class riêng (ViewModel).

```swift
// ===== VIEWMODEL =====
class CartViewModel: ObservableObject {
    @Published var items: [String] = []     // @Published = báo cho UI khi thay đổi
    @Published var totalPrice: Double = 0.0

    func addItem(_ item: String) {
        items.append(item)
        totalPrice += 10.0
    }
}

// ===== VIEW SỬ DỤNG =====
struct CartView: View {
    @StateObject var cart = CartViewModel()  // Tạo và sở hữu

    var body: some View {
        List(cart.items, id: \.self) { item in
            Text(item)
        }
        Button("Thêm sản phẩm") {
            cart.addItem("Áo")
        }
    }
}

struct CartBadge: View {
    @ObservedObject var cart: CartViewModel  // Chỉ quan sát, không tạo

    var body: some View {
        Text("Giỏ hàng: \(cart.items.count)")
    }
}
```

### Phân biệt 3 wrapper

| Wrapper | Ý nghĩa | Khi dùng |
|---------|---------|----------|
| `@StateObject` | View **tạo ra** và sở hữu object | View đầu tiên khởi tạo |
| `@ObservedObject` | View chỉ **quan sát** object | Nhận object từ nơi khác |
| `@EnvironmentObject` | Object được **inject toàn cây** View | Dữ liệu toàn app |

```swift
// @EnvironmentObject — inject một lần, dùng được ở mọi màn hình
@main
struct MyApp: App {
    @StateObject var userManager = UserManager()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(userManager)  // Inject vào toàn app
        }
    }
}

// Bất kỳ View nào cũng lấy được
struct ProfileView: View {
    @EnvironmentObject var userManager: UserManager  // Tự lấy ra
}
```

---

## 7. ✨ @Observable — Cách Mới Gọn Hơn (iOS 17+)

Macro `@Observable` thay thế `ObservableObject`, đơn giản hơn và hiệu năng tốt hơn.

```swift
// ===== VIEWMODEL MỚI =====
@Observable
class UserViewModel {
    var name = "Nguyễn Văn A"        // Không cần @Published
    var age = 25
    var isLoggedIn = false
}

// ===== DÙNG TRONG VIEW =====
struct ProfileView: View {
    @State var viewModel = UserViewModel()  // Chỉ cần @State

    var body: some View {
        Text("Tên: \(viewModel.name)")
    }
}

// Để Binding với @Observable, dùng @Bindable
struct EditView: View {
    @Bindable var viewModel: UserViewModel

    var body: some View {
        TextField("Tên", text: $viewModel.name)
    }
}
```

### So sánh cách cũ và mới

| | `@ObservableObject` | `@Observable` |
|-|---------------------|---------------|
| **iOS tối thiểu** | iOS 13+ | iOS 17+ |
| **Đánh dấu property** | `@Published var x` | `var x` (tự động) |
| **Wrapper trong View** | `@StateObject` / `@ObservedObject` | `@State` / `@Bindable` |
| **Hiệu năng** | Re-render toàn View | Chỉ re-render property thay đổi |

> 💡 **Lời khuyên:** Dự án mới target iOS 17+ → dùng `@Observable`. Cần hỗ trợ iOS cũ → dùng `@ObservableObject`.

---

## 8. 💉 Dependency Injection — Nhận Từ Bên Ngoài

**DI** là kỹ thuật: không để View/ViewModel tự tạo dependency, mà **nhận từ bên ngoài**.

```swift
// ❌ CÁCH TỆ — Gắn cứng, không test được
class OrderViewModel: ObservableObject {
    let service = OrderService()  // Tự tạo, không thay được!
}

// ✅ CÁCH TỐT — Nhận từ ngoài, dễ thay thế
protocol OrderServiceProtocol {
    func fetchOrders() async -> [Order]
}

class OrderViewModel: ObservableObject {
    let service: OrderServiceProtocol

    init(service: OrderServiceProtocol = OrderService()) {
        self.service = service
    }
}

// Khi test → truyền FakeService
let viewModel = OrderViewModel(service: FakeOrderService())

// Khi thật → truyền service thật
let viewModel = OrderViewModel(service: RealOrderService())
```

### DI qua Environment trong SwiftUI

```swift
// Định nghĩa EnvironmentKey
struct APIServiceKey: EnvironmentKey {
    static let defaultValue: APIServiceProtocol = RealAPIService()
}

extension EnvironmentValues {
    var apiService: APIServiceProtocol {
        get { self[APIServiceKey.self] }
        set { self[APIServiceKey.self] = newValue }
    }
}

// Inject khi cần (ví dụ: môi trường test)
ContentView()
    .environment(\.apiService, MockAPIService())

// Dùng trong View
struct MyView: View {
    @Environment(\.apiService) var apiService
}
```

---

## 9. 🏛️ Kiến Trúc MVVM trong SwiftUI

SwiftUI phù hợp nhất với pattern **MVVM** (Model - View - ViewModel).

```
┌─────────────────────────────────────────────┐
│                    VIEW                      │
│  (SwiftUI View — chỉ hiển thị, không logic) │
└────────────────────┬────────────────────────┘
                     │ quan sát / binding
┌────────────────────▼────────────────────────┐
│                 VIEWMODEL                    │
│  (@Observable class — xử lý logic, state)   │
└────────────────────┬────────────────────────┘
                     │ gọi / nhận dữ liệu
┌────────────────────▼────────────────────────┐
│                   MODEL                      │
│  (struct/class — định nghĩa dữ liệu thuần)  │
└─────────────────────────────────────────────┘
```

```swift
// MODEL
struct Product: Identifiable {
    let id = UUID()
    var name: String
    var price: Double
}

// VIEWMODEL
@Observable
class ProductViewModel {
    var products: [Product] = []
    var isLoading = false
    var errorMessage: String?

    func loadProducts() async {
        isLoading = true
        defer { isLoading = false }
        // Gọi API hoặc database...
    }
}

// VIEW
struct ProductListView: View {
    @State var viewModel = ProductViewModel()

    var body: some View {
        List(viewModel.products) { product in
            Text(product.name)
        }
        .overlay {
            if viewModel.isLoading { ProgressView() }
        }
        .task {
            await viewModel.loadProducts()
        }
    }
}
```

---

## 10. 🎬 Animation — Hoạt Ảnh

SwiftUI làm animation rất dễ — chỉ cần bọc thay đổi trong `withAnimation`.

```swift
struct AnimationView: View {
    @State private var isExpanded = false
    @State private var rotation = 0.0

    var body: some View {
        VStack(spacing: 24) {

            // Cách 1: withAnimation — animate toàn bộ thay đổi state
            Rectangle()
                .frame(height: isExpanded ? 200 : 80)
                .foregroundColor(.blue)

            Button("Toggle") {
                withAnimation(.spring(duration: 0.4)) {
                    isExpanded.toggle()
                }
            }

            // Cách 2: .animation modifier — tự động theo dõi giá trị
            Image(systemName: "arrow.right")
                .rotationEffect(.degrees(rotation))
                .animation(.easeInOut(duration: 0.5), value: rotation)
                .onTapGesture { rotation += 90 }
        }
    }
}
```

### Các loại Animation

| Animation | Đặc điểm |
|-----------|----------|
| `.linear` | Tốc độ đều, không tăng tốc |
| `.easeIn` | Bắt đầu chậm, kết thúc nhanh |
| `.easeOut` | Bắt đầu nhanh, kết thúc chậm |
| `.easeInOut` | Chậm ở 2 đầu, nhanh ở giữa |
| `.spring()` | Có độ nảy (bounce) tự nhiên |
| `.bouncy` | Nảy mạnh hơn (iOS 17+) |

### Transition — Hiệu Ứng Khi View Xuất Hiện / Biến Mất

```swift
if isVisible {
    Text("Xin chào!")
        .transition(.slide)    // Trượt vào/ra
        // Các option khác: .opacity, .scale, .move(edge: .bottom)
}
```

---

## 11. 👆 Gesture — Xử Lý Cử Chỉ

```swift
struct GestureView: View {
    @State private var offset = CGSize.zero
    @State private var scale = 1.0

    var body: some View {
        Circle()
            .frame(width: 100)
            .scaleEffect(scale)
            .offset(offset)

            // Tap đơn
            .onTapGesture {
                print("Đã chạm")
            }

            // Tap đúp
            .onTapGesture(count: 2) {
                withAnimation { scale = scale == 1.0 ? 2.0 : 1.0 }
            }

            // Kéo thả (Drag)
            .gesture(
                DragGesture()
                    .onChanged { value in
                        offset = value.translation
                    }
                    .onEnded { _ in
                        withAnimation(.spring()) {
                            offset = .zero  // Trả về vị trí ban đầu
                        }
                    }
            )

            // Phóng to / thu nhỏ (Pinch)
            .gesture(
                MagnificationGesture()
                    .onChanged { value in scale = value }
            )
    }
}
```

---

## 12. 🧭 Navigation — Điều Hướng Màn Hình

```swift
// NavigationStack — điều hướng theo stack (push/pop)
struct ContentView: View {
    var body: some View {
        NavigationStack {
            List(products) { product in
                NavigationLink(value: product) {
                    Text(product.name)
                }
            }
            .navigationTitle("Sản phẩm")
            .navigationDestination(for: Product.self) { product in
                ProductDetailView(product: product)
            }
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Thêm") { }
                }
            }
        }
    }
}

// TabView — thanh tab phía dưới
struct MainTabView: View {
    var body: some View {
        TabView {
            HomeView()
                .tabItem { Label("Trang chủ", systemImage: "house") }

            ProfileView()
                .tabItem { Label("Cá nhân", systemImage: "person") }
        }
    }
}

// Sheet — modal bật lên từ dưới
struct ModalExample: View {
    @State private var isShowingSheet = false

    var body: some View {
        Button("Mở Sheet") { isShowingSheet = true }
            .sheet(isPresented: $isShowingSheet) {
                DetailView()
            }
    }
}
```

---

## 13. ⚡ Async/Await — Gọi API Bất Đồng Bộ

```swift
// Model
struct Post: Codable, Identifiable {
    let id: Int
    let title: String
}

// ViewModel
@Observable
class PostViewModel {
    var posts: [Post] = []
    var isLoading = false
    var errorMessage: String?

    func fetchPosts() async {
        isLoading = true
        defer { isLoading = false }

        do {
            let url = URL(string: "https://jsonplaceholder.typicode.com/posts")!
            let (data, _) = try await URLSession.shared.data(from: url)
            posts = try JSONDecoder().decode([Post].self, from: data)
        } catch {
            errorMessage = "Lỗi: \(error.localizedDescription)"
        }
    }
}

// View
struct PostListView: View {
    @State var viewModel = PostViewModel()

    var body: some View {
        List(viewModel.posts) { post in
            Text(post.title)
        }
        .task {                          // Gọi khi View xuất hiện, tự hủy khi biến mất
            await viewModel.fetchPosts()
        }
        .refreshable {                   // Kéo xuống để refresh
            await viewModel.fetchPosts()
        }
    }
}
```

---

## 14. 💾 Lưu Trữ Dữ Liệu

### @AppStorage — Lưu Đơn Giản Vào UserDefaults

```swift
struct SettingsView: View {
    @AppStorage("isDarkMode") var isDarkMode = false   // Tự lưu, tự đọc
    @AppStorage("username") var username = ""
    @AppStorage("fontSize") var fontSize = 16.0

    var body: some View {
        Form {
            Toggle("Chế độ tối", isOn: $isDarkMode)
            TextField("Tên người dùng", text: $username)
            Slider(value: $fontSize, in: 12...24) {
                Text("Cỡ chữ: \(Int(fontSize))")
            }
        }
    }
}
```

### @SceneStorage — Khôi Phục Trạng Thái Sau Khi App Tắt

```swift
struct EditorView: View {
    @SceneStorage("draft") var draftText = ""  // Tự lưu theo Scene

    var body: some View {
        TextEditor(text: $draftText)
    }
}
```

### SwiftData — Database Cục Bộ (iOS 17+)

```swift
import SwiftData

// Định nghĩa Model
@Model
class TodoItem {
    var title: String
    var isDone: Bool = false
    var createdAt: Date = Date()

    init(title: String) { self.title = title }
}

// Setup trong App entry point
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(for: TodoItem.self)  // Khởi tạo database
    }
}

// Dùng trong View
struct TodoListView: View {
    @Query(sort: \.createdAt) var todos: [TodoItem]  // Tự động query & cập nhật
    @Environment(\.modelContext) var context

    var body: some View {
        List(todos) { todo in
            Text(todo.title)
        }
        Button("Thêm việc") {
            context.insert(TodoItem(title: "Việc mới"))
        }
    }
}
```

---

## 15. 🔧 ViewBuilder & Tách View

### @ViewBuilder — Hàm Trả Về Nhiều View

`@ViewBuilder` cho phép một hàm chứa nhiều View như `body`.

```swift
@ViewBuilder
func statusBadge(status: String) -> some View {
    switch status {
    case "active":
        Label("Hoạt động", systemImage: "checkmark.circle.fill")
            .foregroundColor(.green)
    case "pending":
        Label("Chờ xử lý", systemImage: "clock")
            .foregroundColor(.orange)
    default:
        Label("Không hoạt động", systemImage: "xmark.circle")
            .foregroundColor(.red)
    }
}
```

### Tách View Nhỏ — Best Practice

```swift
// ❌ View quá lớn, khó đọc và bảo trì
struct ProductCard: View {
    var body: some View {
        VStack { /* 100 dòng code... */ }
    }
}

// ✅ Tách nhỏ, mỗi View một trách nhiệm
struct ProductCard: View {
    let product: Product

    var body: some View {
        VStack {
            ProductImage(url: product.imageURL)
            ProductInfo(product: product)
            ProductPriceTag(price: product.price)
        }
    }
}
```

---

## 16. 🛠️ Custom Modifier — Tái Sử Dụng Style

Khi dùng đi dùng lại cùng một bộ modifier, hãy đóng gói thành **Custom Modifier**.

```swift
// Định nghĩa modifier
struct CardStyle: ViewModifier {
    func body(content: Content) -> some View {
        content
            .padding(16)
            .background(Color.white)
            .cornerRadius(12)
            .shadow(color: .black.opacity(0.1), radius: 8, y: 4)
    }
}

// Tạo extension cho cú pháp gọn hơn
extension View {
    func cardStyle() -> some View {
        modifier(CardStyle())
    }
}

// Dùng ở bất kỳ đâu
Text("Nội dung").cardStyle()
VStack { ... }.cardStyle()
```

---

## 17. 🌿 Combine — Lập Trình Reactive

**Combine** là framework xử lý luồng dữ liệu theo thời gian, thường đi kèm với `ObservableObject`.

```swift
import Combine

class SearchViewModel: ObservableObject {
    @Published var searchText = ""
    @Published var results: [String] = []

    private var cancellables = Set<AnyCancellable>()

    init() {
        // Tự động tìm kiếm sau 0.5s khi người dùng ngừng gõ
        $searchText
            .debounce(for: 0.5, scheduler: RunLoop.main)  // Chờ 0.5s
            .removeDuplicates()                            // Bỏ qua nếu không đổi
            .sink { [weak self] text in
                self?.search(query: text)
            }
            .store(in: &cancellables)
    }

    func search(query: String) {
        // Gọi API tìm kiếm...
    }
}
```

### Các operator Combine hay dùng

| Operator | Tác dụng |
|----------|----------|
| `.debounce` | Chờ X giây sau thay đổi cuối mới xử lý |
| `.throttle` | Xử lý tối đa 1 lần trong mỗi X giây |
| `.removeDuplicates` | Bỏ qua nếu giá trị không đổi |
| `.map` | Biến đổi giá trị |
| `.filter` | Lọc giá trị |
| `.combineLatest` | Kết hợp 2 publisher |

> 💡 **Lưu ý:** Với iOS 17+ và `@Observable`, nhiều trường hợp đơn giản có thể dùng `async/await` thay vì Combine. Tuy nhiên Combine vẫn mạnh cho các luồng dữ liệu phức tạp.

---

## 18. 🔍 Preview — Xem Giao Diện Ngay Trong Xcode

Preview cho phép xem kết quả giao diện ngay mà không cần chạy simulator.

```swift
// Cú pháp mới (Xcode 15+)
#Preview {
    ContentView()
}

// Preview nhiều trạng thái
#Preview("Dark Mode") {
    ContentView()
        .preferredColorScheme(.dark)
}

#Preview("Tiếng Việt") {
    ContentView()
        .environment(\.locale, .init(identifier: "vi"))
}

// Preview component nhỏ với dữ liệu mẫu
#Preview {
    VStack {
        ProductCard(product: .sample)
        ProductCard(product: .outOfStock)
    }
    .padding()
}
```

---

## 📋 Bảng Tổng Hợp Property Wrapper

| Wrapper | Loại | Mô tả ngắn |
|---------|------|------------|
| `@State` | Giá trị | Trạng thái nội bộ của View |
| `@Binding` | Tham chiếu | Cầu nối đến `@State` của View cha |
| `@StateObject` | `class` | Tạo và sở hữu ObservableObject |
| `@ObservedObject` | `class` | Quan sát ObservableObject từ ngoài |
| `@EnvironmentObject` | `class` | Nhận ObservableObject từ môi trường |
| `@Observable` | `class` macro | Thay thế ObservableObject (iOS 17+) |
| `@Bindable` | `class` | Binding với @Observable object |
| `@Environment` | — | Đọc giá trị hệ thống (colorScheme, locale…) |
| `@AppStorage` | — | Đọc/ghi UserDefaults |
| `@SceneStorage` | — | Lưu trạng thái theo Scene |
| `@Query` | — | Truy vấn SwiftData (iOS 17+) |
| `@FocusState` | — | Quản lý focus bàn phím |
| `@GestureState` | — | Trạng thái tạm thời trong lúc gesture đang diễn ra |

---

## 💡 Tips & Best Practices

1. **Luôn dùng `private` cho `@State`** → `@State private var x = 0`
2. **View nên nhỏ và đơn nhiệm** → tách View lớn thành nhiều View nhỏ
3. **Logic thuộc về ViewModel, không phải View** → View chỉ hiển thị
4. **Dùng `#Preview`** để kiểm tra giao diện ngay, không cần chạy app
5. **`@Observable` cho dự án iOS 17+**, `@ObservableObject` khi cần hỗ trợ iOS cũ
6. **Thứ tự modifier ảnh hưởng kết quả** → hãy thử nghiệm để hiểu
7. **Tránh logic phức tạp trong `body`** → tạo computed property hoặc hàm riêng
8. **Dùng `.task {}` thay cho `.onAppear {}`** khi cần gọi async

```swift
// ✅ Tốt hơn — dùng computed property để body gọn
var greeting: String {
    user.isLoggedIn ? "Chào \(user.name)!" : "Xin chào!"
}

var body: some View {
    Text(greeting)
}
```

---

*Tham khảo thêm tại: [developer.apple.com/xcode/swiftui](https://developer.apple.com/xcode/swiftui)*
