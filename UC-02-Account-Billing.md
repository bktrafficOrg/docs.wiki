# Nhóm chức năng Tài khoản, Xác thực và Thanh toán (UC-07 – UC-15)

[← Quay lại Tổng quan Use Case](Use-Case-Overview)

---

## UC-07: Đăng ký tài khoản

![Sơ đồ Use Case UC-07](assets/uc/UC07.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Đăng ký tài khoản |
| **Mã Use Case** | `UC-07` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Google OAuth |
| **Mô tả tóm tắt** | Cho phép người dùng mới tạo tài khoản Nhà quản lý giao thông bằng email/mật khẩu hoặc thông qua liên kết tài khoản Google. |
| **Tiền điều kiện** | Người dùng chưa đăng nhập vào hệ thống và có kết nối Internet. |
| **Luồng sự kiện chính** | 1. Người dùng truy cập trang Đăng ký tài khoản và chọn một trong hai hình thức kế thừa:<br>2. **Nhánh 1 – Đăng ký bằng email và mật khẩu:** Người dùng nhập họ tên, địa chỉ email, mật khẩu và xác nhận mật khẩu. Hệ thống kiểm tra tính hợp lệ và tính duy nhất của email.<br>3. **Nhánh 2 – Đăng ký bằng tài khoản Google:** Hệ thống chuyển hướng sang Google OAuth để xác thực và tiếp nhận thông tin định danh từ Google.<br>4. Hệ thống khởi tạo tài khoản mới với vai trò Nhà quản lý giao thông, cấp hạn mức suất Agent mặc định và thông báo đăng ký thành công. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Email đã tồn tại):** Hệ thống từ chối tạo mới và thông báo địa chỉ email đã được sử dụng.<br>- **E2 (Dữ liệu không hợp lệ):** Hệ thống cảnh báo nếu mật khẩu không đạt độ mạnh tối thiểu hoặc xác nhận mật khẩu không khớp.<br>- **E3 (Hủy xác thực Google OAuth):** Hệ thống quay lại trang đăng ký và thông báo quá trình xác thực bị hủy. |
| **Hậu điều kiện** | Tài khoản Nhà quản lý giao thông được tạo thành công trong cơ sở dữ liệu và sẵn sàng đăng nhập. |

---

## Cụm chức năng Đăng nhập và Đăng xuất (UC-08 – UC-09)

Hai Use Case **Đăng nhập** (`UC-08`) và **Đăng xuất** (`UC-09`) sử dụng chung sơ đồ dưới đây:

![Sơ đồ Use Case UC-08-09](assets/uc/UC08.drawio.png)

### UC-08: Đăng nhập

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Đăng nhập |
| **Mã Use Case** | `UC-08` |
| **Tác nhân chính** | Nhà quản lý giao thông, Quản trị viên hệ thống |
| **Tác nhân phụ** | Google OAuth |
| **Mô tả tóm tắt** | Xác thực danh tính người dùng để cấp phiên làm việc và điều hướng vào giao diện chức năng theo đúng phân quyền vai trò. |
| **Tiền điều kiện** | Người dùng đã có tài khoản hoạt động trên hệ thống BKTraffic. |
| **Luồng sự kiện chính** | 1. Người dùng mở trang Đăng nhập và chọn một trong hai phương thức kế thừa:<br>2. **Nhánh 1 – Đăng nhập bằng email và mật khẩu:** Người dùng nhập email và mật khẩu; hệ thống kiểm tra thông tin xác thực trong cơ sở dữ liệu.<br>3. **Nhánh 2 – Đăng nhập bằng Google:** Hệ thống chuyển hướng xác thực qua Google OAuth và đối chiếu email liên kết trong hệ thống.<br>4. Hệ thống kiểm tra trạng thái tài khoản, khởi tạo phiên đăng nhập (token) và điều hướng người dùng tới trang quản trị tương ứng với vai trò (Nhà quản lý giao thông hoặc Quản trị viên hệ thống). |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Sai thông tin đăng nhập):** Hệ thống từ chối truy cập và hiển thị thông báo sai email hoặc mật khẩu.<br>- **E2 (Tài khoản bị khóa):** Nếu tài khoản đang ở trạng thái bị vô hiệu hóa bởi Quản trị viên, hệ thống chặn đăng nhập và hiển thị thông báo khóa tài khoản.<br>- **E3 (Lỗi Google OAuth):** Hệ thống thông báo xác thực Google không thành công và yêu cầu thử lại. |
| **Hậu điều kiện** | Người dùng đăng nhập thành công và được cấp quyền truy cập các chức năng theo vai trò. |

### UC-09: Đăng xuất

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Đăng xuất |
| **Mã Use Case** | `UC-09` |
| **Tác nhân chính** | Nhà quản lý giao thông, Quản trị viên hệ thống |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép người dùng đã đăng nhập kết thúc phiên làm việc hiện tại một cách an toàn và thu hồi quyền truy cập các chức năng quản trị. |
| **Tiền điều kiện** | Người dùng đang đăng nhập vào hệ thống dưới vai trò Nhà quản lý giao thông hoặc Quản trị viên hệ thống. |
| **Luồng sự kiện chính** | 1. Người dùng nhấn nút Đăng xuất trên thanh điều hướng hoặc trình đơn tài khoản.<br>2. Hệ thống gửi yêu cầu hủy phiên làm việc hiện tại tới máy chủ và xóa thông tin phiên/token lưu trên trình duyệt.<br>3. Hệ thống chuyển hướng người dùng về trang bản đồ công khai hoặc trang đăng nhập với quyền hạn của Khách vãng lai. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Phiên đã hết hạn trước đó):** Nếu token phiên đã tự động hết hạn, hệ thống vẫn xóa dữ liệu cục bộ trên trình duyệt và đưa người dùng về màn hình công khai. |
| **Hậu điều kiện** | Phiên đăng nhập bị vô hiệu hóa hoàn toàn; người dùng cần xác thực lại nếu muốn truy cập các chức năng quản lý. |

---

## UC-10: Khôi phục hoặc đổi mật khẩu

![Sơ đồ Use Case UC-10](assets/uc/UC09.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Khôi phục hoặc đổi mật khẩu |
| **Mã Use Case** | `UC-10` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Resend |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông thay đổi mật khẩu hiện tại hoặc đặt lại mật khẩu mới khi quên mật khẩu thông qua mã xác thực email. |
| **Tiền điều kiện** | Tài khoản người dùng đã đăng ký bằng email trên hệ thống BKTraffic. |
| **Luồng sự kiện chính** | 1. Người dùng lựa chọn một trong hai chức năng kế thừa:<br>2. **Nhánh 1 – Đổi mật khẩu (đã đăng nhập):** Người dùng nhập mật khẩu hiện tại, mật khẩu mới và xác nhận mật khẩu mới. Hệ thống kiểm tra mật khẩu cũ và cập nhật mật khẩu mới.<br>3. **Nhánh 2 – Khôi phục mật khẩu (quên mật khẩu):** Người dùng nhập email đăng ký; hệ thống thực hiện chức năng bao gồm (`include`) *Gửi mã 6 chữ số* thông qua dịch vụ Resend tới email người dùng. Người dùng nhập mã OTP 6 chữ số và thiết lập mật khẩu mới.<br>4. Hệ thống lưu mật khẩu đã mã hóa và thông báo cập nhật thành công. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Email không tồn tại):** Hệ thống thông báo không tìm thấy tài khoản tương ứng với email đã nhập.<br>- **E2 (Mã OTP sai hoặc hết hạn):** Hệ thống từ chối đặt lại mật khẩu và cho phép yêu cầu gửi lại mã mới qua Resend.<br>- **E3 (Sai mật khẩu cũ):** Trong nhánh đổi mật khẩu, hệ thống báo lỗi nếu mật khẩu hiện tại không chính xác. |
| **Hậu điều kiện** | Mật khẩu mới của tài khoản được cập nhật và có hiệu lực cho các lần đăng nhập tiếp theo. |

---

## UC-11: Quản lý hồ sơ và tài khoản cá nhân

![Sơ đồ Use Case UC-11](assets/uc/UC10.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Quản lý hồ sơ và tài khoản cá nhân |
| **Mã Use Case** | `UC-11` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông xem và cập nhật thông tin hồ sơ cá nhân cũng như quản lý cài đặt tài khoản của mình. |
| **Tiền điều kiện** | Nhà quản lý giao thông đã đăng nhập vào hệ thống. |
| **Luồng sự kiện chính** | 1. Người dùng truy cập mục Hồ sơ cá nhân trên giao diện quản lý.<br>2. Hệ thống hiển thị thông tin tài khoản hiện tại (họ tên, email, ảnh đại diện, đơn vị công tác, số điện thoại, trạng thái liên kết Google).<br>3. Người dùng chỉnh sửa các trường thông tin được phép thay đổi và nhấn Lưu thay đổi.<br>4. Hệ thống kiểm tra tính hợp lệ của dữ liệu, lưu vào cơ sở dữ liệu và thông báo cập nhật hồ sơ thành công. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Hủy chỉnh sửa):** Người dùng thoát hoặc nhấn hủy để giữ nguyên thông tin ban đầu.<br>- **E1 (Dữ liệu không hợp lệ):** Hệ thống cảnh báo nếu định dạng số điện thoại hoặc tên hiển thị không hợp lệ. |
| **Hậu điều kiện** | Thông tin hồ sơ cá nhân của Nhà quản lý giao thông được cập nhật chính xác trong hệ thống. |

---

## UC-12: Xem hạn mức và lịch sử đơn mua suất Agent

![Sơ đồ Use Case UC-12](assets/uc/UC11.drawio.png)

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Xem hạn mức và lịch sử đơn mua suất Agent |
| **Mã Use Case** | `UC-12` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông theo dõi tổng số suất (quota) Edge Agent đang sở hữu, số suất đã sử dụng, số suất còn trống và lịch sử các giao dịch mua suất. |
| **Tiền điều kiện** | Nhà quản lý giao thông đã đăng nhập vào hệ thống. |
| **Luồng sự kiện chính** | 1. Người dùng mở trang Hạn mức và thanh toán trong khu vực quản lý cá nhân.<br>2. Hệ thống truy vấn thông tin hạn mức hiện tại (tổng suất Agent được cấp, số Agent đã tạo, số suất khả dụng) và danh sách toàn bộ đơn hàng mua thêm suất.<br>3. Hệ thống hiển thị thẻ tổng quan hạn mức cùng bảng lịch sử đơn hàng (mã đơn, số lượng suất mua, tổng tiền, thời gian tạo, trạng thái đơn: Chờ thanh toán, Đã thanh toán, Đã hủy). |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Lọc lịch sử đơn):** Người dùng lọc danh sách đơn hàng theo trạng thái hoặc khoảng thời gian.<br>- **A2 (Chưa có đơn hàng):** Nếu người dùng chỉ mới sử dụng suất miễn phí mặc định, bảng lịch sử hiển thị thông báo chưa phát sinh giao dịch. |
| **Hậu điều kiện** | Người dùng nắm rõ số lượng suất Edge Agent còn lại và trạng thái chi tiết của từng đơn hàng. |

---

## Cụm chức năng Mua thêm suất Agent và thanh toán (UC-13 – UC-15)

Cụm chức năng gồm **Tạo đơn mua thêm suất Agent** (`UC-13`) cùng hai Use Case mở rộng (`extend`) là **Thanh toán đơn mua suất Agent** (`UC-14`) và **Hủy đơn chưa thanh toán** (`UC-15`):

![Sơ đồ Use Case UC-13-15](assets/uc/UC12.drawio.png)

### UC-13: Tạo đơn mua thêm suất Agent

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Tạo đơn mua thêm suất Agent |
| **Mã Use Case** | `UC-13` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | Không có |
| **Mô tả tóm tắt** | Cho phép Nhà quản lý giao thông khởi tạo đơn đặt mua bổ sung hạn mức suất khởi tạo Edge Agent. |
| **Tiền điều kiện** | Nhà quản lý giao thông đã đăng nhập vào hệ thống và có kết nối Internet. |
| **Luồng sự kiện chính** | 1. Người dùng chọn chức năng Mua thêm suất Agent trong mục quản lý hạn mức.<br>2. Người dùng nhập số lượng suất Edge Agent cần mua thêm; hệ thống tự động tính tổng số tiền thanh toán tương ứng.<br>3. Người dùng xác nhận tạo đơn hàng; hệ thống lưu đơn hàng mới với trạng thái Chờ thanh toán và hiển thị thông tin chi tiết đơn hàng để người dùng tiếp tục thanh toán ([UC-14](#uc-14-thanh-toán-đơn-mua-suất-agent)) hoặc hủy đơn ([UC-15](#uc-15-hủy-đơn-chưa-thanh-toán)). |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Số lượng suất không hợp lệ):** Hệ thống cảnh báo và từ chối tạo đơn nếu số lượng suất nhập vào nhỏ hơn 1 hoặc vượt giới hạn cho phép mỗi lần giao dịch. |
| **Hậu điều kiện** | Đơn mua thêm suất Agent được khởi tạo ở trạng thái Chờ thanh toán và ghi nhận vào lịch sử giao dịch. |

### UC-14: Thanh toán đơn mua suất Agent

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Thanh toán đơn mua suất Agent |
| **Mã Use Case** | `UC-14` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | payOS |
| **Mô tả tóm tắt** | Mở rộng (`extend`) từ `UC-13`, cho phép Nhà quản lý giao thông thanh toán trực tuyến qua cổng payOS để kích hoạt hạn mức suất Agent đã đặt mua. |
| **Tiền điều kiện** | Đã tồn tại đơn mua suất Agent ở trạng thái Chờ thanh toán ([UC-13](#uc-13-tạo-đơn-mua-thêm-suất-agent)) và hệ thống kết nối được với cổng payOS. |
| **Luồng sự kiện chính** | 1. Tại đơn hàng đang ở trạng thái Chờ thanh toán, người dùng chọn thao tác Thanh toán.<br>2. Hệ thống gửi yêu cầu khởi tạo giao dịch sang cổng thanh toán payOS và hiển thị mã QR / liên kết chuyển khoản cho người dùng.<br>3. Người dùng thực hiện quét mã QR hoặc chuyển khoản theo đúng thông tin giao dịch.<br>4. payOS xác nhận giao dịch thành công và gửi thông báo đối soát (webhook) về hệ thống BKTraffic.<br>5. Hệ thống cập nhật trạng thái đơn hàng sang Đã thanh toán và cộng thêm số suất Agent tương ứng vào hạn mức khả dụng của người dùng. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **E1 (Lỗi kết nối cổng payOS):** Nếu không tạo được liên kết thanh toán, hệ thống thông báo lỗi dịch vụ thanh toán và giữ đơn ở trạng thái Chờ thanh toán để thử lại sau.<br>- **E2 (Giao dịch hết hạn):** Nếu quá thời gian hiệu lực của mã thanh toán mà chưa nhận được tiền, giao dịch hết hạn và hệ thống không cộng hạn mức. |
| **Hậu điều kiện** | Đơn hàng chuyển sang trạng thái Đã thanh toán và hạn mức suất Edge Agent của người dùng được tăng tương ứng. |

### UC-15: Hủy đơn chưa thanh toán

| Thuộc tính | Nội dung |
| :--- | :--- |
| **Tên Use Case** | Hủy đơn chưa thanh toán |
| **Mã Use Case** | `UC-15` |
| **Tác nhân chính** | Nhà quản lý giao thông |
| **Tác nhân phụ** | payOS |
| **Mô tả tóm tắt** | Mở rộng (`extend`) từ `UC-13`, cho phép Nhà quản lý giao thông hủy bỏ các đơn mua suất Agent đang ở trạng thái chờ thanh toán. |
| **Tiền điều kiện** | Đơn hàng đang ở trạng thái Chờ thanh toán và chưa ghi nhận giao dịch thanh toán thành công. |
| **Luồng sự kiện chính** | 1. Trong danh sách đơn hàng hoặc màn hình chi tiết đơn hàng đang ở trạng thái Chờ thanh toán, người dùng nhấn nút Hủy đơn.<br>2. Hệ thống hiển thị hộp thoại xác nhận hủy đơn hàng.<br>3. Sau khi người dùng xác nhận, hệ thống gửi yêu cầu hủy liên kết thanh toán trên payOS (nếu đã khởi tạo giao dịch) và cập nhật trạng thái đơn hàng thành Đã hủy. |
| **Luồng rẽ nhánh / Ngoại lệ** | - **A1 (Không xác nhận hủy):** Người dùng chọn đóng hộp thoại xác nhận; đơn hàng giữ nguyên trạng thái Chờ thanh toán.<br>- **E1 (Đơn vừa được thanh toán thành công):** Nếu hệ thống vừa nhận được webhook thanh toán từ payOS ngay trước khi hủy, hệ thống từ chối thao tác hủy và cập nhật trạng thái Đã thanh toán. |
| **Hậu điều kiện** | Đơn hàng được chuyển sang trạng thái Đã hủy, liên kết thanh toán hết hiệu lực và không làm thay đổi hạn mức suất Agent. |
