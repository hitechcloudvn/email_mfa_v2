<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="Email MFA V2 cho HostBill: Mã đăng nhập qua email cho HostBill, bấm gửi lại không làm hỏng mã trước"></p>

# Email MFA V2 cho HostBill

[English](README.md) · **Tiếng Việt**

Module xác thực bước hai cho HostBill, gửi mã dùng một lần qua email. Mặc định tối đa năm mã cùng còn hiệu lực, mỗi mã dùng một lần, nên email đến trễ vẫn dùng được sau khi người dùng đã bấm gửi lại. Mã được lưu dưới dạng băm, số lần thử bị giới hạn và mỗi lần phát mã đều có dấu vết.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/email_mfa_v2-vi.pptx), [PDF](docs/presentation/email_mfa_v2-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module có gì: Nhiều mã cùng lúc; Lưu dạng SHA-256; Giới hạn số lần thử; Tách theo mục đích; Dấu vết; API"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Gửi → Nhập → Đối chiếu → Dọn dẹp"></p>

## So với module có sẵn

| Tính năng | `email_mfa` có sẵn | Module này (V2) |
| --- | --- | --- |
| Nhiều mã cùng hiệu lực | Không | Có (mặc định 5, chỉnh được) |
| Thời hạn mã | Cố định 3600 giây | Mặc định 1200 giây, tối thiểu 60 |
| Độ dài mã | Cố định 6 | 4 đến 15 |
| Cách lưu mã | Lưu mã gốc trong `HBCache` | Chỉ lưu băm SHA-256 |
| Dấu vết | Không | `ip_address`, `user_agent`, `created_at` |
| Tách theo mục đích | Dùng chung cho đăng nhập, thiết lập, thao tác | Tách riêng trong bộ nhớ đệm và cơ sở dữ liệu |
| Dọn dẹp | Không | Mỗi giờ, xoá mã đã dùng hoặc hết hạn quá 24 giờ |
| Trang quản lý mã | Không | Liệt kê và thu hồi |
| REST API | Không | Sáu đường dẫn JSON |

## Cài đặt

1. Chép cả thư mục `email_mfa_v2/` vào `includes/modules/Other/email_mfa_v2/` của HostBill.
2. Vào **Admin → Apps & Integrations → Modules**.
3. Tìm **Email MFA V2** và bấm **Install**. Bước này tạo bảng `hb_email_mfa_codes`, ba mẫu email `MFA:Email V2:Verify Login`, `Setup`, `Action` và 18 khoá ngôn ngữ (Anh, Việt).
4. Kích hoạt module và đặt làm phương thức MFA mặc định (Admin → Apps & Integrations → MFA → Set default).

## Cấu hình

| Ô cấu hình | Mặc định | Ghi chú |
| --- | --- | --- |
| `Code Length` | `6` | 4 đến 15 ký tự |
| `Code TTL (seconds)` | `1200` | 20 phút, tối thiểu 60 giây |
| `Max Active Codes per User` | `5` | Vượt quá thì bỏ mã cũ nhất, trần cứng 50 |
| `Auto-send code after login` | `1` | Tự gửi mã sau khi nhập mật khẩu |
| `Cache Backend` | `auto` | Chọn `db_only` nếu HBCache không ổn định |

## Cách hoạt động

1. **Phát mã:** tạo mã, băm SHA-256, ghi vào `hb_email_mfa_codes` kèm giờ hết hạn, đưa vào bộ nhớ đệm, bỏ mã cũ nhất nếu vượt giới hạn, rồi gửi email.
2. **Kiểm tra:** áp giới hạn số lần thử, đọc bộ nhớ đệm (không có thì đọc cơ sở dữ liệu), so sánh bằng `hash_equals()`, khớp thì đánh dấu mã đã dùng.
3. **Tắt MFA:** xoá đăng ký MFA, thu hồi mọi mã và xoá bộ nhớ đệm của cả ba mục đích.
4. **Dọn dẹp:** `call_Hourly` xoá mã đã dùng và mã hết hạn quá 24 giờ. Lịch nên đặt: `0 * * * *`.

## API

Có hai lối gọi, cùng phần xử lý và cùng giới hạn: `?api=email_mfa_v2/<method>` (HBController) và `/email_mfa_v2/<method>/<args>` (UserApi).

| Đường dẫn | Việc làm |
| --- | --- |
| `GET ?api=email_mfa_v2/status` | Tình trạng đăng ký và số mã đang hoạt động |
| `POST ?api=email_mfa_v2/send` | Phát và gửi mã mới. Lỗi gửi thư trả HTTP 502 `send_failed` |
| `POST ?api=email_mfa_v2/verify` | Kiểm tra mã. Đúng trả 200, sai hoặc hết hạn trả 401 |
| `GET ?api=email_mfa_v2/listactive` | Liệt kê mã đang hoạt động, chỉ có 8 ký tự đầu của băm |
| `POST ?api=email_mfa_v2/revokeall` | Thu hồi mọi mã, vẫn giữ đăng ký MFA |
| `POST ?api=email_mfa_v2/disable` | Tắt MFA của người dùng |

Tham số bắt buộc: `user_type` (`Admin` hoặc `Client`) và `user_id` (chấp nhận `client_id` cho khách hàng). `verify` cần thêm `code`. `purpose` nhận `login`, `setup` hoặc `action`, mặc định `login`. API không tự đăng nhập người dùng.

```bash
# Gửi mã đăng nhập
curl -X POST 'https://billing.example.com/?api=email_mfa_v2/send' \
  -d 'user_type=Client&user_id=42&purpose=login'

# Kiểm tra mã
curl -X POST 'https://billing.example.com/?api=email_mfa_v2/verify' \
  -d 'user_type=Client&user_id=42&purpose=login&code=123456'
```

Mẫu câu trả lời, cấu trúc bảng và sơ đồ thư mục có trong [README tiếng Anh](README.md#api-surfaces).

## Ghi chú bảo mật

- Mã gốc không được lưu ở đâu. Mã số ngắn vẫn có thể bị dò ngược từ băm, vì vậy thời hạn ngắn và dùng một lần mới là phần hạn chế rủi ro khi lộ bảng dữ liệu.
- Giới hạn 8 lần thử trong 5 phút cho mỗi người dùng và địa chỉ.
- Mọi biểu mẫu có `{securitytoken}` chống CSRF.
- Việc gửi thư dùng `Mailer` của HostBill với cấu hình TLS do quản trị viên đặt.

## Xử lý sự cố

| Hiện tượng | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| Không nhận được mã | Mẫu email đang tắt | Bật `MFA:Email V2:Verify *` trong Admin → Settings → Email Templates |
| `email_mfa_v2_send_failed` | Như trên, hoặc thiếu cấu hình SMTP | Xem Admin → Settings → Mail |
| `email_mfa_v2_rate_limited` | Thử quá 8 lần trong 5 phút | Chờ hết thời gian |
| Mã tồn đọng nhiều | Cron không chạy | Đặt lịch cho `call_Hourly` |
| Mã đúng mà vẫn báo sai | Mã đã dùng, hết hạn hoặc bị bỏ do vượt giới hạn | Xem trang quản lý mã |
| API trả 400 `missing_user_id` | Thiếu `user_id` và `client_id` | Truyền một trong hai |
| API trả 400 `api_only` | Gọi không qua API của HostBill | Dùng `?api=email_mfa_v2/...` với khoá API hợp lệ |

## Giấy phép

© 2026 Pho Tue SoftWare And Technology Solutions JSC. Pho Tue Non-Commercial Use License v1.0, xem [LICENSE.md](LICENSE.md). Quyền dùng thương mại: [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).

## Tài liệu dự án

[Giấy phép](LICENSE.md) · [Giấy phép thương mại](COMMERCIAL-LICENSE.md) · [Thông báo pháp lý](NOTICE.md) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
