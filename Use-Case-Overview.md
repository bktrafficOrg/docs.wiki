# Đặc tả Use Case hệ thống BKTraffic

Trang này tổng hợp danh sách tác nhân và toàn bộ 30 Use Case của hệ thống **BKTraffic**, được phân chia thành 5 nhóm chức năng.

---

## 1. Danh sách tác nhân hệ thống

### 1.1. Tác nhân con người

| STT | Tên tác nhân | Mô tả vai trò |
| :---: | :--- | :--- |
| 1 | **Khách vãng lai** | Người dùng truy cập công khai không cần đăng nhập để xem bản đồ giao thông thời gian thực, định vị, tìm địa điểm, xem chi tiết node và dự báo theo khung giờ. |
| 2 | **Nhà quản lý giao thông** | Người dùng có tài khoản vận hành giám sát giao thông; quản lý hồ sơ cá nhân, mua thêm suất Agent, khởi tạo, cấu hình, điều khiển từ xa và giám sát các Edge Agent của mình. |
| 3 | **Quản trị viên hệ thống** | Người quản trị cao nhất, chịu trách nhiệm quản lý tài khoản người dùng, giám sát toàn bộ Edge Agent và khởi tạo, cấu hình, giám sát các FL Server. |

### 1.2. Tác nhân hệ thống / máy

| STT | Tên tác nhân | Mô tả vai trò |
| :---: | :--- | :--- |
| 1 | **Edge Agent** | Thiết bị/tiến trình biên đặt tại nút giao thông; gửi dữ liệu quan sát, dự báo và duy trì heartbeat định kỳ để nhận cấu hình, lệnh điều khiển từ xa. |
| 2 | **FL Server** | Máy chủ Học liên kết; đồng bộ cấu hình huấn luyện, danh sách Agent được cấp quyền và gửi báo cáo kết quả các vòng huấn luyện về BKTraffic. |
| 3 | **CARTO** | Dịch vụ cung cấp lớp bản đồ nền (basemap) phục vụ hiển thị tình trạng và dự báo giao thông. |
| 4 | **TomTom API** | Dịch vụ bản đồ ngoài hỗ trợ giải mã địa chỉ từ tọa độ GPS, tìm kiếm địa điểm và dựng hình học tuyến đường. |
| 5 | **Google OAuth** | Dịch vụ xác thực bên thứ ba hỗ trợ đăng ký và đăng nhập nhanh bằng tài khoản Google. |
| 6 | **Resend** | Dịch vụ gửi email tự động cấp mã OTP 6 chữ số trong quy trình khôi phục mật khẩu. |
| 7 | **payOS** | Cổng thanh toán trực tuyến xử lý giao dịch và đối soát tự động khi mua thêm suất Edge Agent. |

---

## 2. Danh mục tổng hợp Use Case

| Mã UC | Tên Use Case | Nhóm / Cụm chức năng | Tác nhân (Chính / Phụ) |
| :---: | :--- | :--- | :--- |
| [UC-01](UC-01-Public-Map#uc-01-xem-tình-trạng-giao-thông-thời-gian-thực) | Xem tình trạng giao thông thời gian thực | Bản đồ công khai | **Chính:** Khách vãng lai<br>**Phụ:** CARTO |
| [UC-02](UC-01-Public-Map#uc-02-định-vị-vị-trí-hiện-tại) | Định vị vị trí hiện tại | Bản đồ công khai | **Chính:** Khách vãng lai<br>**Phụ:** TomTom API |
| [UC-03](UC-01-Public-Map#uc-03-tìm-kiếm-địa-điểm) | Tìm kiếm địa điểm | Bản đồ công khai | **Chính:** Khách vãng lai<br>**Phụ:** TomTom API |
| [UC-04](UC-01-Public-Map#uc-04-xem-chi-tiết-node-giao-thông) | Xem chi tiết node giao thông | Bản đồ công khai | **Chính:** Khách vãng lai<br>**Phụ:** CARTO |
| [UC-05](UC-01-Public-Map#uc-05-xem-dự-báo-giao-thông-theo-khung-giờ) | Xem dự báo giao thông theo khung giờ | Bản đồ công khai | **Chính:** Khách vãng lai<br>**Phụ:** CARTO |
| [UC-06](UC-01-Public-Map#uc-06-tra-cứu-hướng-dẫn-và-tùy-chỉnh-giao-diện) | Tra cứu hướng dẫn và tùy chỉnh giao diện | Bản đồ công khai | **Chính:** Khách vãng lai, Nhà quản lý giao thông, Quản trị viên hệ thống |
| [UC-07](UC-02-Account-Billing#uc-07-đăng-ký-tài-khoản) | Đăng ký tài khoản | Tài khoản & Xác thực | **Chính:** Nhà quản lý giao thông<br>**Phụ:** Google OAuth |
| [UC-08](UC-02-Account-Billing#uc-08-đăng-nhập) | Đăng nhập | Đăng nhập & Đăng xuất | **Chính:** Nhà quản lý giao thông, Quản trị viên hệ thống<br>**Phụ:** Google OAuth |
| [UC-09](UC-02-Account-Billing#uc-09-đăng-xuất) | Đăng xuất | Đăng nhập & Đăng xuất | **Chính:** Nhà quản lý giao thông, Quản trị viên hệ thống |
| [UC-10](UC-02-Account-Billing#uc-10-khôi-phục-hoặc-đổi-mật-khẩu) | Khôi phục hoặc đổi mật khẩu | Tài khoản & Xác thực | **Chính:** Nhà quản lý giao thông<br>**Phụ:** Resend |
| [UC-11](UC-02-Account-Billing#uc-11-quản-lý-hồ-sơ-và-tài-khoản-cá-nhân) | Quản lý hồ sơ và tài khoản cá nhân | Tài khoản & Xác thực | **Chính:** Nhà quản lý giao thông |
| [UC-12](UC-02-Account-Billing#uc-12-xem-hạn-mức-và-lịch-sử-đơn-mua-suất-agent) | Xem hạn mức và lịch sử đơn mua suất Agent | Thanh toán & Hạn mức | **Chính:** Nhà quản lý giao thông |
| [UC-13](UC-02-Account-Billing#uc-13-tạo-đơn-mua-thêm-suất-agent) | Tạo đơn mua thêm suất Agent | Mua thêm suất Agent | **Chính:** Nhà quản lý giao thông |
| [UC-14](UC-02-Account-Billing#uc-14-thanh-toán-đơn-mua-suất-agent) | Thanh toán đơn mua suất Agent | Mua thêm suất Agent | **Chính:** Nhà quản lý giao thông<br>**Phụ:** payOS |
| [UC-15](UC-02-Account-Billing#uc-15-hủy-đơn-chưa-thanh-toán) | Hủy đơn chưa thanh toán | Mua thêm suất Agent | **Chính:** Nhà quản lý giao thông<br>**Phụ:** payOS |
| [UC-16](UC-03-Edge-Agent#uc-16-tạo-agent) | Tạo Agent | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông |
| [UC-17](UC-03-Edge-Agent#uc-17-đăng-ký-tuyến-và-node-cho-agent) | Đăng ký tuyến và node cho Agent | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông |
| [UC-18](UC-03-Edge-Agent#uc-18-chọn-tuyến-trên-bản-đồ) | Chọn tuyến trên bản đồ | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông<br>**Phụ:** TomTom API |
| [UC-19](UC-03-Edge-Agent#uc-19-tải-tệp-tuyến-lên) | Tải tệp tuyến lên | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông |
| [UC-20](UC-03-Edge-Agent#uc-20-giám-sát-agent) | Giám sát Agent | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông, Quản trị viên hệ thống |
| [UC-21](UC-03-Edge-Agent#uc-21-cấu-hình-agent-từ-xa) | Cấu hình Agent từ xa | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông |
| [UC-22](UC-03-Edge-Agent#uc-22-điều-khiển-edge-agent-từ-xa) | Điều khiển Edge Agent từ xa | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông |
| [UC-23](UC-03-Edge-Agent#uc-23-quản-lý-trạng-thái-agent) | Quản lý trạng thái Agent | Quản lý Edge Agent | **Chính:** Nhà quản lý giao thông |
| [UC-24](UC-04-System-Admin#uc-24-quản-lý-người-dùng-và-trạng-thái-tài-khoản) | Quản lý người dùng và trạng thái tài khoản | Quản trị hệ thống | **Chính:** Quản trị viên hệ thống |
| [UC-25](UC-04-System-Admin#uc-25-tạo-fl-server) | Tạo FL Server | Quản lý FL Server | **Chính:** Quản trị viên hệ thống |
| [UC-26](UC-04-System-Admin#uc-26-cấu-hình-fl-server-từ-xa-và-quyền-tham-gia-của-agent) | Cấu hình FL Server từ xa và quyền tham gia của Agent | Quản lý FL Server | **Chính:** Quản trị viên hệ thống |
| [UC-27](UC-04-System-Admin#uc-27-giám-sát-fl-server) | Giám sát FL Server | Quản lý FL Server | **Chính:** Quản trị viên hệ thống |
| [UC-28](UC-05-Device-FL-Integration#uc-28-gửi-dữ-liệu-quan-sát-và-dự-báo-giao-thông) | Gửi dữ liệu quan sát và dự báo giao thông | Tích hợp thiết bị & Huấn luyện | **Chính:** Edge Agent |
| [UC-29](UC-05-Device-FL-Integration#uc-29-đồng-bộ-heartbeat-và-nhận-lệnh-điều-khiển) | Đồng bộ heartbeat và nhận lệnh điều khiển | Tích hợp thiết bị & Huấn luyện | **Chính:** Edge Agent |
| [UC-30](UC-05-Device-FL-Integration#uc-30-đồng-bộ-cấu-hình-và-báo-cáo-vòng-huấn-luyện) | Đồng bộ cấu hình và báo cáo vòng huấn luyện | Tích hợp thiết bị & Huấn luyện | **Chính:** FL Server |
