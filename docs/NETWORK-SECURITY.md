# Mạng và bảo mật Lurion Cloud

> Bản công khai đã ẩn thông tin hạ tầng và thành viên. Các giá trị `<...>`, `labadmin`,
> `student01/02`, hostname có `example` và email example.com đều là mẫu.
> Thay theo môi trường thật trước khi chạy, kể cả đường dẫn/tài khoản trong script sao lưu.
> Các khối lệnh có `<...>` chưa thể chạy nguyên văn. Bản bàn giao riêng có bảng ánh xạ thực tế.


Áp dụng cho lab hiện tại. Thực hiện tại đúng máy được chỉ định. Không thay đổi
IP hoặc tắt đường SSH đang dùng khi chưa có console ESXi và một phiên VPN dự phòng.

## 1. Bảng địa chỉ và vai trò

| Máy | Giao diện | Địa chỉ | Vai trò |
|---|---|---|---|
| ESXi | Management | <ESXI_LAN_IP>/24 | Quản lý máy ảo |
| VPS dịch vụ | ens34 | <APP_LAN_IP>/24 | LAN, gateway <LAN_GATEWAY> |
| VPS dịch vụ | ens37 | <APP_DATA_IP>/24 | DATA, không gateway |
| VPS dịch vụ | tailscale0 | <APP_TAILSCALE_IP> | SSH quản trị qua VPN |
| VPS dữ liệu | ens34 | <DATA_LAN_IP>/24 | LAN, gateway <LAN_GATEWAY> |
| VPS dữ liệu | ens35 | <DATA_DATA_IP>/24 | DATA, không gateway |
| VPS dữ liệu | tailscale0 | <DATA_TAILSCALE_IP> | SSH quản trị qua VPN |

LAN dùng port group LAB-example; DATA dùng PG-DATA-example
trên vSwitch riêng không có uplink. Kiểm tra tên card thực tế trước khi dùng lệnh.
Các IP Tailscale có thể thay đổi khi đăng ký lại thiết bị.

```mermaid
flowchart TD
  U["Người dùng Internet"] --> CF["Cloudflare HTTPS"]
  CF --> T["cloudflared trên VPS dịch vụ"]
  T --> N["Nginx loopback: 8090 / 8091"]
  N --> A["Nextcloud 127.0.0.1:8080"]
  N --> K["Kuma 127.0.0.1:3001"]
  A --> D["PostgreSQL <DATA_DATA_IP>:5432"]
  V["Thành viên qua Tailscale"] --> S["SSH 22 trên hai VPS"]
  B["Script sao lưu trên VPS dịch vụ"] --> R["SSH LAN tới <DATA_LAN_IP>"]
```

## 2. Cấu hình IP tĩnh trên máy mới

Chỉ dùng ví dụ dưới đây khi dựng máy mới. Với máy đang chạy, giữ file netplan
hiện có và tránh tạo hai file định nghĩa trùng một card. Sao lưu file trước khi sửa.

Ví dụ VPS dịch vụ, nội dung `/etc/netplan/60-lurion.yaml`:

```yaml
network:
  version: 2
  ethernets:
    ens34:
      dhcp4: false
      addresses: [<APP_LAN_IP>/24]
      routes:
        - to: default
          via: <LAN_GATEWAY>
      nameservers:
        addresses: [<LAN_GATEWAY>, 1.1.1.1]
    ens37:
      dhcp4: false
      addresses: [<APP_DATA_IP>/24]
```

VPS dữ liệu: đổi ens34 thành <DATA_LAN_IP>/24; đổi ens37 thành ens35,
địa chỉ DATA thành <DATA_DATA_IP>/24. Không thêm default route cho DATA.

```bash
sudo chmod 600 /etc/netplan/60-lurion.yaml
sudo netplan generate
sudo netplan try
ip -br addr
ip route
```

`netplan try` yêu cầu xác nhận; dùng console ESXi nếu mất kết nối. Kiểm tra
default route qua ens34 và kết nối tới IP DATA đối diện.

## 3. UFW trên VPS dịch vụ

Thêm quy tắc trước khi bật tường lửa; giữ phiên SSH hiện tại.
Quy tắc 80 phục vụ ứng dụng ghi chú Bài 2 đang cùng VPS.

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow 80/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

Nextcloud 8080, proxy 8090/8091 và Kuma 3001 chỉ nghe 127.0.0.1.
Không tạo allow rule cho những cổng đó. Không mở 5432 trên VPS dịch vụ.

## 4. UFW trên VPS dữ liệu

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow in on ens34 from <APP_LAN_IP> to any port 22 proto tcp
sudo ufw allow in on ens35 from <APP_DATA_IP> to any port 5432 proto tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status numbered
```

SSH LAN từ .20 là ngoại lệ phục vụ script sao lưu hiện dùng .30.
Nếu còn rule SSH rộng `<LAN_NETWORK>/24`, chỉ xóa nó sau khi kiểm tra đủ
ba tài khoản qua VPN và SSH sao lưu .20 -> .30. Xem số rule trước khi xóa;
không dùng số thứ tự cũ sau mỗi lần xóa. Không reset UFW trên máy đang chạy.

## 5. Tailscale ACL

Mời hai bạn bằng đúng email đăng nhập thực tế; thành viên phải chấp nhận và
đưa máy vào cùng tailnet với hai VPS. Thêm email vào JSON không tự mời thiết bị.
Gộp các đoạn sau vào policy hiện có, giữ các nhóm/quy tắc của lab khác:

```json
{
  "groups": {
    "group:cloud-team": [
      "admin@example.com",
      "member-a@example.com",
      "member-b@example.com"
    ]
  },
  "acls": [
    {
      "action": "accept",
      "src": ["group:cloud-team"],
      "proto": "tcp",
      "dst": ["<APP_TAILSCALE_IP>:22", "<DATA_TAILSCALE_IP>:22"]
    }
  ]
}
```

Đây là policy tối thiểu minh họa, không phải toàn bộ policy hiện hành.
SSH dùng OpenSSH và khóa riêng từng thành viên, không bật Tailscale SSH.
Kiểm tra `tailscale status` thấy đúng hai VPS trước khi thử TCP 22.

## 6. SSH và tài khoản

Tạo labadmin, student01 và student02 trên cả hai VPS.
Mỗi người giữ private key riêng, chỉ đưa public key vào authorized_keys.

```bash
sudo adduser student01
sudo usermod -aG sudo student01
sudo install -d -o student01 -g student01 -m 700 /home/student01/.ssh
```

Lặp lại cho 177. File authorized_keys phải thuộc đúng tài khoản, mode 600.
Sau khi kiểm tra đăng nhập khóa trong phiên mới, cài mẫu SSH từ repo:

```bash
sudo install -m 644 deploy/ssh-key-only.conf /etc/ssh/sshd_config.d/00-lurion-key-only.conf
sudo sshd -t
# Chỉ reload nếu lệnh trên thành công:
sudo systemctl reload ssh
sudo sshd -T | grep -E '^(permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) '
```

Cần thấy: root=no, publickey=yes, password=no, keyboard-interactive=no.
Giữ phiên cũ tới khi thử lại thành công. Mật khẩu sudo vẫn sử dụng bình thường.

## 7. Fail2ban

Trên cả hai VPS, tại thư mục repo:

```bash
sudo apt-get install -y fail2ban python3-systemd
sudo install -m 644 deploy/fail2ban-sshd.local /etc/fail2ban/jail.d/sshd.local
sudo fail2ban-client -t
# Chỉ tiếp tục nếu cấu hình hợp lệ:
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

Jail sshd: 5 lần thất bại trong 10 phút, chặn 1 giờ bằng UFW.
Jail này bảo vệ OpenSSH; không tự bảo vệ trang đăng nhập Nextcloud.
Không diễn tập sai mật khẩu từ đường quản trị duy nhất. Nếu bị chặn nhầm,
dùng console ESXi kiểm tra và unban đúng IP bằng fail2ban-client.

## 8. Kiểm thử và phạm vi kết luận

Từ Windows LAN: Test-NetConnection tới .20:8080, .20:3001, .30:5432 phải False.
Từ thiết bị được phép trên Tailscale: TCP 22 hai VPS phải True; thử SSH key-only.
Trên VPS dịch vụ: psql tới <DATA_DATA_IP> phải xác thực được role nextcloud_app.
Public: /login Nextcloud và /status/lurion-cloud trả 200; /dashboard Kuma trả 404.
LAN không truy cập được cổng riêng không tương đương với quét Internet.
Không dùng kết quả quét IP Cloudflare làm bằng chứng đã quét origin VPS.

Cloudflare Tunnel kết nối ra ngoài; mô hình hiện tại không cần NAT chuyển tiếp
cổng vào VPS. Chứng thực tunnel, token Telegram, database password và private key
phải lưu ngoài Git. UFW là lớp host; ACL là lớp quyền mạng VPN. Việc cấu hình
này không chứng minh mọi tài khoản quản trị ứng dụng Nextcloud đã bị giới hạn VPN.

## Nguồn
- https://documentation.ubuntu.com/server/how-to/networking/configure-networks/
- https://documentation.ubuntu.com/server/how-to/security/firewalls/
- https://tailscale.com/docs/reference/syntax/policy-file
- https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/configuration-file/
