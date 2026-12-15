# Nhóm chức năng Quản trị hệ thống và FL Server (UC-24 – UC-27)

[← Quay lại Tổng quan Use Case](Use-Case-Overview)

---

## UC-24: Quản lý người dùng và trạng thái tài khoản

![Sơ đồ Use Case UC-24](assets/uc/UC14.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Quản lý người dùng và trạng thái tài khoản |
| **Mã Use Case** | `UC-24` |
| **Tác nhân chính** | Quản trị viên hệ thống |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Quản trị viên hệ thống tra cứu danh sách tài khoản người dùng, xem thông tin chi tiết, điều chỉnh quyền/hạn mức và khóa hoặc mở khóa trạng thái hoạt động của tài khoản. |
| **Tiền điều kiện** | Người dùng đã đăng nhập với vai trò Quản trị viên hệ thống. |
| **Luồng sự kiện chính** | 1. Quản trị viên truy cập phân hệ Quản lý người dùng.<br>2. Hệ thống hiển thị danh sách toàn bộ tài khoản trên nền tảng kèm bộ lọc tìm kiếm theo tên, email, vai trò và trạng thái hoạt động.<br>3. Quản trị viên chọn một tài khoản để xem thông tin chi tiết, lịch sử hoạt động, số lượng Edge Agent đang quản lý.<br>4. Quản trị viên thực hiện thao tác thay đổi trạng thái tài khoản (Kích hoạt hoặc Khóa tài khoản) và lưu cập nhật. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Tự khóa tài khoản quản trị đang dùng):** Hệ thống ngăn không cho Quản trị viên tự khóa chính tài khoản đang đăng nhập của mình. |
| **Hậu điều kiện** | Trạng thái tài khoản người dùng được cập nhật ngay lập tức và áp dụng cho mọi phiên truy cập. |

---

## Cụm chức năng Quản lý FL Server (UC-25 – UC-27)

Cụm chức năng bao gồm 3 Use Case độc lập sử dụng chung sơ đồ dưới đây: **Tạo FL Server** (`UC-25`), **Cấu hình FL Server từ xa và quyền tham gia của Agent** (`UC-26`) và **Giám sát FL Server** (`UC-27`).

![Sơ đồ Use Case UC-25-27](assets/uc/UC15.drawio.png)

### UC-25: Tạo FL Server

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Tạo FL Server |
| **Mã Use Case** | `UC-25` |
| **Tác nhân chính** | Quản trị viên hệ thống |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Quản trị viên hệ thống khai báo và khởi tạo một máy chủ điều phối Học liên kết (FL Server) mới trên nền tảng BKTraffic. |
| **Tiền điều kiện** | Người dùng đã đăng nhập với vai trò Quản trị viên hệ thống. |
| **Luồng sự kiện chính** | 1. Quản trị viên truy cập phân hệ Quản lý FL Server và chọn nút Tạo FL Server.<br>2. Quản trị viên nhập thông tin định danh máy chủ (tên FL Server, địa chỉ endpoint kết nối, mô tả cụm khu vực phụ trách).<br>3. Hệ thống kiểm tra tính hợp lệ, sinh khóa xác thực kết nối duy nhất cho FL Server và lưu bản ghi mới vào cơ sở dữ liệu. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Trùng tên định danh hoặc sai định dạng endpoint):** Hệ thống cảnh báo và yêu cầu Quản trị viên nhập lại thông tin hợp lệ. |
| **Hậu điều kiện** | FL Server mới được khởi tạo trên hệ thống kèm thông tin xác thực để đồng bộ cấu hình huấn luyện. |

### UC-26: Cấu hình FL Server từ xa và quyền tham gia của Agent

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Cấu hình FL Server từ xa và quyền tham gia của Agent |
| **Mã Use Case** | `UC-26` |
| **Tác nhân chính** | Quản trị viên hệ thống |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Quản trị viên thiết lập siêu tham số huấn luyện Học liên kết từ xa và phân quyền danh sách các Edge Agent được phép tham gia cụm huấn luyện. |
| **Tiền điều kiện** | Đã tồn tại FL Server trên hệ thống ([UC-25](#uc-25-tạo-fl-server)) và người dùng đăng nhập với vai trò Quản trị viên hệ thống. |
| **Luồng sự kiện chính** | 1. Quản trị viên chọn một FL Server và mở mục Cấu hình huấn luyện & Phân quyền Agent.<br>2. Quản trị viên thiết lập các siêu tham số huấn luyện (số vòng huấn luyện, số lượng client tối thiểu mỗi vòng, thuật toán tổng hợp mô hình, lịch kích hoạt huấn luyện).<br>3. Quản trị viên chọn danh sách các Edge Agent được cấp quyền tham gia huấn luyện với FL Server này.<br>4. Quản trị viên nhấn Lưu cấu hình; hệ thống cập nhật phiên bản cấu hình mới để FL Server đồng bộ về ([UC-30](UC-05-Device-FL-Integration#uc-30-đồng-bộ-cấu-hình-và-báo-cáo-vòng-huấn-luyện)). |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Tham số huấn luyện không hợp lệ):** Hệ thống báo lỗi nếu số vòng huấn luyện hoặc số client tối thiểu nhỏ hơn 1. |
| **Hậu điều kiện** | Cấu hình huấn luyện và danh sách Edge Agent được cấp quyền được lưu trữ sẵn sàng cho quá trình đồng bộ máy – máy. |

### UC-27: Giám sát FL Server

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Giám sát FL Server |
| **Mã Use Case** | `UC-27` |
| **Tác nhân chính** | Quản trị viên hệ thống |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Quản trị viên hệ thống theo dõi trạng thái kết nối, tiến độ các vòng huấn luyện liên kết và chỉ số chất lượng mô hình toàn cục trên từng FL Server. |
| **Tiền điều kiện** | Người dùng đã đăng nhập với vai trò Quản trị viên hệ thống. |
| **Luồng sự kiện chính** | 1. Quản trị viên truy cập phân hệ Quản lý FL Server và chọn một FL Server cần theo dõi.<br>2. Hệ thống hiển thị trạng thái kết nối trực tuyến/ngoại tuyến, phiên bản cấu hình đang áp dụng và danh sách Edge Agent đang tham gia cụm.<br>3. Hệ thống hiển thị lịch sử và biểu đồ tiến độ từng vòng huấn luyện (round): số Agent đóng góp thành công, các chỉ số đánh giá mô hình (Loss, MAE, RMSE) và thời gian hoàn thành mỗi vòng. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (FL Server mất kết nối):** Nếu FL Server không gửi báo cáo đồng bộ theo chu kỳ quy định, hệ thống đánh dấu trạng thái Ngoại tuyến. |
| **Hậu điều kiện** | Quản trị viên nắm bắt chính xác tiến độ huấn luyện Học liên kết và tình trạng vận hành của FL Server. |
