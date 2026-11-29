# Lurion Cloud – Lưu trữ đám mây cá nhân bằng Nextcloud

## Thành viên
- Nguyễn Quốc Chuyên – 2324802010174
- Minh Tú – 2324802010388
- Trần Minh Cường – 2324802010177

## Mô hình dịch vụ
SaaS: cung cấp giao diện web cho người dùng lưu trữ, tải xuống và chia sẻ tệp.

## Truy cập
- Nextcloud: https://drive.lurion.id.vn
- Trang trạng thái: https://status.lurion.id.vn/status/lurion-cloud
- Quản trị Kuma: SSH port forwarding qua Tailscale tới cổng 3001.

## Hạ tầng
VMware Workstation chạy ESXi; ESXi quản lý hai VPS Ubuntu.
Hai vùng mạng: LAN 192.168.174.0/24 và DATA 10.10.20.0/24.

| VPS | LAN | DATA | Tailscale |
|---|---|---|---|
| vps-2324802010174 | 192.168.174.20 | 10.10.20.10 | 100.88.113.99 |
| data-2324802010174 | 192.168.174.30 | 10.10.20.11 | 100.112.235.70 |

## Thành phần
- VPS dịch vụ: Nextcloud, Nginx, Cloudflare Tunnel, Uptime Kuma.
- VPS dữ liệu: PostgreSQL 16 và nơi nhận bản sao lưu.
- Nextcloud kết nối PostgreSQL qua 10.10.20.11:5432.
- Tệp người dùng nằm trong Docker volume của Nextcloud trên VPS dịch vụ.
- Cơ sở dữ liệu lưu tài khoản, metadata và cấu hình ứng dụng.

## Bảo mật
- SSH bằng khóa, tài khoản quản trị riêng cho từng thành viên.
- Tailscale ACL giới hạn quyền kết nối.
- UFW và Fail2ban trên hai VPS.
- Nextcloud và Kuma chỉ công bố cổng container trên loopback.
- Dashboard Kuma bị chặn tại tên miền trạng thái công khai.
- Bí mật không được đưa vào Git.

## Sao lưu
- Chạy lúc 02:00 hằng ngày theo giờ Việt Nam.
- Sao lưu database, tệp Nextcloud và cấu hình triển khai.
- Truyền qua SSH và kiểm tra SHA-256.
- Giữ một bản thành công trên VPS dịch vụ, tối đa ba bản trên VPS dữ liệu.

## Kiểm tra khôi phục đã thực hiện
- Phục hồi database kiểm thử: 131 bảng, bằng database nguồn tại thời điểm kiểm tra.
- Giải nén cấu hình và dữ liệu sang thư mục kiểm thử.
- Tải một tệp đã phục hồi về Windows và mở kiểm tra.
- Chưa kiểm chứng khởi chạy toàn bộ Nextcloud từ bản phục hồi.

## Thư mục
- deploy/: cấu hình triển khai.
- scripts/: script sao lưu và dọn bản cũ.
- docs/: dành cho hướng dẫn dựng lại, sử dụng, SLA và hậu kiểm sự cố.
- .env.example: mẫu biến môi trường, phải thay bằng bí mật riêng.

## Lưu ý triển khai lại
Các địa chỉ IP, tài khoản, đường dẫn và Tunnel UUID hiện dành cho môi trường nhóm.
Cần tạo chứng thực Cloudflare Tunnel và khóa SSH riêng khi dựng môi trường mới.
Hướng dẫn triển khai: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).
