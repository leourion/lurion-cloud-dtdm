# Hướng dẫn sử dụng Lurion Cloud

> Bản nội dung dành cho tài liệu 3 trang. Các hình là minh họa thao tác, không phải ảnh chụp kiểm thử. Tên nút có thể khác theo ngôn ngữ/phiên bản.

## Trang 1: Đăng nhập và lưu tệp

![Minh họa: Đăng nhập và lưu tệp](images/guide-start.svg)

### Bạn cần chuẩn bị gì?

Tài khoản do nhóm cấp và trình duyệt có Internet. Mở https://drive.lurion.id.vn; kiểm tra đúng tên miền trước khi nhập mật khẩu. Người dùng thông thường không cần cài Tailscale.

### 1. Đăng nhập

Nhập tên tài khoản và mật khẩu riêng → Đăng nhập. Nếu không đúng, kiểm tra chữ hoa, bộ gõ và Caps Lock. Liên hệ quản trị để đặt lại mật khẩu; không gửi mật khẩu trong nhóm chat.

### 2. Tạo thư mục, tải tệp lên

Mở Files / Tệp từ menu ứng dụng. Nhấn dấu + hoặc New → New folder / Thư mục mới. Mở thư mục, chọn Upload file hoặc kéo tệp vào. Đợi thanh tiến trình hoàn tất; kiểm tra tên tệp xuất hiện rồi mở thử.

### 3. Tải xuống

Nhấn tệp để xem nếu được hỗ trợ. Mở menu dấu ba chấm cạnh tệp → Download / Tải xuống. Với nhiều tệp, chọn chúng trước rồi tải. Mở bản tải về bằng phần mềm phù hợp.

### Dung lượng tài khoản

Quota thông thường: 500 MB. Quota là tổng dung lượng được cấp, không phải kích thước tối đa của một lần tải lên. Giới hạn yêu cầu còn phụ thuộc Cloudflare và máy chủ; khi lỗi hãy thử một tệp nhỏ hơn.

## Trang 2: Chia sẻ, xóa và phục hồi

![Minh họa: Chia sẻ, xóa và phục hồi](images/guide-share.svg)

### 4. Chia sẻ cho tài khoản khác

Nhấn biểu tượng Chia sẻ cạnh tệp hoặc thư mục. Tìm đúng tài khoản người nhận, ví dụ user02. Chọn người nhận, đặt quyền rồi lưu. Dùng tài khoản người nhận kiểm tra thư mục đã xuất hiện.

### Chọn quyền chỉ đọc

Cho phép người nhận xem và tải xuống. Nếu có các quyền riêng, bỏ chỉnh sửa, tạo, xóa và chia sẻ lại khi không cần. Người nhận có thể giữ bản đã tải xuống; thu hồi chia sẻ không xóa bản đó.

### 5. Thu hồi chia sẻ

Mở lại bảng Chia sẻ, chọn menu của người nhận rồi bỏ chia sẻ. Kiểm tra bằng tài khoản người nhận. Không tạo liên kết công khai cho tệp riêng tư nếu không có nhu cầu.

### 6. Xóa và lấy lại tệp

Mở menu tệp → Xóa. Để lấy lại, mở Deleted files / Tệp đã xóa → chọn tệp → Restore / Khôi phục. Chỉ áp dụng khi tệp còn trong thùng rác. Nếu không thấy, liên hệ quản trị; bản sao lưu có thể cũ hơn thời điểm tải lên.

### Bảo vệ dữ liệu

Giữ một bản riêng của tài liệu quan trọng. Không tải nội dung trái phép. Đăng xuất khi dùng máy chung; không dùng chung tài khoản quản trị. Mỗi người chịu trách nhiệm bảo vệ thông tin đăng nhập của mình.

## Trang 3: Xử lý lỗi thường gặp

![Minh họa: Xử lý lỗi thường gặp](images/guide-help.svg)

### Không đăng nhập được

Kiểm tra tên tài khoản, mật khẩu, Caps Lock và bộ gõ. Không thử sai liên tục. Nếu quên mật khẩu, liên hệ nhóm quản trị qua kênh trao đổi của lớp.

### Không tải tệp lên được

Kiểm tra Internet và quota còn lại trong Files / cài đặt tài khoản. Thử tệp nhỏ hơn và tên tệp ngắn. Đợi tải hoàn tất trước khi đóng tab. Nếu vẫn lỗi, ghi lại thông báo và kích thước tệp.

### Kiểm tra tình trạng hệ thống

Mở https://status.lurion.id.vn/status/lurion-cloud. “All Systems Operational” nghĩa là bộ kiểm tra đang báo hoạt động. Có thể tải lại trang để xem cập nhật; trang công khai có độ trễ và không xác nhận mọi thao tác của ứng dụng.

### Khi cần quản trị hỗ trợ

Cung cấp tên tài khoản, thời điểm lỗi theo giờ Việt Nam, thao tác vừa làm và ảnh thông báo đã che dữ liệu riêng tư. Không gửi mật khẩu, khóa riêng, Bot Token hoặc toàn bộ tệp nhạy cảm.

### Lưu ý về dịch vụ học tập

Hệ thống phụ thuộc laptop, ESXi và kết nối Internet của nhóm. Có thể gián đoạn khi bảo trì hoặc sao lưu lúc 02:00 giờ Việt Nam. Xem thông báo của nhóm; khôi phục từ bản sao phụ thuộc lần sao lưu thành công gần nhất.
