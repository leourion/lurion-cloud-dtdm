# SLA và SLO – Lurion Cloud

## Phạm vi
Dịch vụ SaaS lưu trữ và chia sẻ tệp bằng Nextcloud phục vụ học tập.
Nhóm công bố thời gian chạy thử và lịch bảo trì cho người dùng.
Các số dưới đây là mục tiêu, không phải kết quả đã đo được.

## Mục tiêu
| Chỉ tiêu | Mục tiêu |
|---|---|
| Tính sẵn sàng | Từ 99% trong khung thời gian chạy thử đã công bố |
| Kiểm tra dịch vụ | Mỗi 60 giây |
| Phát hiện và gửi cảnh báo gián đoạn | Trong 5 phút khi Kuma và mạng vẫn hoạt động |
| Quota tài khoản thông thường | 500 MB |
| Sao lưu | Hằng ngày lúc 02:00, giờ Việt Nam |
| RPO | Tối đa 24 giờ nếu các lượt sao lưu hằng ngày thành công |
| RTO | Mục tiêu 60 phút; cần đo qua bài thử khôi phục |
| Lưu giữ | 1 bản thành công trên VPS dịch vụ, tối đa 3 bản trên VPS dữ liệu |

## Cách đo
Tính sẵn sàng = thời gian hoạt động / tổng thời gian trong phạm vi đo × 100%.
Dùng dữ liệu monitor Uptime Kuma và ghi rõ thời điểm bắt đầu, kết thúc.
Ghi riêng thời gian bảo trì; công bố rõ nếu loại trừ khỏi phép tính.
Không suy rộng số liệu chạy thử ngắn thành kết quả vận hành cả tháng.

## Trách nhiệm
Nhóm quản trị tài khoản, bảo mật, sao lưu và xử lý sự cố.
Người dùng giữ kín mật khẩu, tuân thủ quota và không tải nội dung trái phép.
Khi có sự cố, nhóm thông báo qua trang trạng thái và kênh liên hệ đã thống nhất.

## Giới hạn
Hạ tầng phụ thuộc laptop, ESXi, nguồn điện và Internet của nhóm.
Chưa triển khai tính sẵn sàng cao.
Không cam kết dịch vụ hoạt động khi laptop hoặc ESXi bị tắt.
