# Ch05 — Đáp án mẫu: Argon2id, JWT access + refresh, Identity, Policy, QR check-in (dành cho GV)

Cấu trúc 4 lớp (Domain, Application, Infrastructure, API) cộng `EduHub.Tests`. Điền đủ mọi TODO của `starter/`.

## Cách chạy

```bash
cd 02_Projects/ch05/solution
docker compose up -d postgres            # PostgreSQL 16, DB "eduhub", mật khẩu mặc định "secret"
dotnet user-secrets set "JwtSettings:Secret" "chuoi-ngau-nhien-it-nhat-32-ky-tu-abcdef" --project EduHub.API
dotnet test                              # 22 test xanh
dotnet run --project EduHub.API          # xem URL in ra console, mở /swagger
./demo.sh                                # kịch bản curl 18 bước (mặc định http://localhost:5050)
```

Có thể thay user-secrets bằng biến môi trường `JwtSettings__Secret` (xem `.env.example`).
Secret ngắn hơn 32 byte thì API từ chối khởi động. Lần chạy đầu API tự tạo bảng (`EnsureCreated`) và seed dữ liệu mẫu.

Tài khoản demo: `admin@eduhub.local / Admin@123` (Admin), `member@eduhub.local / Member@123` (Member),
`organizer@eduhub.local / Organizer@123` (Member có claim `permission = qr.issue`).

## Endpoint

| Method | URL | Quyền |
|---|---|---|
| POST | `/api/auth/register` | công khai; Identity kiểm tra mật khẩu (yếu hoặc trùng email: 400) |
| POST | `/api/auth/login` | công khai -> `{accessToken, refreshToken, expiresIn:3600, tokenType}` |
| POST | `/api/auth/refresh` | công khai (cần refresh token) -> cặp token mới, token cũ bị thu hồi |
| POST | `/api/auth/logout` | thu hồi refresh token (204) |
| GET | `/api/auth/me` | đăng nhập; trả các claim trong access token |
| GET | `/api/clubs`, `/api/events` | đăng nhập (thiếu token: 401) |
| POST/DELETE | `/api/clubs`, DELETE `/api/events/{id}` | policy `AdminOnly` (Member: 403) |
| POST | `/api/events/{id}/register` | đăng nhập |
| POST | `/api/events/{id}/generate-qr` | policy `CanIssueQr` (Admin hoặc claim `qr.issue`) -> `{qrPayload, expiresAt}` (15 phút) |
| POST | `/api/events/{id}/checkin` body `{"qrPayload":"..."}` | đăng nhập; 400 QR sai/hết hạn/sai sự kiện, 403 chưa đăng ký, 409 trùng |

## Ghi chú cho GV

- Argon2id: 64 MB, 4 vòng lặp, 2 luồng, salt 16 byte (theo đề). `IdentityArgon2Hasher` cắm Argon2id vào Identity thay cho PBKDF2 mặc định.
- Đăng nhập sai email hay sai mật khẩu đều trả 401 cùng thông điệp (không lộ email nào tồn tại).
- Refresh token: ngẫu nhiên 32 byte, DB chỉ lưu SHA-256. Xoay vòng mỗi lần làm mới; token đã thu hồi mà bị dùng lại thì thu hồi toàn bộ refresh token của người đó.
- `MapInboundClaims = false` + `RoleClaimType = "role"`: nếu thiếu, claim `sub` bị đổi tên và kiểm tra vai trò có thể sai (lỗi SV hay gặp).
- Policy `CanIssueQr` dùng `RequireAssertion`: Admin hoặc claim `permission = qr.issue`. Claim của người dùng được đưa vào access token lúc đăng nhập.
- QR payload: `base64url(json{eventId,issuedAt}).base64url(HMAC-SHA256)`; kiểm tra chữ ký trước, rồi hạn 15 phút, rồi eventId khớp URL. Dùng `TimeProvider` để test được việc hết hạn.
- CORS giới hạn origin (`Cors:AllowedOrigins`), HSTS và chuyển hướng HTTPS ngoài Development, rate limiting 10 lần/phút cho nhóm auth và 20 lần/phút cho check-in.
- Refresh token trả trong body JSON nên không cần chống CSRF; nếu chuyển sang cookie HttpOnly thì phải thêm `SameSite` và chống CSRF.
