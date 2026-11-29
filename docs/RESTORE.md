# Khôi phục Lurion Cloud từ bản sao lưu

> Bản công khai đã ẩn thông tin hạ tầng và thành viên. Các giá trị `<...>`, `labadmin`,
> `student01/02`, hostname có `example` và email example.com đều là mẫu.
> Thay theo môi trường thật trước khi chạy, kể cả đường dẫn/tài khoản trong script sao lưu.
> Các khối lệnh có `<...>` chưa thể chạy nguyên văn. Bản bàn giao riêng có bảng ánh xạ thực tế.


## 1. Phạm vi đã kiểm chứng

Nhóm đã phục hồi database kiểm thử (131 bảng tại thời điểm thử), giải nén tệp,
tải một tệp về Windows và mở kiểm tra. Chưa có minh chứng chạy toàn bộ một bản
Nextcloud phục hồi. Các bước khởi chạy môi trường thử dưới đây là quy trình cần
thực hiện và ghi nhận, không được ghi vào báo cáo như kết quả đã đạt.

Sao lưu có mật khẩu và chứng thực tunnel: chỉ quản trị viên được đọc.
Không tải archive, config.php hoặc database dump lên GitHub.

## 2. Chọn và xác minh bản sao trên VPS dữ liệu

```bash
hostname
# Phải là data-example.
find /home/labadmin/backups/nextcloud -mindepth 2 -maxdepth 2 -name COMPLETE -printf '%h\n' | sort
```

Chọn một đường dẫn hiện có từ kết quả. Ví dụ dưới chỉ là tên bản đã dùng trước
đây; thay nếu bản này đã được dọn theo retention:

```bash
BACKUP_DIR=/home/labadmin/backups/nextcloud/20261129T100950Z
cd "$BACKUP_DIR"
test -f COMPLETE
sha256sum -c SHA256SUMS
pg_restore --list nextcloud_db.dump >/dev/null
tar -tzf nextcloud-files.tar.gz >/dev/null
```

Chỉ tiếp tục khi tất cả thành công. Cần cùng một timestamp cho database và tệp.
Không ghép database mới với tệp từ bản cũ.

## 3. Kiểm tra phục hồi database độc lập trên VPS dữ liệu

Dùng tên mới `nextcloud_restore_demo`, không dùng `nextcloud_db`.
Nếu tên thử đã tồn tại, chọn một tên khác và sửa đồng bộ các bước sau;
không xóa database hiện có để chạy tiếp.

```bash
sudo -u postgres createdb -O nextcloud_app nextcloud_restore_demo
sudo install -o postgres -g postgres -m 600 "$BACKUP_DIR/nextcloud_db.dump" /var/lib/postgresql/nextcloud_restore_demo.dump
sudo -u postgres pg_restore --exit-on-error --no-owner --no-privileges \
  --role=nextcloud_app -d nextcloud_restore_demo \
  /var/lib/postgresql/nextcloud_restore_demo.dump
sudo -u postgres psql -d nextcloud_restore_demo -c "SELECT count(*) FROM pg_tables WHERE schemaname='public';"
```

Đối chiếu với database của bản sao lưu. Số 131 chỉ áp dụng cho bài thử trước;
database đang chạy có thể thêm bảng sau khi cài ứng dụng mới. Số bảng bằng nhau
là kiểm tra bước đầu, chưa chứng minh toàn bộ ứng dụng đã hoạt động.

## 4. Kiểm tra phục hồi tệp độc lập trên VPS dữ liệu

```bash
RESTORE_DIR=$(mktemp -d "$HOME/nextcloud-restore-test.XXXXXX")
tar -xzf "$BACKUP_DIR/nextcloud-files.tar.gz" -C "$RESTORE_DIR" --no-same-owner
test -s "$RESTORE_DIR/config/config.php" && echo CONFIG_RESTORE_OK
test -d "$RESTORE_DIR/data" && echo DATA_RESTORE_OK
find "$RESTORE_DIR/data" -type f -path '*/files/*' -printf '%P\n' | head -n 30
```

Chọn tệp người dùng thực tế, sao chép ra tên dễ tải, tính SHA-256. Dùng SCP
qua Tailscale tải về Windows; tính Get-FileHash -Algorithm SHA256 và so sánh.
Mở tệp để đối chiếu nội dung. Không xuất config.php ra màn hình để chụp ảnh.

## 5. Chạy thử Nextcloud phục hồi mà không ghi vào môi trường chính

Chỉ làm khi đủ RAM/đĩa; tạm dừng thử nghiệm nếu ảnh hưởng VPS 2 GB RAM.
Cần thêm một volume và database riêng. Ghi giờ bắt đầu để đo thời gian thực tế.

### 5.1 Cho phép database thử qua DATA – trên VPS dữ liệu

```bash
HBA_FILE=$(sudo -u postgres psql -Atqc 'SHOW hba_file;')
RULE='host nextcloud_restore_demo nextcloud_app <APP_DATA_IP>/32 scram-sha-256'
sudo grep -qxF "$RULE" "$HBA_FILE" || printf '%s\n' "$RULE" | sudo tee -a "$HBA_FILE" >/dev/null
sudo -u postgres psql -c 'SELECT pg_reload_conf();'
```

Nếu có rule reject trước đó, phải kiểm tra thứ tự pg_hba.conf. Không đổi rule của
nextcloud_db. Database thử dùng cùng role nhưng được chỉ định tên riêng.

### 5.2 Lấy archive – trên VPS dịch vụ

Thay timestamp bằng bản đã chọn ở mục 2:

```bash
sudo install -d -o labadmin -g labadmin -m 700 /var/lib/nextcloud-restore-demo
scp -o BatchMode=yes -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_nextcloud_backup \
  labadmin@<DATA_LAN_IP>:/home/labadmin/backups/nextcloud/20261129T100950Z/nextcloud-files.tar.gz \
  /var/lib/nextcloud-restore-demo/
```

So sánh SHA-256 archive sau truyền với SHA256SUMS tại máy dữ liệu.
Dùng đúng phiên bản image của bản sao; ví dụ bản đã kiểm thử là 34.0.6.

```bash
sudo docker volume create nextcloud_restore_demo
sudo docker run --rm --network none --entrypoint sh \
  -v nextcloud_restore_demo:/restore \
  -v /var/lib/nextcloud-restore-demo:/backup:ro \
  nextcloud:34.0.6-apache \
  -c 'test ! -e /restore/version.php && tar -xzf /backup/nextcloud-files.tar.gz -C /restore'
```

Nếu volume đã có dữ liệu, lệnh dừng; dùng tên thử mới thay vì xóa dữ liệu.

### 5.3 Đổi cấu hình chỉ trong volume thử

```bash
sudo docker run --rm --network none --entrypoint php \
  -v nextcloud_restore_demo:/var/www/html nextcloud:34.0.6-apache -r '
$CONFIG = [];
require "/var/www/html/config/config.php";
$CONFIG["dbname"] = "nextcloud_restore_demo";
$CONFIG["dbhost"] = "<DATA_DATA_IP>";
$CONFIG["datadirectory"] = "/var/www/html/data";
$CONFIG["trusted_domains"] = ["127.0.0.1", "localhost"];
$CONFIG["overwriteprotocol"] = "http";
$CONFIG["overwrite.cli.url"] = "http://127.0.0.1:18080";
$CONFIG["maintenance"] = true;
unset($CONFIG["overwritehost"], $CONFIG["overwritecondaddr"]);
$CONFIG["mail_smtpmode"] = "null";
$CONFIG["updatechecker"] = false;
file_put_contents("/var/www/html/config/config.php", "<?php\n\$CONFIG = " . var_export($CONFIG, true) . ";\n");'
```

Giữ instanceid, passwordsalt, secret và dbpassword của bản sao để tài khoản/tệp
khớp database; chỉ thay đích thử và cách truy cập. Không in các giá trị này ra log.
Môi trường thử chứa dữ liệu thật; không công bố qua tunnel hoặc DNS.

### 5.4 Khởi động và nghiệm thu

```bash
sudo docker run -d --name nextcloud-restore-demo \
  --restart=no -p 127.0.0.1:18080:80 \
  -v nextcloud_restore_demo:/var/www/html nextcloud:34.0.6-apache
sudo docker logs --tail=30 nextcloud-restore-demo
```

Đợi Apache khởi động xong rồi chạy tiếp. Nếu container thoát hoặc có lỗi database,
đọc log và dừng kiểm thử để xử lý; không chạy lệnh trên container production.

```bash
sudo docker exec -u www-data nextcloud-restore-demo php occ status
sudo docker exec -u www-data nextcloud-restore-demo php occ maintenance:mode --off
curl -sS http://127.0.0.1:18080/status.php
```

Trên PowerShell Windows, giữ kết nối Tailscale và dùng file private key thực tế:

```powershell
ssh -N -o ExitOnForwardFailure=yes -i "$env:USERPROFILE\.ssh\id_ed25519_example" -L 18080:127.0.0.1:18080 labadmin@<APP_TAILSCALE_IP>
```

Mở http://127.0.0.1:18080 bằng cửa sổ ẩn danh. Đăng nhập tài khoản có trong bản
sao, mở/tải tệp, đối chiếu quota và chia sẻ. Ghi giờ hoàn tất; chỉ kết luận phục hồi
toàn ứng dụng khi các bước này đạt. Không chạy cron thử nghiệm hay kết nối sync
client đang dùng production vào bản thử. Sau thử, dừng container:

```bash
sudo docker stop nextcloud-restore-demo
```

Giữ bản sao gốc. Xóa môi trường thử sau khi đã lưu minh chứng và được người quản
trị xác nhận đúng tên volume/database; tài liệu này không tự xóa dữ liệu.

## 6. Khôi phục thực tế trên máy thay thế

1. Xác định phạm vi sự cố, lấy snapshot/copy hiện trạng nếu còn truy cập được.
2. Dựng máy thay thế theo DEPLOYMENT.md và NETWORK-SECURITY.md; giữ khỏi public.
3. Dùng cùng phiên bản Nextcloud; phục hồi database và tệp cùng timestamp như trên.
4. Thay IP/dbhost và datadirectory theo máy thay thế. Giữ các secret của bản sao.
5. Kiểm tra quyền owner www-data (UID/GID 33 trên image Apache đang dùng).
6. Kiểm tra occ status, login, tải xuống, chia sẻ; đo RTO và lượng dữ liệu mất theo
   mốc backup. Không khẳng định RPO/RTO chỉ từ số lượng bảng.
7. Nếu đưa một bản cũ trở lại phục vụ sync client, đọc hướng dẫn chính thức về
   maintenance:data-fingerprint trước khi mở; lệnh có thể gây hội thoại xung đột.
8. Chỉ chuyển tunnel/DNS sau khi nghiệm thu; bảo đảm máy cũ không cùng ghi dữ liệu.
9. Bật lại cron, giám sát, sao lưu; tạo bản mới và kiểm tra cảnh báo.

## 7. Biên bản kiểm thử cần điền

| Nội dung | Ghi nhận thực tế |
|---|---|
| Timestamp bản sao | Điền từ thư mục có COMPLETE |
| Bắt đầu / kết thúc | Điền giờ Việt Nam có bằng chứng |
| Kiểm tra SHA-256 | Đính kèm kết quả |
| pg_restore và số bảng | Đính kèm log, không chứa bí mật |
| Mở tệp / đăng nhập bản thử | Đính kèm ảnh thực tế |
| Kết quả, phạm vi còn thiếu | Không ghi đạt nếu chưa chạy |

## Nguồn
- https://docs.nextcloud.com/server/34/admin_manual/maintenance/backup.html
- https://docs.nextcloud.com/server/34/admin_manual/maintenance/restore.html
- https://www.postgresql.org/docs/16/app-pgdump.html
- https://www.postgresql.org/docs/16/app-pgrestore.html
