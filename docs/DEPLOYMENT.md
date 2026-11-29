# Hướng dẫn dựng lại Lurion Cloud

## 1. Chuẩn bị hạ tầng
- ESXi chạy hai VPS Ubuntu 24.04 LTS, mỗi VPS 2 vCPU, 2 GB RAM.
- Đặt hostname và IP theo bảng trong README.
- Hai VPS có mạng LAN và DATA; mạng DATA không đặt default gateway.
- Kiểm tra VPS dịch vụ kết nối được tới 10.10.20.11.
- Tạo tài khoản sudo và cài khóa SSH riêng cho ba thành viên.
- Cài Tailscale, cho thiết bị vào cùng tailnet và cấp quyền TCP 22.
- Xác nhận SSH bằng khóa thành công trước khi tắt đăng nhập mật khẩu.

## 2. PostgreSQL trên VPS dữ liệu
Cài PostgreSQL 16:
    sudo apt-get update
    sudo apt-get install -y postgresql-16
    sudo systemctl enable --now postgresql

Tạo role và database:
    sudo -u postgres createuser --pwprompt nextcloud_app
    sudo -u postgres createdb -O nextcloud_app nextcloud_db

Đặt listen_addresses:
    sudo -u postgres psql -c "ALTER SYSTEM SET listen_addresses = '127.0.0.1,10.10.20.11';"

Lấy đường dẫn pg_hba.conf:
    sudo -u postgres psql -Atqc 'SHOW hba_file;'

Thêm quy tắc sau vào pg_hba.conf:
    host nextcloud_db nextcloud_app 10.10.20.10/32 scram-sha-256

Khởi động lại PostgreSQL:
    sudo systemctl restart postgresql

UFW chỉ cho VPS dịch vụ truy cập database qua DATA:
    sudo ufw allow in on ens35 from 10.10.20.10 to any port 5432 proto tcp

## 3. Docker và Nextcloud trên VPS dịch vụ
Cài Docker Engine và Compose plugin theo hướng dẫn:
https://docs.docker.com/engine/install/ubuntu/

Tại thư mục repo:
    sudo install -d -o "$USER" -g "$USER" -m 750 /opt/nextcloud
    cp deploy/nextcloud-compose.yaml /opt/nextcloud/compose.yaml
    install -m 600 .env.example /opt/nextcloud/.env

Sửa /opt/nextcloud/.env:
- POSTGRES_PASSWORD phải trùng mật khẩu role nextcloud_app.
- Đặt mật khẩu quản trị Nextcloud riêng.
- Không commit file .env thật.

Khởi chạy:
    cd /opt/nextcloud
    sudo docker compose up -d
    sudo docker compose logs --tail=60 app
    curl -sS http://127.0.0.1:8080/status.php

Chỉ tiếp tục khi installed=true và maintenance=false.
Nếu cài đặt thất bại, kiểm tra log trước khi sửa; không xóa volume tùy tiện.

## 4. Nginx và tên miền Nextcloud
Cài Nginx, sao chép deploy/nginx-nextcloud.conf vào:
    /etc/nginx/sites-available/nextcloud

Tạo liên kết vào sites-enabled, chạy nginx -t rồi reload Nginx.
Kiểm tra /login qua 127.0.0.1:8090 với Host drive.lurion.id.vn.

Trong /opt/nextcloud:
    sudo docker compose exec -u www-data app php occ config:system:set trusted_domains 1 --value=drive.lurion.id.vn
    sudo docker compose exec -u www-data app php occ config:system:set overwriteprotocol --value=https
    sudo docker compose exec -u www-data app php occ config:system:set overwrite.cli.url --value=https://drive.lurion.id.vn
    sudo docker compose exec -u www-data app php occ background:cron

Cài cloudflared, đăng nhập và tạo tunnel mới.
Sửa Tunnel UUID và đường dẫn credentials-file trong cấu hình mẫu.
File JSON chứng thực được tạo riêng, không có trong repo.
Định tuyến drive.lurion.id.vn tới http://127.0.0.1:8090.
Cài cloudflared thành dịch vụ và kiểm tra HTTPS.

## 5. Giám sát
Tạo /opt/uptime-kuma, sao chép deploy/kuma-compose.yaml thành compose.yaml.
Chạy docker compose up -d tại thư mục đó.
Mở giao diện qua SSH forwarding tới 127.0.0.1:3001.
Chọn SQLite, tạo tài khoản quản trị riêng.

Tạo monitor:
- Loại: HTTP(s) - Keyword.
- URL: https://drive.lurion.id.vn/status.php
- Từ khóa: "installed":true
- Chu kỳ: 60 giây; retries: 2.
- Thiết lập Telegram, gửi Test và gắn thông báo vào monitor.

Tạo trang trạng thái slug lurion-cloud và thêm monitor Nextcloud.
Cài deploy/nginx-status.conf vào Nginx, bật site và kiểm tra cấu hình.
Thêm route status.lurion.id.vn tới http://127.0.0.1:8091 trong tunnel.
Kiểm tra trang công khai trả 200 và /dashboard trả 404.

## 6. Sao lưu
- Cài postgresql-client-16 trên VPS dịch vụ.
- Tạo khóa SSH riêng cho sao lưu và cài public key trên VPS dữ liệu.
- Đích: /home/chuyenadmin/backups/nextcloud, quyền thư mục 700.
- Kiểm tra SSH BatchMode từ VPS dịch vụ tới 192.168.174.30.
- Cài hai script trong scripts/ vào /usr/local/sbin/, owner root, mode 700.
- Chạy backup-nextcloud thủ công và xác nhận BACKUP_OK.
- Cài service/timer trong deploy/ vào /etc/systemd/system/.
- Chạy daemon-reload và enable --now nextcloud-backup.timer.
- Chỉ đánh dấu COMPLETE khi bản sao đã được xác minh thành công.

## 7. Bảo mật và nghiệm thu
- Hai VPS: UFW mặc định deny incoming, allow outgoing.
- Cho phép SSH qua tailscale0; giữ đường SSH LAN phục vụ sao lưu theo thiết kế.
- Cài cấu hình Fail2ban trong deploy/, kiểm tra và khởi động dịch vụ.
- Kiểm tra sshd -t trước khi áp dụng cấu hình SSH.
- Tạo ít nhất 10 người dùng có quota, quản trị riêng và tài khoản giảng viên.
- Kiểm tra tải lên, tải xuống và chia sẻ chỉ đọc.
- Kiểm tra HTTPS qua 4G/5G.
- Kiểm tra cổng 8080, 3001 và database không truy cập trực tiếp từ LAN.
- Thử Down/Up Nextcloud và xác nhận nhận cảnh báo.
- Thử phục hồi database, tệp và mở tệp phục hồi.
- Đo thời gian phục hồi; ghi rõ phạm vi đã kiểm thử.

## Giới hạn
Đây là quy trình triển khai có bước thủ công.
Kuma cùng VPS dịch vụ nên không phát hiện được khi toàn bộ VPS đó ngừng chạy.
Hai VPS cùng ESXi nên chưa có khả năng chịu lỗi khi ESXi hoặc laptop tắt.
