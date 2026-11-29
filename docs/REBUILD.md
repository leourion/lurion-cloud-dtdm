# Dựng lại từ repo trên hai VPS mới

> Bản công khai đã ẩn thông tin hạ tầng và thành viên. Các giá trị `<...>`, `labadmin`,
> `student01/02`, hostname có `example` và email example.com đều là mẫu.
> Thay theo môi trường thật trước khi chạy, kể cả đường dẫn/tài khoản trong script sao lưu.
> Các khối lệnh có `<...>` chưa thể chạy nguyên văn. Bản bàn giao riêng có bảng ánh xạ thực tế.


Đọc toàn bộ trước khi chạy. Các lệnh này dành cho máy mới với IP/hostname như
README; không chạy lại createuser/createdb hoặc ghi đè config trên production.
Thực hiện tại đúng VPS, từng khối, dừng khi có lỗi. Phiên bản và giao diện có thể
khác; đối chiếu tài liệu chính thức cuối trang.

## 1. Chuẩn bị

- Ubuntu 24.04, mỗi VPS 2 vCPU, 2 GB RAM; ít nhất 20 GB đĩa và đủ dung lượng root.
- Tạo mạng/IP theo [NETWORK-SECURITY.md](NETWORK-SECURITY.md), kiểm tra DNS và Internet.
- Cài Git, curl, ca-certificates; clone repo trên cả hai VPS:

```bash
sudo apt-get update
sudo apt-get install -y git curl ca-certificates
git clone https://github.com/leourion/lurion-cloud-dtdm.git ~/lurion-cloud
cd ~/lurion-cloud
hostname
ip -br addr
df -h /
```

Tạo labadmin và khóa SSH trước; các đường sao lưu hiện dùng home của tài khoản
này. Nếu đổi tài khoản/IP, phải sửa đồng bộ script và kiểm tra SSH BatchMode.

## 2. Trên VPS dữ liệu: database

```bash
sudo apt-get install -y postgresql-16
sudo systemctl enable --now postgresql
sudo -u postgres createuser --pwprompt nextcloud_app
sudo -u postgres createdb -O nextcloud_app nextcloud_db
sudo -u postgres psql -c "ALTER SYSTEM SET listen_addresses = '127.0.0.1,<DATA_DATA_IP>';"
HBA_FILE=$(sudo -u postgres psql -Atqc 'SHOW hba_file;')
RULE='host nextcloud_db nextcloud_app <APP_DATA_IP>/32 scram-sha-256'
sudo grep -qxF "$RULE" "$HBA_FILE" || printf '%s\n' "$RULE" | sudo tee -a "$HBA_FILE" >/dev/null
sudo systemctl restart postgresql
sudo ss -tlnp | grep ':5432'
mkdir -p ~/backups/nextcloud
chmod 700 ~/backups ~/backups/nextcloud
```

Ghi mật khẩu role vào trình quản lý mật khẩu, dùng đúng giá trị khi tạo .env.
Cài UFW theo tài liệu mạng trước khi nhận kết nối từ máy khác.

## 3. Trên VPS dịch vụ: Docker và kiểm tra database

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin postgresql-client-16 nginx
sudo systemctl enable --now docker nginx
sudo docker compose version
psql -h <DATA_DATA_IP> -U nextcloud_app -d nextcloud_db -W -c 'SELECT current_user, current_database(), inet_server_addr();'
```

Nếu máy đã có docker.io/containerd từ nguồn khác, đọc mục xung đột gói trong tài
liệu Docker trước khi cài. Không tự gỡ gói trên máy đang chạy workload khác.

## 4. Nextcloud

```bash
cd ~/lurion-cloud
sudo install -d -o "$USER" -g "$USER" -m 750 /opt/nextcloud
cp deploy/nextcloud-compose.yaml /opt/nextcloud/compose.yaml
install -m 600 .env.example /opt/nextcloud/.env
nano /opt/nextcloud/.env
```

Thay cả hai mật khẩu mẫu; DB password khớp role vừa tạo. Dùng cú pháp .env tương
thích Bash vì script sao lưu source file này, ví dụ giá trị trong nháy đơn;
tránh mật khẩu chứa dấu nháy đơn nếu chưa biết cách escape. Không dán giá trị thật
vào báo cáo/Git. Kiểm tra chỉ bằng config --quiet, không in config chứa mật khẩu.

```bash
cd /opt/nextcloud
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose logs --tail=40 app
curl -sS http://127.0.0.1:8080/status.php
```

Đợi khởi tạo; phải có installed=true. Nếu lỗi password, sửa .env, recreate app;
nếu cần chạy lại maintenance:install, dùng tương tác, không xóa volume.

```bash
sudo docker compose exec -u www-data app php occ config:system:set trusted_domains 1 --value=drive.lurion.id.vn
sudo docker compose exec -u www-data app php occ config:system:set overwriteprotocol --value=https
sudo docker compose exec -u www-data app php occ config:system:set overwrite.cli.url --value=https://drive.lurion.id.vn
sudo docker compose exec -u www-data app php occ background:cron
```

Sau nghiệm thu, ghi lại tag/phiên bản/digest thực tế. Không nâng major image chỉ
để dựng lại một bản sao cũ; restore dùng cùng phiên bản với bản sao.

## 5. Nginx và Kuma

```bash
cd ~/lurion-cloud
sudo install -m 644 deploy/nginx-nextcloud.conf /etc/nginx/sites-available/nextcloud
sudo ln -sfn /etc/nginx/sites-available/nextcloud /etc/nginx/sites-enabled/nextcloud
sudo install -d -o "$USER" -g "$USER" -m 750 /opt/uptime-kuma
cp deploy/kuma-compose.yaml /opt/uptime-kuma/compose.yaml
cd /opt/uptime-kuma
sudo docker compose up -d
cd ~/lurion-cloud
sudo install -m 644 deploy/nginx-status.conf /etc/nginx/sites-available/kuma-status
sudo ln -sfn /etc/nginx/sites-available/kuma-status /etc/nginx/sites-enabled/kuma-status
sudo nginx -t
```

Nếu nginx -t thành công:

```bash
sudo systemctl reload nginx
curl -I -H 'Host: drive.lurion.id.vn' http://127.0.0.1:8090/login
```

Tạo SSH forwarding trên Windows với private key của người quản trị:

```powershell
ssh -N -o ExitOnForwardFailure=yes -i "$env:USERPROFILE\.ssh\id_ed25519_example" -L 3001:127.0.0.1:3001 labadmin@<APP_TAILSCALE_IP>
```

Mở http://127.0.0.1:3001, chọn SQLite và tạo tài khoản riêng.
Thêm monitor HTTPS Keyword tới https://drive.lurion.id.vn/status.php, từ khóa
`"installed":true`, chu kỳ 60 giây, retries 2. Tạo status page slug lurion-cloud;
thêm monitor và lưu. Telegram: tạo bot, Start, nhập token vào Kuma, Auto Get Chat ID,
Test, Save và bật notification cho monitor. Token không lưu trong repo.

## 6. Cloudflare Tunnel

Tên miền phải nằm trong tài khoản Cloudflare được cấp quyền. Cài cloudflared:

```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt-get update
sudo apt-get install -y cloudflared
cloudflared tunnel login
cloudflared tunnel create drive-example
```

Mở URL đăng nhập trên trình duyệt, chọn lurion.id.vn và Authorize. Trên môi trường
mới phải dùng UUID/file JSON mới. Nếu tunnel cùng tên đã tồn tại, kiểm tra quyền
và chọn tên mới; không xóa tunnel đang phục vụ người dùng.

```bash
cd ~/lurion-cloud
sudo install -d -m 700 /etc/cloudflared
sudo install -m 600 deploy/cloudflared-config.yml /etc/cloudflared/config.yml
sudo nano /etc/cloudflared/config.yml
```

Sửa tunnel và credentials-file thành UUID mới, giữ đúng hai route 8090/8091.
Sao chép đúng file ~/.cloudflared/UUID.json tới đường credentials-file bằng
`sudo install -m 600`. Không dùng file mẫu thay chứng thực thật.

```bash
sudo cloudflared --config /etc/cloudflared/config.yml tunnel ingress validate
```

Khi hợp lệ, dùng đúng tên tunnel mới nếu khác tên bên dưới:

```bash
cloudflared tunnel route dns drive-example drive.lurion.id.vn
cloudflared tunnel route dns drive-example status.lurion.id.vn
sudo cloudflared --config /etc/cloudflared/config.yml service install
sudo systemctl enable --now cloudflared
curl -I https://drive.lurion.id.vn/login
curl -I https://status.lurion.id.vn/status/lurion-cloud
curl -I https://status.lurion.id.vn/dashboard
```

Cần 200, 200 và 404. Nếu DNS đã trỏ tunnel cũ, chuyển route có chủ đích sau kiểm
thử; không ghi đè DNS của hệ thống đang chạy trong khi thử nghiệm.

## 7. Sao lưu tự động

Tạo khóa riêng trên VPS dịch vụ, không passphrase cho tài khoản tự động này:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_nextcloud_backup -C nextcloud-backup-example
cat ~/.ssh/id_ed25519_nextcloud_backup.pub
```

Chỉ sao chép public key vào authorized_keys của labadmin trên VPS dữ liệu;
thư mục .ssh mode 700, file mode 600, đúng owner. Xác minh host fingerprint từ
console dữ liệu trước lần kết nối đầu, rồi xác nhận SSH BatchMode không hỏi gì:

```bash
ssh -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_nextcloud_backup labadmin@<DATA_LAN_IP> 'hostname; test -w ~/backups/nextcloud && echo BACKUP_DIR_OK'
cd ~/lurion-cloud
sudo install -o root -g root -m 700 scripts/backup-nextcloud /usr/local/sbin/backup-nextcloud
sudo install -o root -g root -m 700 scripts/prune-nextcloud-backups /usr/local/sbin/prune-nextcloud-backups
sudo bash -n /usr/local/sbin/backup-nextcloud
sudo bash -n /usr/local/sbin/prune-nextcloud-backups
sudo /usr/local/sbin/backup-nextcloud
```

Chỉ bật lịch khi có BACKUP_OK, SHA-256 hợp lệ và Nextcloud trở lại bình thường:

```bash
sudo install -m 644 deploy/nextcloud-backup.service /etc/systemd/system/
sudo install -m 644 deploy/nextcloud-backup.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now nextcloud-backup.timer
sudo systemctl list-timers --all nextcloud-backup.timer
```

Kiểm tra log bằng `sudo journalctl -u nextcloud-backup.service -n 60 --no-pager`.
Lịch 19:00 UTC tương ứng 02:00 ngày tiếp theo ở Việt Nam. Persistent=true có thể
chạy bù khi máy bật lại. Script sao lưu tạm dừng Nextcloud; thông báo lịch bảo trì.
Thư mục sao lưu thất bại không tự được dọn; theo dõi df -h và kiểm tra riêng trước
khi xóa. Chưa có cảnh báo tự động cho job backup thất bại trong cấu hình repo này.

## 8. Bảo mật và bàn giao

Áp dụng NETWORK-SECURITY.md trên cả hai máy. Hoàn tất kiểm tra khóa SSH từng người,
UFW/Fail2ban và quyền mạng trước khi chấm dứt phiên quản trị cũ.
Tạo ít nhất 10 tài khoản người dùng có quota, thêm tài khoản giảng viên và giữ
quản trị riêng. Chỉ bàn giao mật khẩu qua kênh riêng. Không đưa mật khẩu vào PDF.
Chạy thử RESTORE.md và lưu kết quả thực tế. USER-GUIDE.md và PDF 3 trang là tài liệu
cho người dùng cuối; tài liệu kỹ thuật không thay thế hướng dẫn sử dụng.

## Nguồn
- https://docs.docker.com/engine/install/ubuntu/
- https://github.com/nextcloud/docker
- https://pkg.cloudflare.com/
- https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/create-local-tunnel/
- https://github.com/louislam/uptime-kuma
