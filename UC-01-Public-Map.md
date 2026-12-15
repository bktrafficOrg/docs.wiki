# Nhóm chức năng Bản đồ công khai (UC-01 – UC-06)

[← Quay lại Tổng quan Use Case](Use-Case-Overview)

---

## UC-01: Xem tình trạng giao thông thời gian thực

![Sơ đồ Use Case UC-01](assets/uc/UC01.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Xem tình trạng giao thông thời gian thực |
| **Mã Use Case** | `UC-01` |
| **Tác nhân chính** | Khách vãng lai |
| **Tác nhân phụ** | CARTO |
| **Mô tả tóm tắt** | Cho phép người dùng quan sát trực quan mật độ, vận tốc và mức độ ùn tắc giao thông theo thời gian thực trên nền bản đồ số. |
| **Tiền điều kiện** | Thiết bị người dùng có kết nối Internet và trình duyệt hỗ trợ hiển thị bản đồ web. |
| **Luồng sự kiện chính** | 1. Người dùng truy cập giao diện bản đồ công khai của BKTraffic.<br>2. Hệ thống tải lớp bản đồ nền từ dịch vụ CARTO và truy vấn dữ liệu quan sát giao thông mới nhất của các tuyến và node đang hoạt động.<br>3. Hệ thống kết xuất các điểm đo (node) và đoạn tuyến giao thông lên bản đồ kèm thang màu biểu thị mức độ thông thoáng hoặc ùn tắc.<br>4. Hệ thống tự động làm mới dữ liệu theo chu kỳ cập nhật để phản ánh tình trạng giao thông hiện hành. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Lỗi dịch vụ bản đồ):** Nếu không tải được dữ liệu nền từ CARTO, hệ thống hiển thị thông báo lỗi tải bản đồ nền và giữ lại dữ liệu trạng thái các node gần nhất.<br>- **E2 (Node mất tín hiệu):** Nếu một node ngừng gửi dữ liệu quá ngưỡng thời gian quy định, hệ thống đánh dấu trạng thái Ngoại tuyến cho node đó. |
| **Hậu điều kiện** | Bản đồ giao thông thời gian thực được hiển thị đầy đủ và cập nhật liên tục trên màn hình người dùng. |

---

## UC-02: Định vị vị trí hiện tại

![Sơ đồ Use Case UC-02](assets/uc/UC02.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Định vị vị trí hiện tại |
| **Mã Use Case** | `UC-02` |
| **Tác nhân chính** | Khách vãng lai |
| **Tác nhân phụ** | TomTom API |
| **Mô tả tóm tắt** | Xác định tọa độ địa lý hiện tại của người dùng, chuyển đổi sang địa chỉ thực tế và đưa tâm bản đồ về khu vực xung quanh người dùng. |
| **Tiền điều kiện** | Người dùng đang ở giao diện bản đồ công khai và trình duyệt hỗ trợ dịch vụ định vị (Geolocation). |
| **Luồng sự kiện chính** | 1. Người dùng nhấn nút Định vị vị trí hiện tại trên thanh công cụ bản đồ.<br>2. Trình duyệt yêu cầu quyền truy cập vị trí và thu nhận tọa độ GPS (vĩ độ, kinh độ) của thiết bị.<br>3. Hệ thống gửi tọa độ tới TomTom API để giải mã địa chỉ ngược (reverse geocoding).<br>4. Hệ thống di chuyển tâm bản đồ, phóng to tới vị trí hiện tại, hiển thị điểm đánh dấu kèm thông tin địa chỉ tương ứng. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Từ chối quyền định vị):** Nếu người dùng từ chối cấp quyền truy cập vị trí, hệ thống thông báo hướng dẫn bật quyền định vị và giữ nguyên vùng nhìn hiện tại.<br>- **E1 (Lỗi TomTom API):** Nếu TomTom API không phản hồi tên địa chỉ, hệ thống vẫn di chuyển bản đồ về tọa độ GPS và hiển thị giá trị tọa độ thô. |
| **Hậu điều kiện** | Tâm bản đồ được căn chỉnh đúng vị trí hiện tại của người dùng kèm điểm đánh dấu trực quan. |

---

## UC-03: Tìm kiếm địa điểm

![Sơ đồ Use Case UC-03](assets/uc/UC03.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Tìm kiếm địa điểm |
| **Mã Use Case** | `UC-03` |
| **Tác nhân chính** | Khách vãng lai |
| **Tác nhân phụ** | TomTom API |
| **Mô tả tóm tắt** | Cho phép người dùng tìm kiếm nhanh địa chỉ, giao lộ hoặc tuyến đường để kiểm tra tình hình giao thông tại khu vực mong muốn. |
| **Tiền điều kiện** | Người dùng đang ở giao diện bản đồ công khai và có kết nối Internet. |
| **Luồng sự kiện chính** | 1. Người dùng nhập từ khóa tên đường, địa danh hoặc địa chỉ vào thanh tìm kiếm trên bản đồ.<br>2. Hệ thống gửi truy vấn tìm kiếm tới TomTom API.<br>3. TomTom API trả về danh sách các địa điểm gợi ý kèm tọa độ địa lý.<br>4. Người dùng chọn một địa điểm trong danh sách; hệ thống di chuyển tâm bản đồ, phóng to tới vị trí đã chọn và ghim điểm đánh dấu tại đó. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Không có kết quả):** Nếu từ khóa không khớp với địa điểm nào, hệ thống hiển thị thông báo “Không tìm thấy địa điểm phù hợp”.<br>- **E1 (Lỗi kết nối TomTom API):** Hệ thống thông báo dịch vụ tìm kiếm tạm thời gián đoạn và cho phép thử lại. |
| **Hậu điều kiện** | Bản đồ chuyển đến đúng khu vực địa điểm người dùng vừa lựa chọn. |

---

## UC-04: Xem chi tiết node giao thông

![Sơ đồ Use Case UC-04](assets/uc/UC04.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Xem chi tiết node giao thông |
| **Mã Use Case** | `UC-04` |
| **Tác nhân chính** | Khách vãng lai |
| **Tác nhân phụ** | CARTO |
| **Mô tả tóm tắt** | Hiển thị thông tin chi tiết và các chỉ số đo lường giao thông của một điểm đo (node) cụ thể khi người dùng tương tác trên bản đồ. |
| **Tiền điều kiện** | Lớp dữ liệu node giao thông đã được hiển thị trên bản đồ nền CARTO. |
| **Luồng sự kiện chính** | 1. Người dùng nhấp chọn một biểu tượng node giao thông bất kỳ trên bản đồ.<br>2. Hệ thống làm nổi bật node được chọn trên bản đồ CARTO và truy xuất hồ sơ dữ liệu chi tiết của node từ máy chủ.<br>3. Hệ thống hiển thị bảng thông tin chi tiết gồm: tên/mã node, tuyến đường, tọa độ, trạng thái Edge Agent phụ trách, lưu lượng phương tiện, vận tốc trung bình, mức độ ùn tắc và thời điểm cập nhật gần nhất. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Đóng bảng chi tiết):** Người dùng nhấn nút đóng hoặc nhấp ra vùng trống trên bản đồ để thu gọn bảng thông tin.<br>- **E1 (Chưa có dữ liệu đo):** Hệ thống vẫn hiển thị thông tin định danh node và ghi chú “Chưa ghi nhận dữ liệu quan sát”. |
| **Hậu điều kiện** | Thông tin chi tiết và số liệu giao thông của node được hiển thị rõ ràng cho người dùng. |

---

## UC-05: Xem dự báo giao thông theo khung giờ

![Sơ đồ Use Case UC-05](assets/uc/UC05.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Xem dự báo giao thông theo khung giờ |
| **Mã Use Case** | `UC-05` |
| **Tác nhân chính** | Khách vãng lai |
| **Tác nhân phụ** | CARTO |
| **Mô tả tóm tắt** | Cho phép người dùng tra cứu trạng thái giao thông dự báo tại các khung giờ tương lai để chủ động lên kế hoạch di chuyển. |
| **Tiền điều kiện** | Hệ thống đã lưu trữ dữ liệu dự báo giao thông do các Edge Agent gửi lên. |
| **Luồng sự kiện chính** | 1. Người dùng chọn chế độ xem Dự báo hoặc chọn mốc khung giờ dự báo trên giao diện bản đồ.<br>2. Hệ thống truy xuất dữ liệu dự báo tương ứng với mốc thời gian đã chọn.<br>3. Hệ thống cập nhật lại màu sắc trạng thái các tuyến đường/node trên bản đồ CARTO và hiển thị chỉ số dự báo (vận tốc dự kiến, mức độ ùn tắc dự báo) tương ứng với khung giờ đó. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Quay lại thời gian thực):** Người dùng chọn lại mốc Thời gian thực để khôi phục dữ liệu quan sát trực tiếp.<br>- **E1 (Thiếu dữ liệu dự báo):** Với các node chưa có dữ liệu dự báo tại khung giờ đã chọn, hệ thống hiển thị trạng thái Chưa có dự báo. |
| **Hậu điều kiện** | Bản đồ và bảng chỉ số phản ánh đúng tình trạng giao thông dự báo tại khung giờ người dùng chọn. |

---

## UC-06: Tra cứu hướng dẫn và tùy chỉnh giao diện

![Sơ đồ Use Case UC-06](assets/uc/UC06.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Tra cứu hướng dẫn và tùy chỉnh giao diện |
| **Mã Use Case** | `UC-06` |
| **Tác nhân chính** | Khách vãng lai, Nhà quản lý giao thông, Quản trị viên hệ thống |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép tất cả người dùng xem tài liệu hướng dẫn sử dụng, bảng chú giải ký hiệu giao thông và tùy chỉnh chế độ hiển thị giao diện. |
| **Tiền điều kiện** | Người dùng đang truy cập giao diện web của hệ thống BKTraffic. |
| **Luồng sự kiện chính** | 1. Người dùng chọn biểu tượng Hướng dẫn hoặc Tùy chỉnh giao diện trên thanh điều hướng.<br>2. Nếu chọn Hướng dẫn: Hệ thống hiển thị bảng chú giải màu sắc trạng thái giao thông và hướng dẫn thao tác các chức năng.<br>3. Nếu chọn Tùy chỉnh giao diện: Người dùng chuyển đổi chế độ giao diện Sáng/Tối (Light/Dark mode) hoặc bật/tắt các lớp hiển thị phụ trợ trên bản đồ.<br>4. Hệ thống áp dụng ngay thay đổi và lưu tùy chọn vào bộ nhớ cục bộ của trình duyệt. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Đặt lại mặc định):** Người dùng chọn khôi phục cấu hình hiển thị về trạng thái mặc định ban đầu. |
| **Hậu điều kiện** | Người dùng nắm được hướng dẫn sử dụng và giao diện hiển thị theo đúng tùy chỉnh đã chọn. |
