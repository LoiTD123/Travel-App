# Biểu đồ tuần tự thực tế phân lớp chi tiết (Detailed Layered Sequence Diagrams) - TRAWIME

Tài liệu này chứa **10 biểu đồ tuần tự UML phân lớp chi tiết**, mô phỏng chính xác kiến trúc mã nguồn thực tế của ứng dụng **TRAWIME**:
* **Phía Client (Flutter)**: Tách biệt rõ ràng giữa lớp **Giao diện (View Screen)**, lớp **Điều khiển trạng thái (Provider)** và lớp **Gọi API trung gian (ApiService)**.
* **Phía Middleware & Backend**: Biểu diễn luồng đi qua cổng **API Gateway (8000)**, các **FastAPI Router/Controller** nghiệp vụ, các dịch vụ AI Cloud (Gemini) và hệ quản trị cơ sở dữ liệu **MySQL (`trawime_db`)**.
* **Độ chính xác kỹ thuật**: 100% không dùng hộp ghi chú `Note` gây lỗi đè chữ, giãn cách dòng hoàn hảo trong mọi trình hiển thị.

---

## 🔒 1. Chức năng Xác thực & Đăng nhập (Auth Service)
*Luồng đăng nhập người dùng lấy JWT Token, mã hóa mật khẩu và lưu trữ phiên.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách du lịch
    participant View as LoginScreen (Flutter UI)
    participant Provider as AuthProvider (State Manager)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant Router as Auth Router (Port 8001)
    participant DB as MySQL (trawime_db)

    User->>View: Nhập email & mật khẩu + Nhấn "Đăng nhập"
    View->>Provider: login(email, password)
    Provider->>Provider: Bật trạng thái isLoading = true (hiển thị loading indicator)
    
    Provider->>Api: login(email, password)
    Api->>Gateway: POST /api/auth/login (email, password)
    Gateway->>Gateway: Xác thực thô & forward request
    Gateway->>Router: Chuyển tiếp yêu cầu tới Auth Service
    
    Router->>DB: Truy vấn thông tin người dùng theo email
    DB-->>Router: Trả về dữ liệu người dùng (gồm mật khẩu mã hóa)
    
    Router->>Router: Kiểm tra mật khẩu (verify_password) bằng bcrypt
    alt Thông tin hợp lệ
        Router->>Router: Tạo access token (JWT) chứa sub_id & role
        Router-->>Gateway: Trả về 200 OK + JWT Token
        Gateway-->>Api: Forward Access Token
        Api-->>Provider: Trả về Token dữ liệu
        Provider->>Provider: Lưu trữ JWT Token vào bộ nhớ tạm / Secure Storage
        Provider->>Provider: Tắt isLoading = false
        Provider-->>View: Trả về thành công
        View-->>User: Điều hướng vào màn hình Dashboard (Trang chủ)
    else Sai thông tin / Email không tồn tại
        Router-->>Gateway: Trả về lỗi 400 (Mật khẩu không đúng)
        Gateway-->>Api: Forward lỗi
        Api-->>Provider: Ném Exception (Lỗi đăng nhập)
        Provider->>Provider: Tắt isLoading = false
        Provider-->>View: Báo lỗi đăng nhập
        View-->>User: Hiển thị hộp thoại "Đăng nhập thất bại"
    end
```

---

## 💬 2. Chức năng Chatbot AI (AI Service)
*Luồng gửi tin nhắn trò chuyện, tự động tạo/lưu phiên chat và truy vấn lịch sử qua Gemini API.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách du lịch
    participant View as ChatbotScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant Router as AI Router (Port 8006)
    participant DB as MySQL (trawime_db)
    participant Gemini as Gemini Cloud (Gemini-2.0-flash-lite)

    User->>View: Nhập tin nhắn + Nhấn nút "Gửi"
    View->>Api: sendMessage(session_id, message)
    Api->>Gateway: POST /api/chat/message (session_id, message) + JWT
    Gateway->>Gateway: Decode JWT, kiểm tra quyền & đính kèm X-User-Id header
    Gateway->>Router: Chuyển tiếp tin nhắn kèm ID người dùng
    
    alt Chưa có phiên chat (session_id = null)
        Router->>DB: Tạo phiên trò chuyện mới
        DB-->>Router: Trả về ID phiên trò chuyện mới
    end
    
    Router->>DB: Lưu tin nhắn của người dùng
    Router->>DB: Tải lịch sử tin nhắn trong phiên
    DB-->>Router: Trả về lịch sử cuộc trò chuyện
    
    alt Gemini hoạt động (Online)
        Router->>Gemini: Gửi tin nhắn mới & lịch sử chat (tắt ThinkingConfig)
        Gemini-->>Router: Trả về văn bản trả lời + Gợi ý câu hỏi phụ (suggestions)
    else Gemini lỗi (Offline)
        Router->>Router: Kích hoạt câu trả lời mẫu tĩnh ngoại tuyến tiếng Việt
    end

    Router->>DB: Lưu phản hồi của trợ lý AI
    DB-->>Router: Xác nhận lưu thành công
    Router-->>Gateway: Trả về phản hồi AI + Danh sách suggestions
    Gateway-->>Api: Forward dữ liệu phản hồi
    Api-->>View: Trả về câu trả lời đã phân tích
    View-->>User: Rải/Render Markdown câu trả lời lên khung chat
```

---

## 🎯 3. Gợi ý địa điểm thông minh (AI Recommendations)
*Tìm kiếm ngữ nghĩa (Semantic Search) bằng cách so khớp Vector sở thích của khách với các địa điểm.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách du lịch
    participant View as AIRecommendScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant Router as AI Router (Port 8006)
    participant DB as MySQL (trawime_db)
    participant Gemini as Gemini Cloud (Embedding Model)

    User->>View: Nhập sở thích (ví dụ: "Thích biển, ăn hải sản") + Nhấn "Tìm kiếm"
    View->>Api: recommendLocations(preferences)
    Api->>Gateway: POST /api/ai/recommend (preferences) + JWT
    Gateway->>Router: Chuyển tiếp yêu cầu
    
    Router->>DB: Tải danh sách địa điểm và Vector mô tả có sẵn
    DB-->>Router: Trả về danh sách địa danh kèm vector mô tả
    
    alt Gemini hoạt động (Online)
        Router->>Gemini: Gửi văn bản sở thích để sinh Vector Embedding
        Gemini-->>Router: Trả về vector sở thích (float[])
        Router->>Router: Tính toán độ tương đồng Cosine (Cosine Similarity)
        Router->>Router: So sánh vector sở thích với từng vector địa điểm trong DB
        Router->>Router: Sắp xếp danh sách giảm dần theo điểm tương đồng
        Router->>Router: Trích xuất Top 5 địa điểm có điểm cao nhất
    else Gemini lỗi (Offline)
        Router->>Router: Tải danh sách địa điểm gợi ý tĩnh mặc định
    end

    Router-->>Gateway: Trả về Top 5 địa điểm gợi ý tối ưu
    Gateway-->>Api: Forward danh sách địa điểm
    Api-->>View: Trả về kết quả
    View-->>User: Hiển thị Top 5 địa điểm lên giao diện dạng thẻ (Cards)
```

---

## 📅 4. Tạo lịch trình & Tối ưu lộ trình (Itinerary Service)
*Sắp xếp tự động thứ tự các điểm dừng bằng thuật toán tham lam láng giềng gần nhất khởi đầu từ vị trí GPS khách.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách du lịch
    participant View as ItineraryDetailScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant Router as Itinerary Router (Port 8005)
    participant DB as MySQL (trawime_db)

    User->>View: Nhấn nút "Xem lộ trình tối ưu trong ngày"
    View->>View: Gọi thư viện Geolocator xin quyền & lấy GPS hiện tại
    View-->>View: Trả về vị trí hiện tại (user_lat, user_lng)
    
    View->>Api: getDayRoute(itinerary_id, day_id, user_lat, user_lng)
    Api->>Gateway: GET /api/itineraries/.../days/.../route?user_lat=...&user_lng=... + JWT
    Gateway->>Router: Chuyển tiếp yêu cầu kèm tọa độ khách
    
    Router->>DB: Lấy danh sách hoạt động của lịch trình theo ngày
    DB-->>Router: Trả về danh sách hoạt động trong ngày
    
    Router->>Router: Lọc ra các hoạt động có tọa độ địa lý hợp lệ
    Router->>Router: Thiết lập điểm bắt đầu là tọa độ khách (current_lat, current_lng)
    
    loop Lặp cho đến khi hết địa danh (Nearest-Neighbor)
        Router->>Router: Tính khoảng cách địa lý mặt cầu (Haversine) đến các điểm chưa đi
        Router->>Router: Chọn ra địa điểm gần vị trí hiện tại nhất
        Router->>Router: Lưu điểm này vào lộ trình sắp xếp & Cập nhật vị trí hiện tại sang điểm đó
    end
    
    Router->>Router: Tạo danh sách waypoints chỉ đường chuẩn định dạng OSRM
    Router-->>Gateway: Trả về danh sách đã sắp xếp + waypoints
    Gateway-->>Api: Forward kết quả lộ trình
    Api-->>View: Trả về lộ trình tối ưu
    View-->>User: Vẽ sơ đồ các điểm dừng 1, 2, 3 lên danh sách hiển thị
```

---

## 🗺️ 5. Bản đồ lộ trình & Checklist AI (Flutter Concurrency)
*Client gọi song song hai tiến trình bất đồng bộ: Vẽ bản đồ (OSRM) và Gợi ý checklists chuẩn bị (Gemini).*

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách du lịch
    participant View as ItineraryRouteMapScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant Router as AI Router (Port 8006)
    participant OSRM as OSRM Public API

    User->>View: Mở màn hình bản đồ lộ trình của ngày
    View->>View: Kích hoạt Future.wait() để chạy song song 2 luồng bất đồng bộ

    par Luồng 1: Bản đồ đường đi (OSRM)
        View->>OSRM: GET /route/v1/driving/lng,lat;lng,lat... (Gửi tọa độ đi)
        OSRM-->>View: Trả về tọa độ GeoJSON đường xe chạy chi tiết
        View->>View: Chuyển đổi [lng, lat] thành LatLng và vẽ Polyline lên FlutterMap
    and Luồng 2: Lời khuyên & checklists AI (Gemini)
        View->>Api: fetchAISuggestions(location_names)
        Api->>Gateway: POST /api/ai/chat (prompt chứa danh sách các điểm dừng) + JWT
        Gateway->>Router: Chuyển tiếp yêu cầu
        Router-->>Gateway: Trả về lời khuyên / checklist AI từ Gemini
        Gateway-->>Api: Forward văn bản khuyên dùng
        Api-->>View: Trả về cẩm nang chuẩn bị
        View->>View: Render Markdown các mục cần mang theo vào DraggableScrollableSheet
    end

    View-->>User: Hiển thị bản đồ đường đi mượt mà kèm panel lời khuyên AI kéo mở
```

---

## ⭐ 6. Đánh giá & Tự động tính toán điểm trung bình (Review Service)
*Viết đánh giá, đồng bộ tên tài khoản và cập nhật số sao của địa danh qua giao tiếp liên dịch vụ.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách du lịch
    participant View as CheckinScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant RevRouter as Review Router (Port 8004)
    participant UserRouter as User Router (Port 8002)
    participant LocRouter as Location Router (Port 8003)
    participant DB as MySQL (trawime_db)

    User->>View: Nhập đánh giá, số sao, đính kèm ảnh + Nhấn "Đăng đánh giá"
    View->>Api: createReview(location_id, rating, comment, photos)
    Api->>Gateway: POST /api/reviews + JWT
    Gateway->>Gateway: Xác thực JWT & đính kèm X-User-Id header
    Gateway->>RevRouter: Chuyển tiếp đánh giá kèm ID người dùng
    
    rect rgb(240, 240, 240)
        RevRouter->>UserRouter: GET /api/users/profile (Yêu cầu qua Gateway / gọi nội bộ)
        UserRouter-->>RevRouter: Trả về họ tên người dùng đầy đủ (full_name)
        RevRouter->>RevRouter: Cache tạm họ tên người dùng vào thực thể review
    end

    RevRouter->>DB: Lưu bài đánh giá mới kèm thông tin người dùng
    DB-->>RevRouter: Lưu đánh giá thành công
    
    RevRouter->>LocRouter: POST /internal/locations/{id}/recalculate-rating (Tính lại rating)
    
    activate LocRouter
    LocRouter->>DB: Tính toán điểm trung bình đánh giá của địa điểm
    DB-->>LocRouter: Trả về điểm trung bình mới (ví dụ: 4.5)
    LocRouter->>DB: Cập nhật điểm trung bình mới vào bảng địa điểm
    DB-->>LocRouter: Cập nhật thành công
    LocRouter-->>RevRouter: Trả về hoàn thành (200 OK)
    deactivate LocRouter

    RevRouter-->>Gateway: Trả về bài đánh giá đã tạo hoàn chỉnh
    Gateway-->>Api: Forward bài đánh giá
    Api-->>View: Phản hồi thành công
    View-->>User: Refresh giao diện hiển thị số sao trung bình mới trên màn hình
```

---

## 🛠️ 7. Admin thêm địa danh & Tự động tạo AI Embedding
*Admin tạo địa điểm mới, hệ thống kích hoạt BackgroundTask của FastAPI tự sinh vector mô tả ngầm.*

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Quản trị viên
    participant View as AdminLocationFormScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant LocRouter as Location Router (Port 8003)
    participant AIRouter as AI Router (Port 8006)
    participant DB as MySQL (trawime_db)
    participant Gemini as Gemini Cloud (Embedding Model)

    Admin->>View: Nhập thông tin địa điểm mới + Click "Lưu địa điểm"
    View->>Api: createLocation(location_data)
    Api->>Gateway: POST /api/locations + JWT
    Gateway->>Gateway: Kiểm tra quyền quản trị (role == 'admin')
    Gateway->>LocRouter: Chuyển tiếp yêu cầu thêm địa điểm
    
    LocRouter->>DB: Lưu thông tin địa điểm mới
    DB-->>LocRouter: Trả về ID địa điểm vừa tạo
    
    LocRouter->>LocRouter: Thêm tác vụ `_trigger_embedding(loc_id)` vào BackgroundTasks
    LocRouter-->>Gateway: Trả về địa điểm mới tạo (201 Created)
    Gateway-->>Api: Forward phản hồi thành công
    Api-->>View: Trả về thông tin địa điểm
    View-->>Admin: Hiển thị thông báo "Thêm địa điểm thành công!"
    
    note over LocRouter, Gemini: Tiến trình xử lý ngầm (FastAPI BackgroundTask) khởi chạy bất đồng bộ
    activate AIRouter
    LocRouter->>AIRouter: POST /internal/embed-location/{location_id}
    AIRouter->>DB: Lấy mô tả chi tiết của địa điểm theo ID
    DB-->>AIRouter: Trả về mô tả địa điểm vừa thêm
    AIRouter->>Gemini: Gửi mô tả địa danh để tạo Vector mô tả
    Gemini-->>AIRouter: Trả về vector mô tả (float[])
    AIRouter->>DB: Lưu Vector Embedding mới tạo của địa điểm
    DB-->>AIRouter: Lưu vector thành công
    AIRouter-->>LocRouter: Phản hồi hoàn tất tác vụ ngầm
    deactivate AIRouter
```

---

## 👤 8. Cập nhật hồ sơ & Tải ảnh đại diện (User Service)
*Người dùng thay đổi thông tin cá nhân hoặc tải ảnh đại diện lên máy chủ.*

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách du lịch
    participant View as EditProfileScreen (Flutter UI)
    participant Provider as AuthProvider (State Manager)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant UserRouter as User Router (Port 8002)
    participant DB as MySQL (trawime_db)

    alt Tải lên ảnh đại diện (Avatar Upload)
        User->>View: Chọn ảnh từ máy + Nhấn "Cập nhật ảnh đại diện"
        View->>Provider: uploadAvatar(filePath)
        Provider->>Api: uploadAvatar(file_data)
        Api->>Gateway: POST /api/users/avatar (Multipart Form) + JWT
        Gateway->>UserRouter: Chuyển tiếp yêu cầu
        UserRouter->>UserRouter: Kiểm tra đuôi file (png, jpg, webp...)
        UserRouter->>UserRouter: Lưu file vật lý vào thư mục cục bộ uploads/avatars dưới tên ngẫu nhiên UUID
        UserRouter->>DB: Cập nhật đường dẫn ảnh đại diện mới của người dùng
        DB-->>UserRouter: Cập nhật thành công
        UserRouter-->>Gateway: Trả về UserResponse chứa link ảnh mới
        Gateway-->>Api: Forward thông tin người dùng mới
        Api-->>Provider: Trả về thông tin cá nhân mới
        Provider->>Provider: Cập nhật currentUser state trong bộ nhớ tạm
        Provider-->>View: Trả về thành công
        View-->>User: Thay đổi ảnh đại diện mới trên màn hình Profile
    else Cập nhật thông tin cá nhân (Update Profile)
        User->>View: Thay đổi Họ tên/Số điện thoại/Email + Click "Lưu"
        View->>Provider: updateProfile(data)
        Provider->>Api: updateProfile(data)
        Api->>Gateway: PUT /api/users/profile + JWT
        Gateway->>UserRouter: Chuyển tiếp yêu cầu
        
        UserRouter->>DB: Kiểm tra email mới có bị trùng lặp với tài khoản khác không
        DB-->>UserRouter: Trả về kết quả kiểm tra
        
        alt Email không bị trùng lặp
            UserRouter->>DB: Cập nhật thông tin cá nhân mới của người dùng
            DB-->>UserRouter: Lưu thành công
            UserRouter-->>Gateway: Trả về UserResponse đã cập nhật
            Gateway-->>Api: Forward kết quả
            Api-->>Provider: Cập nhật thông tin mới
            Provider->>Provider: Đồng bộ state currentUser
            Provider-->>View: Phản hồi cập nhật thành công
            View-->>User: Hiển thị thông báo "Cập nhật hồ sơ thành công"
        else Email bị trùng
            UserRouter-->>Gateway: Trả về lỗi 400 (Email đã được sử dụng)
            Gateway-->>Api: Forward lỗi
            Api-->>Provider: Ném lỗi trùng lặp
            Provider-->>View: Báo lỗi trùng email
            View-->>User: Hiển thị cảnh báo lỗi lên màn hình
        end
    else Đổi mật khẩu tài khoản (Change Password)
        User->>View: Nhập mật khẩu hiện tại & mật khẩu mới + Click "Đổi mật khẩu"
        View->>Provider: changePassword(currentPassword, newPassword)
        Provider->>Api: changePassword(currentPassword, newPassword)
        Api->>Gateway: PUT /api/users/change-password + JWT
        Gateway->>UserRouter: Chuyển tiếp yêu cầu
        UserRouter->>DB: Lấy thông tin vai trò và mật khẩu cũ của người dùng
        DB-->>UserRouter: Trả về thông tin mật khẩu cũ
        UserRouter->>UserRouter: So khớp mật khẩu hiện tại bằng bcrypt
        
        alt Mật khẩu hiện tại khớp & Mật khẩu mới hợp lệ (độ dài >= 6)
            UserRouter->>UserRouter: Mã hóa mật khẩu mới bằng bcrypt
            UserRouter->>DB: Cập nhật thông tin mật khẩu mới của người dùng
            DB-->>UserRouter: Lưu thành công
            UserRouter-->>Gateway: Trả về thông báo thành công (200 OK)
            Gateway-->>Api: Forward kết quả
            Api-->>Provider: Trả về thông điệp thành công
            Provider-->>View: Phản hồi đổi mật khẩu thành công
            View-->>User: Hiển thị thông báo "Đổi mật khẩu thành công"
        else Mật khẩu hiện tại sai hoặc Mật khẩu mới < 6 ký tự
            UserRouter-->>Gateway: Trả về lỗi 400 (Mật khẩu hiện tại không đúng / mật khẩu mới quá ngắn)
            Gateway-->>Api: Forward lỗi
            Api-->>Provider: Ném lỗi đổi mật khẩu
            Provider-->>View: Báo lỗi mật khẩu sai hoặc không hợp lệ
            View-->>User: Hiển thị cảnh báo lỗi lên màn hình
        end
    end
```
```

---

## 👥 9. Quản lý người dùng của Admin (Admin Service)
*Quản trị viên xem danh sách người dùng và khóa/mở khóa tài khoản.*

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Quản trị viên
    participant View as AdminUsersScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant AdminRouter as Admin Router (Port 8007)
    participant DB as MySQL (trawime_db)

    alt Xem danh sách người dùng (List Users)
        Admin->>View: Mở tab Quản trị -> Chọn "Quản lý Người dùng"
        View->>Api: getAdminUsers(search_query, role_filter)
        Api->>Gateway: GET /api/admin/users?search=... + JWT
        Gateway->>Gateway: Xác minh quyền Admin (role == 'admin')
        Gateway->>AdminRouter: Chuyển tiếp yêu cầu
        AdminRouter->>DB: Truy vấn danh sách người dùng theo bộ lọc và từ khóa
        DB-->>AdminRouter: Trả về danh sách người dùng tương ứng
        AdminRouter-->>Gateway: Trả về danh sách dạng JSON
        Gateway-->>Api: Forward kết quả
        Api-->>View: Trả về danh sách Object User
        View-->>Admin: Render danh sách người dùng lên màn hình kèm thông tin trạng thái hoạt động
    else Khóa / Mở khóa tài khoản (Toggle Active Status)
        Admin->>View: Click công tắc Khóa/Mở khóa trên một thẻ User Card
        View->>Api: toggleUserActive(user_id)
        Api->>Gateway: PUT /api/admin/users/{user_id}/toggle-active + JWT
        Gateway->>AdminRouter: Chuyển tiếp yêu cầu
        AdminRouter->>DB: Lấy thông tin vai trò và trạng thái hoạt động của người dùng
        DB-->>AdminRouter: Trả về thông tin người dùng
        
        AdminRouter->>AdminRouter: Kiểm tra (Không tự khóa chính mình / Không khóa các admin khác)
        
        alt Yêu cầu hợp lệ
            AdminRouter->>DB: Cập nhật đảo ngược trạng thái hoạt động của người dùng
            DB-->>AdminRouter: Thành công
            AdminRouter-->>Gateway: Trả về thông báo thành công kèm trạng thái is_active mới
            Gateway-->>Api: Forward kết quả
            Api-->>View: Phản hồi thành công
            View-->>Admin: Thay đổi trạng thái Switch hiển thị và báo "Đã thay đổi trạng thái tài khoản"
        else Yêu cầu vi phạm (Ví dụ: Admin tự khóa chính mình)
            AdminRouter-->>Gateway: Trả về lỗi 400 Bad Request (Không thể thực hiện tác vụ này)
            Gateway-->>Api: Forward lỗi
            Api-->>View: Phản hồi lỗi
            View-->>Admin: Hiển thị cảnh báo lỗi "Không thể tự khóa tài khoản của chính mình"
        end
    end
```

---

## 🗺️ 10. Chức năng Quản lý Địa điểm & Danh mục (Location Service)
*Quản trị viên Thêm, Sửa, Xóa địa điểm; Tải lên hình ảnh địa danh; tự động liên kết danh mục và dọn dẹp danh mục trống.*

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Quản trị viên
    participant View as AdminLocationsScreen (Flutter UI)
    participant Api as ApiService (HTTP Client)
    participant Gateway as API Gateway (Port 8000)
    participant LocRouter as Location Router (Port 8003)
    participant DB as MySQL (trawime_db)

    alt Tải lên hình ảnh địa danh (Upload Media)
        Admin->>View: Chọn ảnh địa điểm từ thiết bị + Click "Upload ảnh"
        View->>Api: uploadLocationMedia(file)
        Api->>Gateway: POST /api/locations/upload-media (Multipart Form) + JWT
        Gateway->>LocRouter: Chuyển tiếp yêu cầu
        LocRouter->>LocRouter: Lưu file ảnh vào thư mục media/ của hệ thống dưới dạng tên UUID ngẫu nhiên
        LocRouter-->>Gateway: Trả về link ảnh mới (Full URL dạng host/media/uuid.jpg)
        Gateway-->>Api: Forward link ảnh
        Api-->>View: Trả về URL ảnh
        View-->>Admin: Hiển thị ảnh vừa upload lên danh sách ảnh địa điểm
    else Thêm / Sửa địa điểm (Create / Update Location)
        Admin->>View: Điền thông tin địa danh (Tên, địa chỉ, danh mục input...) + Click "Lưu"
        View->>Api: createOrUpdateLocation(data)
        Api->>Gateway: POST/PUT /api/locations + JWT
        Gateway->>LocRouter: Chuyển tiếp yêu cầu
        
        LocRouter->>LocRouter: Phân tích mảng danh mục nhận vào (Categories Input)
        LocRouter->>DB: Kiểm tra các danh mục đã tồn tại trong hệ thống
        DB-->>LocRouter: Trả về các danh mục sẵn có
        LocRouter->>DB: Tạo mới các danh mục chưa có sẵn
        DB-->>LocRouter: Trả về danh sách danh mục hoàn chỉnh
        
        LocRouter->>DB: Lưu thông tin địa điểm và liên kết với các danh mục
        DB-->>LocRouter: Lưu DB thành công
        
        LocRouter->>LocRouter: Quét và dọn dẹp các danh mục mồ côi (Orphan Categories)
        LocRouter->>DB: Xóa bỏ các danh mục trống không liên kết với địa điểm nào
        DB-->>LocRouter: Dọn dẹp DB hoàn tất
        
        LocRouter-->>Gateway: Trả về thông tin địa điểm chi tiết kèm danh sách danh mục đã liên kết
        Gateway-->>Api: Forward kết quả
        Api-->>View: Phản hồi thành công
        View-->>Admin: Thông báo thành công và quay lại màn hình danh sách
    else Xóa địa điểm (Delete Location)
        Admin->>View: Click "Xóa địa danh" trên màn hình Admin
        View->>Api: deleteLocation(location_id)
        Api->>Gateway: DELETE /api/locations/{location_id} + JWT
        Gateway->>LocRouter: Chuyển tiếp yêu cầu
        
        LocRouter->>DB: Xóa thông tin địa điểm theo ID (tự động xóa liên kết liên quan)
        DB-->>LocRouter: Xóa DB thành công
        
        LocRouter->>LocRouter: Quét dọn danh mục mồ côi
        LocRouter->>DB: Quét và dọn dẹp các danh mục không còn sử dụng
        DB-->>LocRouter: Xóa danh mục mồ côi thành công
        
        LocRouter-->>Gateway: Phản hồi 204 No Content
        Gateway-->>Api: Forward kết quả
        Api-->>View: Báo xóa thành công
        View-->>Admin: Xóa dòng địa danh khỏi danh sách hiển thị
    end
```
