# Nhóm chức năng Quản lý Edge Agent (UC-16 – UC-23)

[← Quay lại Tổng quan Use Case](Use-Case-Overview)

Cụm chức năng Quản lý Edge Agent bao gồm 8 Use Case độc lập từ `UC-16` đến `UC-23`, phục vụ toàn bộ vòng đời khởi tạo, cấu hình tuyến đường, giám sát, điều khiển và quản lý trạng thái thiết bị biên:

![Sơ đồ Use Case UC-16-23](assets/uc/UC13.drawio.png)

---

## UC-16: Tạo Agent

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Tạo Agent |
| **Mã Use Case** | `UC-16` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông khởi tạo một định danh Edge Agent mới từ hạn mức suất khả dụng và cấp khóa xác thực kết nối. |
| **Tiền điều kiện** | Nhà quản lý giao thông đã đăng nhập và có số suất Edge Agent khả dụng lớn hơn 0. |
| **Luồng sự kiện chính** | 1. Người dùng chọn chức năng Tạo Agent trong phân hệ quản lý Edge Agent.<br>2. Hệ thống kiểm tra hạn mức suất khả dụng của tài khoản.<br>3. Người dùng nhập thông tin định danh Agent (tên Agent, mô tả khu vực lắp đặt) và thực hiện bước bắt buộc bao gồm (`include`) là Đăng ký tuyến và node cho Agent ([UC-17](#uc-17-đăng-ký-tuyến-và-node-cho-agent)).<br>4. Hệ thống sinh khóa xác thực (API Key / Token) duy nhất cho Agent, trừ 1 suất khả dụng và lưu thông tin Agent mới vào cơ sở dữ liệu. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Hết suất Agent):** Nếu số suất khả dụng bằng 0, hệ thống chặn thao tác tạo mới và gợi ý người dùng chuyển sang chức năng mua thêm suất ([UC-13](UC-02-Account-Billing#uc-13-tạo-đơn-mua-thêm-suất-agent)).<br>- **E2 (Thiếu thông tin định danh):** Hệ thống báo lỗi nếu tên Agent bị bỏ trống hoặc trùng lặp trong phạm vi quản lý. |
| **Hậu điều kiện** | Edge Agent mới được khởi tạo thành công kèm tuyến giám sát và khóa xác thực để thiết bị biên kết nối với hệ thống. |

---

## UC-17: Đăng ký tuyến và node cho Agent

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Đăng ký tuyến và node cho Agent |
| **Mã Use Case** | `UC-17` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Use Case được bao gồm (`include`) trong quy trình tạo Agent (`UC-16`), cho phép gán danh sách các tuyến đường và điểm đo (node) thuộc phạm vi phụ trách của Edge Agent. |
| **Tiền điều kiện** | Nhà quản lý giao thông đang thực hiện quy trình khởi tạo Edge Agent ([UC-16](#uc-16-tạo-agent)). |
| **Luồng sự kiện chính** | 1. Tại bước thiết lập phạm vi giám sát của Agent, hệ thống yêu cầu người dùng khai báo tuyến đường và các node giao thông phụ trách.<br>2. Người dùng lựa chọn một trong hai phương thức mở rộng (`extend`) để cung cấp dữ liệu tuyến/node: Chọn tuyến trên bản đồ ([UC-18](#uc-18-chọn-tuyến-trên-bản-đồ)) hoặc Tải tệp tuyến lên ([UC-19](#uc-19-tải-tệp-tuyến-lên)).<br>3. Hệ thống kiểm tra danh sách tọa độ các node và đoạn tuyến đã chọn, hiển thị bản xem trước để người dùng xác nhận.<br>4. Hệ thống liên kết các tuyến và node này với mã định danh của Edge Agent. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Chưa có node nào được khai báo):** Hệ thống không cho phép hoàn tất tạo Agent nếu danh sách node phụ trách rỗng. |
| **Hậu điều kiện** | Tập hợp tuyến đường và các node giao thông được gán chính xác cho Edge Agent. |

---

## UC-18: Chọn tuyến trên bản đồ

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Chọn tuyến trên bản đồ |
| **Mã Use Case** | `UC-18` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | TomTom API |
| **Mô tả tóm tắt** | Mở rộng (`extend`) từ `UC-17`, cho phép Nhà quản lý giao thông tương tác trực tiếp trên bản đồ số để đánh dấu các điểm nút và dựng hình học tuyến đường qua TomTom API. |
| **Tiền điều kiện** | Người dùng đang ở bước đăng ký tuyến và node cho Agent ([UC-17](#uc-17-đăng-ký-tuyến-và-node-cho-agent)) và có kết nối Internet. |
| **Luồng sự kiện chính** | 1. Người dùng chọn phương thức Chọn tuyến trên bản đồ.<br>2. Người dùng nhấp chọn các điểm đầu, điểm cuối và các điểm giao lộ trung gian (node) trên bản đồ.<br>3. Hệ thống gửi danh sách tọa độ các điểm đã chọn tới TomTom API để tính toán lộ trình bám theo mạng lưới đường bộ thực tế.<br>4. TomTom API trả về chuỗi tọa độ hình học tuyến đường; hệ thống vẽ tuyến lên bản đồ kèm danh sách các node tương ứng. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Lỗi TomTom API hoặc không tìm thấy đường nối):** Hệ thống thông báo không thể dựng lộ trình giữa các điểm đã chọn và cho phép người dùng điều chỉnh lại vị trí điểm trên bản đồ. |
| **Hậu điều kiện** | Hình học tuyến đường và tọa độ các node được trích xuất chính xác từ bản đồ số. |

---

## UC-19: Tải tệp tuyến lên

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Tải tệp tuyến lên |
| **Mã Use Case** | `UC-19` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Mở rộng (`extend`) từ `UC-17`, cho phép Nhà quản lý giao thông nhập hàng loạt dữ liệu tọa độ tuyến đường và các node từ tệp có cấu trúc. |
| **Tiền điều kiện** | Người dùng đang ở bước đăng ký tuyến và node cho Agent ([UC-17](#uc-17-đăng-ký-tuyến-và-node-cho-agent)) và có sẵn tệp dữ liệu tuyến đúng định dạng quy định (JSON/GeoJSON/CSV). |
| **Luồng sự kiện chính** | 1. Người dùng chọn phương thức Tải tệp tuyến lên và chọn tệp từ thiết bị cá nhân.<br>2. Hệ thống đọc nội dung tệp, kiểm tra cấu trúc trường dữ liệu và tính hợp lệ của tọa độ vĩ độ/kinh độ.<br>3. Hệ thống phân tích danh sách tuyến và node từ tệp, đồng thời hiển thị trực quan lên bản đồ xem trước. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Tệp sai định dạng hoặc lỗi cú pháp):** Hệ thống từ chối tệp tải lên, hiển thị chi tiết dòng/trường bị lỗi và yêu cầu tải lại tệp hợp lệ.<br>- **E2 (Tọa độ nằm ngoài phạm vi hợp lệ):** Hệ thống cảnh báo nếu giá trị kinh độ hoặc vĩ độ vượt ngoài miền giá trị địa lý chuẩn. |
| **Hậu điều kiện** | Dữ liệu tuyến và danh sách node từ tệp được nạp thành công vào biểu mẫu đăng ký của Agent. |

---

## UC-20: Giám sát Agent

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Giám sát Agent |
| **Mã Use Case** | `UC-20` |
| **Tác nhân chính** | Nhà quản lý giao thông, Quản trị viên hệ thống |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép theo dõi trạng thái hoạt động, tín hiệu heartbeat, tài nguyên thiết bị và dữ liệu quan sát/dự báo do Edge Agent gửi về. |
| **Tiền điều kiện** | Người dùng đã đăng nhập dưới vai trò Nhà quản lý giao thông hoặc Quản trị viên hệ thống. |
| **Luồng sự kiện chính** | 1. Người dùng truy cập danh sách Edge Agent (Nhà quản lý giao thông xem các Agent thuộc sở hữu; Quản trị viên hệ thống xem toàn bộ Agent trên nền tảng).<br>2. Người dùng chọn một Edge Agent cần giám sát để mở bảng điều khiển chi tiết.<br>3. Hệ thống hiển thị trạng thái kết nối (Trực tuyến / Ngoại tuyến), thời điểm nhận heartbeat gần nhất, thông số tài nguyên (CPU, RAM), phiên bản cấu hình/mô hình đang chạy và biểu đồ dữ liệu giao thông thu thập được. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Lọc và tìm kiếm Agent):** Người dùng lọc danh sách theo trạng thái hoạt động hoặc tìm kiếm theo tên/mã Agent.<br>- **E1 (Agent chưa từng kết nối):** Hệ thống hiển thị trạng thái Chưa kích hoạt và ghi chú chưa nhận được tín hiệu đầu tiên từ thiết bị biên. |
| **Hậu điều kiện** | Người dùng nắm bắt đầy đủ tình trạng vận hành và hiệu năng của Edge Agent theo thời gian thực. |

---

## UC-21: Cấu hình Agent từ xa

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Cấu hình Agent từ xa |
| **Mã Use Case** | `UC-21` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông điều chỉnh các tham số vận hành của Edge Agent từ giao diện web để thiết bị biên tự động đồng bộ về. |
| **Tiền điều kiện** | Nhà quản lý giao thông đã đăng nhập và Edge Agent thuộc quyền sở hữu của người dùng. |
| **Luồng sự kiện chính** | 1. Người dùng mở thẻ Cấu hình từ xa của một Edge Agent cụ thể.<br>2. Hệ thống tải bộ tham số cấu hình hiện hành (chu kỳ gửi dữ liệu quan sát, chu kỳ gửi heartbeat, ngưỡng cảnh báo ùn tắc, tham số suy luận mô hình).<br>3. Người dùng chỉnh sửa các giá trị tham số mong muốn và nhấn Lưu cấu hình.<br>4. Hệ thống kiểm tra tính hợp lệ của tham số, tăng số phiên bản cấu hình và đưa vào hàng đợi chờ Edge Agent đồng bộ ở lần kết nối tiếp theo ([UC-29](UC-05-Device-FL-Integration#uc-29-đồng-bộ-heartbeat-và-nhận-lệnh-điều-khiển)). |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Tham số ngoài ngưỡng cho phép):** Hệ thống cảnh báo và không cho phép lưu nếu chu kỳ gửi dữ liệu hoặc ngưỡng cảnh báo nằm ngoài giới hạn an toàn. |
| **Hậu điều kiện** | Phiên bản cấu hình mới được lưu trữ trên máy chủ và sẵn sàng đẩy xuống Edge Agent. |

---

## UC-22: Điều khiển Edge Agent từ xa

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Điều khiển Edge Agent từ xa |
| **Mã Use Case** | `UC-22` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông gửi các lệnh tác vụ từ xa (khởi động lại tiến trình, tạm dừng/tiếp tục thu thập dữ liệu, kích hoạt cập nhật mô hình) tới thiết bị biên. |
| **Tiền điều kiện** | Nhà quản lý giao thông đã đăng nhập và Edge Agent đang ở trạng thái hoạt động. |
| **Luồng sự kiện chính** | 1. Người dùng truy cập bảng điều khiển của Edge Agent và chọn mục Điều khiển từ xa.<br>2. Người dùng chọn loại lệnh cần thực thi (ví dụ: Khởi động lại Agent, Tạm dừng thu thập, Tiếp tục thu thập, Cập nhật mô hình) và xác nhận gửi lệnh.<br>3. Hệ thống ghi nhận lệnh vào hàng đợi lệnh của Agent với trạng thái Đang chờ thực thi.<br>4. Khi Edge Agent đồng bộ heartbeat ([UC-29](UC-05-Device-FL-Integration#uc-29-đồng-bộ-heartbeat-và-nhận-lệnh-điều-khiển)), hệ thống truyền lệnh xuống thiết bị và cập nhật kết quả thực thi lên giao diện. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Hủy lệnh đang chờ):** Nếu lệnh chưa được Agent tiếp nhận, người dùng có thể hủy lệnh khỏi hàng đợi.<br>- **E1 (Agent ngoại tuyến):** Hệ thống cảnh báo Agent hiện đang ngoại tuyến và lệnh sẽ chỉ được thực thi khi thiết bị kết nối lại. |
| **Hậu điều kiện** | Lệnh điều khiển được xếp hàng và đồng bộ xuống Edge Agent kèm trạng thái phản hồi kết quả. |

---

## UC-23: Quản lý trạng thái Agent

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Quản lý trạng thái Agent |
| **Mã Use Case** | `UC-23` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông kích hoạt, vô hiệu hóa tạm thời hoặc xóa/thu hồi Edge Agent không còn sử dụng để giải phóng hạn mức suất. |
| **Tiền điều kiện** | Nhà quản lý giao thông đã đăng nhập và sở hữu ít nhất một Edge Agent. |
| **Luồng sự kiện chính** | 1. Người dùng chọn chức năng Quản lý trạng thái tại trang chi tiết hoặc danh sách Edge Agent.<br>2. Người dùng lựa chọn thao tác phù hợp: Vô hiệu hóa (tạm khóa khóa xác thực của Agent), Kích hoạt lại (mở khóa hoạt động) hoặc Xóa Agent.<br>3. Hệ thống yêu cầu xác nhận đối với thao tác vô hiệu hóa hoặc xóa vĩnh viễn.<br>4. Hệ thống cập nhật trạng thái mới của Agent; nếu thực hiện Xóa Agent, hệ thống thu hồi khóa xác thực và hoàn trả lại 1 suất khả dụng vào hạn mức của người dùng. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Hủy thao tác):** Người dùng hủy xác nhận; trạng thái hiện tại của Edge Agent được giữ nguyên. |
| **Hậu điều kiện** | Trạng thái hoạt động và quyền truy cập API của Edge Agent được cập nhật ngay lập tức trên hệ thống. |
