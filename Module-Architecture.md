# Đặc tả Kiến trúc Mô-đun Backend (`bktraffic-service`)

Dịch vụ trung tâm **`bktraffic-service`** được xây dựng bằng **NestJS** theo kiến trúc nguyên khối mô-đun hóa (*modular monolith*), tổ chức thành **22 lớp khai báo `@Module`**, chia thành ba cụm chức năng nghiệp vụ và một nhóm mô-đun nền tảng dùng chung.

---

## 1. Định danh và xác thực (5 mô-đun)

Cụm mô-đun đảm nhiệm xác thực người dùng, quản lý phiên làm việc, gửi email OTP, thương mại hóa hạn mức Edge Agent qua payOS và kiểm soát tần suất gọi API phân tán trên Redis.

![Sơ đồ thành phần cụm mô-đun Định danh và xác thực](assets/modules/security.png)

| Mô-đun | Trách nhiệm & Cơ chế cốt lõi | Giao diện / API chính |
| :--- | :--- | :--- |
| **`IdentityModule`** | Đăng ký email/mật khẩu (chuẩn hóa email, kiểm tra trùng, cấp mặc định 1 suất Agent), đăng nhập Google OAuth và liên kết phiên; phát hành JWT truy cập, xoay vòng refresh token khi làm mới và thu hồi phiên khi đăng xuất; đổi mật khẩu và khôi phục qua mã 6 chữ số gửi email (có thời hạn, giới hạn số lần thử, tiêu thụ khi thành công); xem/sửa/xóa hồ sơ và quản trị người dùng (khi đình chỉ sẽ thu hồi quyền truy cập và xử lý các Agent liên quan). | `POST /auth/register`<br>`POST /auth/login`<br>`GET /auth/google`<br>`POST /auth/refresh`<br>`POST /auth/logout`<br>`/auth/password/*`<br>`/users/*`<br>`HumanAuthGuard` |
| **`MailModule`** | Khởi tạo trình gửi SMTP từ cấu hình, chuẩn hóa thông tin người gửi, gửi email văn bản hoặc HTML qua Nodemailer và xuất `MailService` cho luồng gửi mã khôi phục mật khẩu và thư chào mừng (yêu cầu cấu hình SMTP để gửi mã khôi phục). | `MailService` |
| **`BillingModule`** | Trả về hạn mức hiện tại, số suất đã dùng, số suất còn lại và lịch sử đơn có phân trang (tính cả Agent công khai và riêng tư theo trạng thái giữ suất); tạo đơn mua thêm suất và liên kết thanh toán payOS, hỗ trợ hủy đơn chưa thanh toán hoặc đồng bộ trạng thái từ payOS; xác minh webhook, đối chiếu đơn, cập nhật đơn hết hạn theo lịch và cộng hạn mức cùng chuyển trạng thái `PAID` trong một giao dịch PostgreSQL (đảm bảo webhook lặp lại chỉ cộng hạn mức một lần). | `GET /billing/quota`<br>`POST /billing/orders`<br>`POST /billing/orders/:orderCode/sync`<br>`POST /billing/orders/:orderCode/cancel`<br>`POST /billing/webhook/payos` |
| **`RateLimitModule`** | Đăng ký `ThrottlerGuard` toàn cục (mặc định 120 yêu cầu/60 giây mỗi khóa, có thể ghi đè theo endpoint như nhóm xác thực 10 yêu cầu/60 giây), tách khóa theo nhóm endpoint và IP (tuyến dành cho thiết bị dùng nhóm bộ đếm chung) và sử dụng bộ đếm từ `RedisRateLimitModule`. | `ThrottlerGuard` |
| **`RedisRateLimitModule`** | Cung cấp `RedisRateLimitStorage` lưu bộ đếm kèm thời hạn trên Redis để chia sẻ ngân sách gọi API giữa các tiến trình, trả về số lượt, thời điểm hết hạn và trạng thái bị chặn cho guard; trả `HTTP 503` khi bộ đếm không khả dụng. | `RedisRateLimitStorage` |

---

## 2. Điều phối và quản lý Federated Learning (5 mô-đun)

Cụm mô-đun điều phối vòng đời nhiều máy chủ học liên kết (FL Server) độc lập theo cơ chế đa mô hình, đa phiên bản; quản trị vòng đời Edge Agent, khóa thuê phiên hoạt động duy nhất và danh mục phiên bản đóng gói.

![Sơ đồ thành phần cụm mô-đun Điều phối và quản lý Federated Learning](assets/modules/manage.png)

| Mô-đun | Trách nhiệm & Cơ chế cốt lõi | Giao diện / API chính |
| :--- | :--- | :--- |
| **`FlModule`** | Cho phép quản trị viên đăng ký FL Server, sửa địa chỉ kết nối, xoay khóa, xóa khi đủ điều kiện và theo dõi trạng thái; quản lý cấu hình mong muốn (bật huấn luyện, lịch mở vòng, số lượng Agent, tham số FedProx, cổng chất lượng) có kiểm soát phiên bản qua `ETag` và `If-Match`; cung cấp API nội bộ cho FL Server đọc cấu hình, báo phiên bản đã áp dụng, gửi heartbeat và xác minh quyền Agent (kiểm tra chế độ `PUBLIC`, trạng thái Agent, chính sách kết nối và tiếp nhận theo máy chủ); hiển thị lịch sử vòng và nhật ký cấu hình. | `/admin/fl-servers/*`<br>`/internal/fl/servers/:serverId/*`<br>`GET /fl/status` |
| **`FlStorageModule`** | Đăng ký mô hình dữ liệu máy chủ FL, lịch sử vòng và nhật ký cấu hình; xuất `FlRepository` thao tác với PostgreSQL cho truy vấn máy chủ đủ điều kiện, thông tin xác thực, cập nhật cấu hình theo phiên bản, quyền tham gia, heartbeat, phân trang lịch sử và giao dịch lưu thay đổi kèm bản ghi audit. | `FlRepository` |
| **`AgentsModule`** | Quản lý cấp phát theo hạn mức, tạo bản nháp, thêm tuyến/node, chỉnh liên kết, kích hoạt, tạm dừng, hủy bản nháp; cấp khóa API khi kích hoạt hoặc xoay khóa hợp lệ (lưu bản băm); quản lý cấu hình từ xa (`PUBLIC`/`PRIVATE`, lịch và số epoch huấn luyện cục bộ, ngưỡng khung dữ liệu) và đồng bộ metadata/topology hỗ trợ `ETag`; xếp hàng lệnh điều khiển, nhận xác nhận từ đúng Agent, ghi số liệu huấn luyện, tổng hợp trạng thái vận hành và xuất bộ xác thực khóa Agent (khớp tuyến H3 qua `TopologyPlanningModule`). | `/agents/*`<br>`GET /api/agents/me/metadata`<br>`GET /api/agents/me/topology` |
| **`AgentLeaseModule`** | Quản lý lease theo từng Agent trong Redis gắn với `x-instance-id` (mặc định 90 giây), hỗ trợ nhận, gia hạn, xác minh và giải phóng lease (kể cả khi đổi khóa, dừng hoặc thu hồi); trả `HTTP 409` khi xung đột lease và `HTTP 503` khi Redis không khả dụng lúc xác minh hoặc cấp lease. | Dịch vụ nội bộ quản lý Redis Lease |
| **`VersionsModule`** | Cung cấp danh sách thẻ image của Edge Agent và FL Server từ GitHub Container Registry kèm thẻ mới nhất và ngày phát hành (nếu có); sử dụng cache, gộp các lượt tra cứu đồng thời cho cùng thành phần và dự phòng danh mục tĩnh hoặc bản hợp lệ gần nhất khi truy vấn từ xa lỗi. | `GET /api/versions/agent`<br>`GET /api/versions/server` |

---

## 3. Quản lý giao thông, bản đồ và tuyến đường (8 mô-đun)

Cụm mô-đun xử lý không gian lưới lục giác H3, tiếp nhận lô dữ liệu quan sát và dự báo từ biên, hợp nhất kết quả đa nguồn theo khung thời gian chuẩn và cung cấp các API bản đồ công khai.

![Sơ đồ thành phần cụm mô-đun Quản lý giao thông, bản đồ và tuyến đường](assets/modules/traffic.png)

| Mô-đun | Trách nhiệm & Cơ chế cốt lõi | Giao diện / API chính |
| :--- | :--- | :--- |
| **`TopologyModule`** | Tiếp nhận tuyến từ Agent, xác thực đầu vào, gọi `TopologyPlanningModule` khớp node theo vùng phủ H3 và lưu thay đổi vùng phủ cùng danh sách node của Agent trong cùng giao dịch; hỗ trợ truy vấn topology của Agent, gán/gỡ node, chuyển quyền quản lý node và hủy đăng ký Agent theo vai trò/quyền sở hữu; cung cấp API dò đoạn đường gần điểm chọn qua `TomtomModule`. | `POST /topology/register`<br>`GET /topology/snap-to-road`<br>`/topology/agents/:agentId/*` |
| **`TopologyPlanningModule`** | Quy đổi dãy tọa độ tuyến sang chuỗi ô H3 có giới hạn số điểm và số ô duyệt; truy vấn node ứng viên, tính tỷ lệ trùng $\|H_{\text{tuyến}} \cap H_{\text{node}}\| / \|H_{\text{tuyến}}\|$ trên tập ô H3 phân biệt, chọn node đạt ngưỡng cao nhất (phá thế bằng thứ tự mã node) và lập kế hoạch tạo node mới hoặc bổ sung ô H3 còn thiếu; lưu cache quy đổi tuyến trên Redis và tính lại từ tọa độ nếu không đọc được cache. | Dịch vụ nội bộ lập kế hoạch H3 |
| **`TopologyStorageModule`** | Đăng ký mô hình Agent và node, cung cấp `RegistrationRepository` đọc/ghi đồ thị trong giao dịch PostgreSQL, truy vấn node ứng viên theo H3, lưu node mới/vùng phủ mở rộng/quan hệ Agent–node, truy vấn topology theo Agent và tốc độ lưu thông tự do theo node; dùng khóa hàng topology để tuần tự hóa cập nhật cạnh tranh và dọn node mất liên kết khi không còn Agent quản lý. | `RegistrationRepository` |
| **`SubmissionsModule`** | Tiếp nhận lô dự báo của Agent sau khi xác thực khóa, kiểm tra quyền từng node và kiểm tra phạm vi thời gian, tỷ lệ tốc độ, độ tin cậy (từ chối cả lô nếu có bản ghi ngoài phạm vi); chuẩn hóa mốc dự báo nhưng giữ mốc gốc để đối chiếu, ghi phiên bản mô hình, tốc độ tự do và thời hạn dự báo, hỗ trợ trả lại mã cũ cho bản ghi trùng mà không tạo bản sao; tiếp nhận tốc độ quan sát theo khung 15 phút theo bộ ba `(Agent, node, mốc bắt đầu khung)` có kiểm tra chế độ công khai tại backend. | `POST /nodes/submissions`<br>`POST /nodes/:nodeId/submissions`<br>`POST /nodes/observations` |
| **`MapModule`** | Trả hiện trạng giao thông từ quan sát (ưu tiên khung 15 phút hiện tại, dùng khung liền trước khi cần kèm cờ dữ liệu cũ); tổng hợp dự báo theo node và thời điểm từ kết quả mới nhất của các Agent có phiên bản tốc độ tự do tương thích (trung bình có trọng số theo độ mới với 2 kết quả, trung vị từ 3 kết quả trở lên), trả về hình học tuyến, mức giao thông, tốc độ quy đổi và chỉ báo chất lượng; cung cấp cấu hình bản đồ, tìm kiếm, gợi ý và dịch tọa độ ngược qua TomTom có cache. | `GET /map/now`<br>`GET /map/forecast`<br>`GET /map/config`<br>`GET /map/search`<br>`GET /api/locations/suggest`<br>`GET /api/locations/reverse` |
| **`ForecastModule`** | Xuất `ForecastService` quy đổi chuỗi thời gian, số hoặc đối tượng `Date` về mốc gần nhất theo độ dài khung dự báo (mặc định 5 phút), dùng chung cho `SubmissionsModule` và `MapModule` để đồng bộ khóa ghi và đọc, từ chối đầu vào không hợp lệ. | `ForecastService` |
| **`TomtomModule`** | Xuất `TomtomService` phục vụ tìm kiếm/gợi ý địa điểm, dịch tọa độ sang địa chỉ, dò đoạn đường gần nhất và trả dữ liệu đoạn đường cho `MapModule` và `TopologyModule`. | `TomtomService` |
| **`AdminStatisticsModule`** | Tổng hợp số người dùng, số tài khoản đang hoạt động, tổng hạn mức Agent và thống kê topology (tổng số Agent, số Agent bật, các nhóm tình trạng vận hành, tổng số node đếm duy nhất theo đồ thị dùng chung), giới hạn quyền đọc cho quản trị viên. | `GET /admin/stats/users`<br>`GET /admin/stats/topology` |

---

## 4. Mô-đun nền tảng và dùng chung (4 mô-đun)

Nhóm mô-đun hạ tầng đóng vai trò kết nối ứng dụng, quản lý vòng đời giao dịch PostgreSQL, điều phối sự kiện nội bộ và ghi vết kiểm toán toàn hệ thống.

| Mô-đun | Trách nhiệm & Cơ chế cốt lõi |
| :--- | :--- |
| **`AppModule`** | **Mô-đun gốc của ứng dụng:** Nạp cấu hình toàn cục, kết nối `PostgresModule`, `ControlPlaneModule`, `TopologyModule`, `MapModule`, `ForecastModule`, `TomtomModule` và `VersionsModule`; khởi tạo đồ thị phụ thuộc NestJS để dựng ứng dụng HTTP, tạo tài khoản quản trị theo cấu hình và bật các hook tắt ứng dụng. |
| **`ControlPlaneModule`** | **Lắp ghép các mô-đun vận hành:** Nạp `IdentityModule`, `AgentsModule`, `FlModule`, `SubmissionsModule`, `BillingModule`, `AdminStatisticsModule` và `RateLimitModule`; thiết lập bộ phát sự kiện toàn cục để các mô-đun xử lý tác vụ bất đồng bộ/phản ứng như gửi thư chào mừng hoặc thu hồi Agent khi tài khoản bị đình chỉ. |
| **`PostgresModule`** | **Kết nối và giao dịch PostgreSQL:** Cung cấp kết nối toàn cục, khởi tạo lược đồ và chạy migration khi khởi động, hỗ trợ lớp tương thích kiểu Mongoose trên PostgreSQL, quản lý giao dịch (`commit`/`rollback` và tự thử lại lỗi tuần tự hóa hoặc deadlock có thể phục hồi), chạy tác vụ dọn dẹp phiên đăng nhập, quan sát và dự báo hết hạn lưu, đồng thời đóng kết nối khi tắt ứng dụng. |
| **`AuditModule`** | **Nhật ký nghiệp vụ:** Đăng ký mô hình lưu nhật ký và xuất `AuditService` ghi nhận tác nhân, loại tác nhân, hành động, đối tượng đích, thời điểm và dữ liệu mô tả ngay trong phiên giao dịch được truyền vào để tự động hoàn tác khi giao dịch nghiệp vụ `rollback`. |

---

## 5. Phối hợp giữa các cụm mô-đun

Các luồng nghiệp vụ xuyên suốt trong hệ thống được thực hiện bằng cách kết nối trực tiếp các mô-đun giữa các cụm:

| Luồng nghiệp vụ | Cơ chế phối hợp giữa các mô-đun |
| :--- | :--- |
| **Cấp và triển khai Agent** | `IdentityModule` xác thực người thao tác $\rightarrow$ `AgentsModule` kiểm tra hạn mức và điều phối cấp phát $\rightarrow$ `TopologyPlanningModule` khớp tuyến $\rightarrow$ `TopologyStorageModule` ghi quan hệ quản lý node $\rightarrow$ `VersionsModule` cung cấp danh sách image triển khai. |
| **Huấn luyện liên kết** | `FlModule` quản lý cấu hình, quyền tham gia và heartbeat $\rightarrow$ `FlStorageModule` lưu phiên bản, quyền và lịch sử $\rightarrow$ `AgentsModule` cung cấp thông tin và xác thực Agent. |
| **Cập nhật dữ liệu bản đồ** | `SubmissionsModule` tiếp nhận quan sát và dự báo $\rightarrow$ `ForecastModule` thống nhất mốc dự báo khi ghi và đọc $\rightarrow$ `MapModule` tổng hợp dữ liệu với thuộc tính node và trả kết quả qua HTTP. |
