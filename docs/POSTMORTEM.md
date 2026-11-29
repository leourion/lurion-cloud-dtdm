# Hậu kiểm diễn tập gián đoạn Nextcloud

## 1. Mục đích và phạm vi
Chủ động dừng container Nextcloud để kiểm tra phát hiện gián đoạn,
gửi cảnh báo và khôi phục dịch vụ.
Đây là diễn tập có kiểm soát, không phải sự cố ngoài dự kiến.

## 2. Ảnh hưởng
Người dùng tạm thời không truy cập được Nextcloud qua drive.lurion.id.vn.
Phạm vi thao tác là container app trong /opt/nextcloud.

## 3. Dòng thời gian
Múi giờ: Việt Nam, UTC+7.

| Sự kiện |
|---|
| Dừng container app |
| Kuma xác nhận Down |
| Telegram nhận cảnh báo Down |
| Khởi động lại container app |
| Kuma xác nhận Up |
| Telegram nhận thông báo Up |

## 4. Nguyên nhân
Người quản trị chủ động chạy lệnh:
    cd /opt/nextcloud
    sudo docker compose stop app

Khi container dừng, proxy không nhận được phản hồi Nextcloud bình thường.
Monitor HTTPS kiểm tra từ khóa "installed":true để phát hiện gián đoạn.

## 5. Khắc phục
Khởi động lại container:
    cd /opt/nextcloud
    sudo docker compose start app

Kiểm tra:
    sudo docker compose ps
    curl -sS http://127.0.0.1:8080/status.php

Kết quả mong đợi: installed=true và maintenance=false.
Mở lại Nextcloud, đăng nhập và kiểm tra một tệp đã có.

## 6. Kết quả thực tế
- Phát hiện Down: có.
- Telegram nhận Down và Up: có.
- Người dùng truy cập lại được: có.
- Thời gian phát hiện: có.
- Thời gian gián đoạn: có
- Kết quả so với mục tiêu cảnh báo trong 5 phút: đúng.

## 7. Bài học và cải tiến
- Cần gắn kênh thông báo vào monitor và gửi Test trước diễn tập.
- Lưu thời gian, ảnh Down/Up và thông báo để đối chiếu.
- Kuma hiện cùng VPS dịch vụ nên không cảnh báo được khi cả VPS đó tắt.
- Hướng cải tiến: đặt bộ giám sát trên máy độc lập.
- Bảo trì sao lưu có thể tạo gián đoạn; cần thông báo lịch cho người dùng.

## 8. Minh chứng
Bổ sung ảnh dashboard Down/Up, tin Telegram và kết quả kiểm tra sau phục hồi.
Không đưa Bot Token, mật khẩu hoặc khóa riêng vào minh chứng.
