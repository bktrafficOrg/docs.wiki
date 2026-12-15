# Nhóm chức năng Tích hợp thiết bị và Huấn luyện (UC-28 – UC-30)

[← Quay lại Tổng quan Use Case](Use-Case-Overview)

---

## UC-28: Gửi dữ liệu quan sát và dự báo giao thông

![Sơ đồ Use Case UC-28](assets/uc/UC16.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Gửi dữ liệu quan sát và dự báo giao thông |
| **Mã Use Case** | `UC-28` |
| **Tác nhân chính** | Edge Agent |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép thiết bị Edge Agent tự động đẩy dữ liệu đo lường giao thông thực tế và kết quả suy luận dự báo giao thông từ mô hình cục bộ về máy chủ BKTraffic. |
| **Tiền điều kiện** | Edge Agent đã được khởi tạo ([UC-16](UC-03-Edge-Agent#uc-16-tạo-agent)), đang ở trạng thái kích hoạt và có khóa xác thực hợp lệ. |
| **Luồng sự kiện chính** | 1. Edge Agent thu thập dữ liệu cảm biến/camera tại các node trên tuyến được phân công và chạy mô hình dự báo giao thông theo khung giờ.<br>2. Edge Agent đóng gói bản tin gồm: mã định danh Agent, dấu thời gian, dữ liệu quan sát thực tế (lưu lượng, vận tốc, mật độ từng node) và chuỗi giá trị dự báo theo khung giờ.<br>3. Edge Agent gọi API đẩy dữ liệu về BKTraffic kèm khóa xác thực.<br>4. BKTraffic xác thực quyền hợp lệ của Agent, kiểm tra tính toàn vẹn dữ liệu, lưu vào cơ sở dữ liệu chuỗi thời gian và trả về mã phản hồi thành công (`HTTP 200`). |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Xác thực thất bại):** Nếu khóa xác thực không hợp lệ hoặc Agent đã bị khóa/thu hồi, BKTraffic từ chối gói tin (`HTTP 401/403`).<br>- **E2 (Sai định dạng hoặc node không thuộc quyền quản lý):** BKTraffic trả về lỗi (`HTTP 400/422`) và ghi nhật ký từ chối gói tin. |
| **Hậu điều kiện** | Dữ liệu quan sát và dự báo mới nhất được cập nhật vào hệ thống để phục vụ hiển thị trên bản đồ công khai ([UC-01](UC-01-Public-Map#uc-01-xem-tình-trạng-giao-thông-thời-gian-thực), [UC-04](UC-01-Public-Map#uc-04-xem-chi-tiết-node-giao-thông), [UC-05](UC-01-Public-Map#uc-05-xem-dự-báo-giao-thông-theo-khung-giờ)). |

---

## UC-29: Đồng bộ heartbeat và nhận lệnh điều khiển

![Sơ đồ Use Case UC-29](assets/uc/UC17.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Đồng bộ heartbeat và nhận lệnh điều khiển |
| **Mã Use Case** | `UC-29` |
| **Tác nhân chính** | Edge Agent |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Edge Agent gửi tín hiệu duy trì trạng thái sống (heartbeat) định kỳ về hệ thống, đồng thời tiếp nhận cấu hình mới và các lệnh điều khiển từ xa đang chờ thực thi. |
| **Tiền điều kiện** | Edge Agent đang vận hành, có kết nối mạng tới máy chủ BKTraffic và sở hữu thông tin xác thực hợp lệ. |
| **Luồng sự kiện chính** | 1. Theo chu kỳ định sẵn, Edge Agent gửi yêu cầu heartbeat kèm chỉ số tài nguyên thiết bị (CPU, RAM, trạng thái tiến trình, phiên bản cấu hình hiện hành) tới BKTraffic.<br>2. BKTraffic cập nhật thời điểm hoạt động gần nhất và trạng thái Trực tuyến của Edge Agent.<br>3. BKTraffic kiểm tra hàng đợi cấu hình mới ([UC-21](UC-03-Edge-Agent#uc-21-cấu-hình-agent-từ-xa)) và các lệnh điều khiển từ xa ([UC-22](UC-03-Edge-Agent#uc-22-điều-khiển-edge-agent-từ-xa)) dành cho Agent này.<br>4. BKTraffic trả về gói phản hồi chứa bản cập nhật cấu hình (nếu có) và danh sách lệnh điều khiển đang chờ; Edge Agent áp dụng cấu hình, thực thi lệnh và gửi lại trạng thái xác nhận kết quả. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Không có lệnh hoặc cấu hình mới):** BKTraffic phản hồi xác nhận đã nhận heartbeat với danh sách lệnh rỗng.<br>- **E1 (Lỗi thực thi lệnh trên thiết bị):** Edge Agent gửi mã lỗi thực thi về BKTraffic để hiển thị trên giao diện giám sát của Nhà quản lý giao thông ([UC-20](UC-03-Edge-Agent#uc-20-giám-sát-agent)). |
| **Hậu điều kiện** | Trạng thái trực tuyến của Edge Agent được duy trì và các thay đổi cấu hình/lệnh điều khiển từ xa được đồng bộ xuống thiết bị biên. |

---

## UC-30: Đồng bộ cấu hình và báo cáo vòng huấn luyện

![Sơ đồ Use Case UC-30](assets/uc/UC18.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Đồng bộ cấu hình và báo cáo vòng huấn luyện |
| **Mã Use Case** | `UC-30` |
| **Tác nhân chính** | FL Server |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép máy chủ FL Server kéo cấu hình huấn luyện cùng danh sách Edge Agent được cấp quyền từ BKTraffic, đồng thời gửi báo cáo kết quả sau mỗi vòng huấn luyện liên kết. |
| **Tiền điều kiện** | FL Server đã được Quản trị viên khởi tạo trên hệ thống ([UC-25](UC-04-System-Admin#uc-25-tạo-fl-server)) và có khóa xác thực kết nối hợp lệ. |
| **Luồng sự kiện chính** | 1. Trước khi bắt đầu phiên/vòng huấn luyện, FL Server gọi API đồng bộ tới BKTraffic để lấy cấu hình siêu tham số mới nhất và danh sách các Edge Agent được cấp quyền tham gia ([UC-26](UC-04-System-Admin#uc-26-cấu-hình-fl-server-từ-xa-và-quyền-tham-gia-của-agent)).<br>2. BKTraffic xác thực FL Server và trả về gói cấu hình cùng danh sách định danh Agent hợp lệ.<br>3. FL Server điều phối quá trình huấn luyện liên kết với các Edge Agent tham gia.<br>4. Kết thúc mỗi vòng huấn luyện (round), FL Server gửi báo cáo kết quả (số vòng, số lượng Agent tham gia thành công, các chỉ số đánh giá mô hình như Loss/MAE/RMSE, thời gian hoàn thành) về BKTraffic.<br>5. BKTraffic lưu trữ lịch sử vòng huấn luyện và cập nhật trạng thái hoạt động của FL Server. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Khóa xác thực FL Server không hợp lệ):** BKTraffic từ chối yêu cầu đồng bộ và trả về mã lỗi xác thực.<br>- **E2 (Dữ liệu báo cáo thiếu trường bắt buộc):** BKTraffic từ chối lưu bản ghi báo cáo và phản hồi thông báo lỗi định dạng dữ liệu. |
| **Hậu điều kiện** | FL Server vận hành đúng cấu hình quản trị và dữ liệu tiến độ huấn luyện được cập nhật đầy đủ để Quản trị viên giám sát ([UC-27](UC-04-System-Admin#uc-27-giám-sát-fl-server)). |
