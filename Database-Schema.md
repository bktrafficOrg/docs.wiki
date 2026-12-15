# Đặc tả Cơ sở dữ liệu hệ thống BKTraffic

Cơ sở dữ liệu quan hệ của **BKTraffic** được triển khai trên **PostgreSQL**, gồm **18 bảng nghiệp vụ** chuẩn hóa chia thành 5 nhóm chức năng. Kiểu dữ liệu `JSONB` chỉ được dùng có chọn lọc cho thông tin mở rộng và nhật ký thay đổi cấu hình.

## Tổng quan lược đồ 18 bảng

![Lược đồ quan hệ tổng quan 18 bảng nghiệp vụ trong PostgreSQL](assets/db/db_overal.webp)

### Quy ước ký hiệu & Nguyên tắc thiết kế

* **Ràng buộc khóa ngoại cứng (`FK` — đường liền nét):** Áp dụng cho các quan hệ sở hữu và cấu trúc đang vận hành (như `users -> refresh_sessions`, `agents -> agent_nodes`, `fl_servers -> fl_server_agent_access`) để bảo đảm toàn vẹn tham chiếu.
* **Tham chiếu mềm (`REF` — đường nét đứt):** Áp dụng cho các bảng lịch sử, giao dịch, dữ liệu giao thông và kiểm toán (`quota_orders`, `audit_logs`, `node_observations`, `node_submissions`, `fl_round_history`, `fl_config_audit_logs`) nhằm **bảo toàn toàn bộ dữ liệu lịch sử** ngay cả khi tài khoản, thiết bị biên hoặc nút đường bị xóa.
* **An toàn giao dịch & Tối ưu truy vấn:** Các nghiệp vụ cập nhật đa bảng (đối soát thanh toán cộng hạn mức, đăng ký topology H3) chạy trong PostgreSQL transaction; hệ thống đánh chỉ mục theo ô lưới không gian H3, chuỗi thời gian và mốc hết hạn.
* Ký hiệu `?` biểu thị cột cho phép giá trị `NULL`.

---

## 1. Nhóm bảng Tài khoản và Thanh toán

Quản lý định danh người dùng, xoay vòng phiên đăng nhập, đơn mua thêm suất Edge Agent qua payOS và nhật ký kiểm toán toàn hệ thống (phân tách tác nhân người `HUMAN` từ `users` và tác nhân máy `MACHINE` từ `agents`).

![Sơ đồ nhóm bảng tài khoản, phiên đăng nhập, thanh toán và kiểm toán](assets/db/user.webp)

| Bảng | Khóa / Cột cốt lõi | Vai trò & Quan hệ chính |
| :--- | :--- | :--- |
| **`users`** | `id` (`PK`, `uuid`), `email` (`UQ`, `text`), `role` (`text`), `agentQuota` (`bigint`), `...` | Lưu thông tin tài khoản, vai trò (`USER`/`ADMIN`) và tổng hạn mức suất Edge Agent (mặc định 1). |
| **`refresh_sessions`** | `id` (`PK`, `uuid`), `userId` (`FK`, `uuid`), `expiresAt` (`timestamptz`), `...` | Lưu vòng đời phiên làm mới (7 ngày), hỗ trợ cơ chế xoay vòng và thu hồi phiên khi đổi mật khẩu hoặc khóa tài khoản. |
| **`quota_orders`** | `id` (`PK`, `uuid`), `orderCode` (`UQ`, `bigint`), `userId` (`REF`, `uuid`), `quantity` (`integer`), `status` (`text`), `...` | Lưu đơn mua thêm suất Agent, mã đơn duy nhất đối soát webhook payOS và trạng thái (`PENDING_PAYMENT`, `PAID`, `EXPIRED`, `CANCELLED`). |
| **`audit_logs`** | `id` (`PK`, `text`), `actorId` (`REF`, `text`), `actorType` (`text`), `action` (`text`), `...` | Ghi vết kiểm toán mọi thao tác nhạy cảm từ người dùng (`HUMAN`) và thiết bị biên (`MACHINE`). |

---

## 2. Nhóm bảng Edge Agent và Topology

Quản lý vòng đời thiết bị biên, hàng đợi lệnh điều khiển từ xa, tập đoạn đường (`nodes`), lập chỉ mục vùng phủ lưới lục giác **H3**, bí danh hiển thị và đồ thị liên kết có hướng phục vụ mô hình GCN–LSTM tại biên.

![Sơ đồ nhóm bảng Edge Agent, nút giao thông và topology](assets/db/agent.webp)

| Bảng | Khóa / Cột cốt lõi | Vai trò & Quan hệ chính |
| :--- | :--- | :--- |
| **`agents`** | `id` (`PK`, `uuid`), `ownerId` (`FK`, `uuid ?`), `name` (`text ?`), `status` (`text`), `...` | Hồ sơ thiết bị biên, thuộc sở hữu của `users`, lưu trạng thái vòng đời (`DRAFT`, hoạt động, tạm dừng, thu hồi), chế độ `PUBLIC`/`PRIVATE` và giá trị băm khóa API. |
| **`agent_commands`** | `id` (`PK`, `uuid`), `agentId` (`FK`, `uuid`), `command` (`text`), `status` (`text`), `...` | Hàng đợi lệnh điều khiển từ xa (tổng hợp dữ liệu, huấn luyện cục bộ) kèm thời hạn hiệu lực 5 phút và trạng thái thực thi. |
| **`nodes`** | `id` (`PK`, `uuid`), `freeFlowSpeed` (`float8 ?`), `...` | Lưu thực thể đoạn đường chuẩn hóa dùng chung toàn mạng lưới kèm vận tốc dòng tự do tham chiếu. |
| **`node_h3_cells`** | `nodeId` (`PK/FK`, `uuid`), `position` (`PK`, `integer`), `cell` (`text`) | Tập ô lưới lục giác H3 phủ đoạn đường, dùng để khớp trùng vùng phủ ($\ge 50\%$) và tăng tốc truy vấn bản đồ theo khu vực. |
| **`agent_nodes`** | `agentId` (`PK/FK`, `uuid`), `nodeId` (`PK/FK`, `uuid`), `position` (`integer`), `lastSubmission` (`timestamptz ?`), `...` | Bảng liên kết nhiều–nhiều xác định phạm vi các nút thuộc quyền quản lý của từng Edge Agent và mốc gửi dữ liệu gần nhất. |
| **`agent_node_aliases`** | `agentId` (`PK/FK`, `uuid`), `position` (`PK`, `integer`), `nodeId` (`FK`, `uuid`), `name` (`text`), `...` | Lưu tên gợi nhớ / bí danh riêng do chủ sở hữu Agent đặt cho từng nút trong phạm vi giám sát. |
| **`agent_connections`** | `agentId` (`PK/FK`, `uuid`), `position` (`PK`, `integer`), `source` (`FK`, `uuid`), `target` (`FK`, `uuid`) | Lưu các cạnh có hướng (`source -> target` tham chiếu `nodes`) tạo thành đồ thị topology (`edge_index`, tối đa 2.000 liên kết/Agent). |

---

## 3. Nhóm bảng Dữ liệu giao thông

Lưu trữ tách biệt số liệu tốc độ quan sát thực tế theo khung 15 phút và các bản ghi dự báo đa khung giờ do Edge Agent công khai gửi lên. Cả hai bảng đều dùng tham chiếu mềm (`REF`) tới `agents` và `nodes` để bảo toàn chuỗi dữ liệu lịch sử.

![Sơ đồ nhóm bảng dữ liệu quan sát và dự báo giao thông](assets/db/observe%26prediction.webp)

| Bảng | Khóa / Cột cốt lõi | Vai trò & Quan hệ chính |
| :--- | :--- | :--- |
| **`node_observations`** | `id` (`PK`, `text`), `agentId` (`REF`, `uuid`), `nodeId` (`REF`, `uuid`), `bucketStart` (`timestamptz`), `observedSpeed` (`float8`), `...` | Lưu tốc độ lưu thông thực tế đo được theo khung thời gian chuẩn 15 phút, phục vụ API `/map/now`. |
| **`node_submissions`** | `id` (`PK`, `text`), `agentId` (`REF`, `uuid ?`), `nodeId` (`REF`, `uuid ?`), `timestamp` (`timestamptz ?`), `generatedAt` (`timestamptz ?`), `speedRatio` (`float8 ?`), `...` | Lưu kết quả dự báo tỷ lệ tốc độ theo lưới 5 phút kèm thời điểm sinh dự báo (`generatedAt`) để tính trọng số tuổi dự báo và hợp nhất đa nguồn cho API `/map/forecast`. |

---

## 4. Nhóm bảng Quản lý máy chủ Học liên kết (FL Server)

Hỗ trợ kiến trúc **đa mô hình, đa phiên bản**, cho phép khởi tạo đồng thời nhiều FL Server độc lập, kiểm soát cập nhật cấu hình lạc quan theo phiên bản (`configVersion`) và phân luồng quyền tham gia của từng nhóm Edge Agent tương thích.

![Sơ đồ nhóm bảng quản lý FL Server, phân quyền Agent và nhật ký cấu hình](assets/db/fl.webp)

| Bảng | Khóa / Cột cốt lõi | Vai trò & Quan hệ chính |
| :--- | :--- | :--- |
| **`fl_servers`** | `id` (`PK`, `uuid`), `name` (`text`), `configVersion` (`bigint`), `training_enabled` (`boolean`), `...` | Lưu thông tin máy chủ điều phối FL, cờ bật/tắt huấn luyện, số hiệu phiên bản cấu hình, tham số FedProx và ngưỡng cổng kiểm soát chất lượng. |
| **`fl_server_agent_access`** | `serverId` (`PK/FK`, `uuid`), `kind` (`PK`, `text`), `agentId` (`PK/FK`, `uuid`), `position` (`integer`) | Bảng phân quyền ánh xạ Edge Agent vào từng FL Server tương ứng theo loại chính sách (`WHITELIST` / `MANUAL`), bảo đảm trao đổi đúng dòng mô hình. |
| **`fl_config_audit_logs`** | `id` (`PK`, `text`), `serverId` (`REF`, `uuid`), `changedBy` (`REF`, `uuid`), `timestamp` (`timestamptz`), `...` | Nhật ký lưu vết mọi thay đổi cấu hình FL Server theo từng quản trị viên (`changedBy -> users`) và thời điểm thay đổi. |

---

## 5. Nhóm bảng Huấn luyện học liên kết

Ghi nhận song song tiến độ huấn luyện cục bộ trên từng Edge Agent và lịch sử các vòng tổng hợp toàn cục trên từng FL Server.

![Sơ đồ nhóm bảng huấn luyện cục bộ tại Edge Agent và lịch sử vòng FL](assets/db/learning.webp)

| Bảng | Khóa / Cột cốt lõi | Vai trò & Quan hệ chính |
| :--- | :--- | :--- |
| **`agent_local_training`** | `agentId` (`PK/FK`, `uuid`), `trainedAt` (`PK`, `timestamptz`), `status` (`text`), `trainLoss` (`float8 ?`), `...` | Lưu lịch sử các lượt huấn luyện cục bộ tại Edge Agent cùng trạng thái và chỉ số sai số (`trainLoss`, MAE, RMSE). |
| **`fl_round_history`** | `id` (`PK`, `text`), `serverId` (`REF`, `uuid`), `roundId` (`text ?`), `roundStatus` (`text`), `...` | Lưu lịch sử từng vòng huấn luyện liên kết do FL Server báo cáo về (trạng thái vòng, số Agent hợp lệ, phiên bản mô hình toàn cục và chỉ số đánh giá). |
