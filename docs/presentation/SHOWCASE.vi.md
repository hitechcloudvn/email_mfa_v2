<p align="center"><img src="images/banner-vi.png" alt="Email MFA V2 cho HostBill"></p>

# Showcase: Email MFA V2 cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Mã đăng nhập qua email cho HostBill, bấm gửi lại không làm hỏng mã trước.

Tải về: [PowerPoint](email_mfa_v2-vi.pptx) · [PDF](email_mfa_v2-vi.pdf)

## Rắc rối khi bấm gửi lại

| Trước đây | Với dự án này |
| --- | --- |
| Bấm gửi lại là mã đang trên đường bị huỷ | Mã trước vẫn dùng được tới khi dùng hoặc hết hạn |
| Độ dài và thời hạn mã bị cố định | Cả hai đều chỉnh được, có sẵn giá trị mặc định |
| Hỗ trợ không biết mã nào còn hiệu lực | Có trang liệt kê và thu hồi mã đang hoạt động |

## Module có gì

<img src="images/features-vi.png" alt="Nhiều mã cùng lúc; Lưu dạng SHA-256; Giới hạn số lần thử; Tách theo mục đích; Dấu vết; API">

## Một lần đăng nhập bằng mã

<img src="images/flow-vi.png" alt="Gửi → Nhập → Đối chiếu → Dọn dẹp">

## Bên trong module

| Thành phần | Nhiệm vụ |
| --- | --- |
| class.email_mfa_v2.php | Lớp chính, kế thừa lớp MFA của HostBill |
| lib/code_manager.php | Phát, kiểm tra và thu hồi mã |
| api/ | Controller và đường dẫn UserApi dùng chung phần xử lý |
| cron/ | Dọn dẹp hằng giờ |
| templates/ | Màn hình thiết lập, nhập mã, quản lý cho hai phía |
| lang/ | Tiếng Anh và tiếng Việt |

## Cài đặt

1. Chép thư mục vào includes/modules/Other/email_mfa_v2/
2. Cài Email MFA V2 ở Admin, Apps & Integrations, Modules
3. Đặt làm phương thức MFA mặc định
4. Kiểm tra tác vụ cron hằng giờ có chạy

```bash
cp -r email_mfa_v2 <hostbill>/includes/modules/Other/

# install it in Admin, Apps & Integrations, Modules
# schedule the hourly clean-up: 0 * * * *

curl -X POST 'https://<hostbill>/?api=email_mfa_v2/send' \
  -d 'user_type=Client&user_id=42&purpose=login'

curl -X POST 'https://<hostbill>/?api=email_mfa_v2/verify' \
  -d 'user_type=Client&user_id=42&code=123456' 
```

## Giới hạn về bảo mật

- **Email là yếu tố thứ hai.** Ai đọc được hộp thư thì đọc được mã
- **Nhiều mã cùng có hiệu lực.** Số mã tối đa càng cao, người đoán mò càng có cơ hội
- **Kiểm tra không phải đăng nhập.** API chỉ trả kết quả, phiên do ứng dụng của bạn giữ

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](email_mfa_v2-vi.pdf)
