# Phân tích vi phạm SOLID trong ClubManager.cs

Dự án EduHub ban đầu chứa `ClubManager.cs` là một **God class** cố tình viết sai để minh họa các vi phạm nguyên lý SOLID. Dưới đây là phân tích chi tiết ít nhất 4 vi phạm SOLID chính cùng hậu quả và hướng khắc phục.

---

## 1. Vi phạm Single Responsibility Principle (SRP) — Nguyên lý Trách nhiệm Đơn

- **Vị trí vi phạm:** Các method `CreateClub`, `AddMemberToClub`, `CreateEvent`, `PrintClubReport` trong `ClubManager.cs`.
- **Mô tả chi tiết:** 
  - `CreateClub` thực hiện đồng thời 4 việc:
    1. Kiểm tra tính hợp lệ dữ liệu (validate tên CLB).
    2. Lưu trữ dữ liệu vào bộ nhớ (`_clubs.Add`).
    3. Ghi log trực tiếp ra file (`File.AppendAllText`).
    4. Gửi thông báo email cho chủ tịch CLB (logic thông báo phức tạp với if/else).
- **Hậu quả:** 
  - Class trở nên cồng kềnh, khó đọc, khó bảo trì.
  - Khi thay đổi cách ghi log (ví dụ chuyển sang database) hoặc cách gửi thông báo (thêm SMS, Slack), ta bắt buộc phải sửa đổi code bên trong `ClubManager`, dẫn đến rủi ro làm hỏng logic nghiệp vụ tạo CLB.
- **Cách khắc phục:** 
  - Tách biệt trách nhiệm thành các class riêng:
    - `Club`: Quản lý quy tắc nghiệp vụ của chính nó (validate tên, kiểm tra sức chứa).
    - `ClubService`: Chỉ điều phối nghiệp vụ (gọi repository lưu, gọi logger ghi log, gọi notifier gửi thông báo).
    - `IAppLogger`: Chuyên trách ghi log.
    - `INotificationService`: Chuyên trách gửi thông báo.

---

## 2. Vi phạm Open/Closed Principle (OCP) — Nguyên lý Đóng/Mở

- **Vị trí vi phạm:** 
  - Phần gửi thông báo trong `CreateClub` và `AddMemberToClub` (sử dụng chuỗi `if (email.Contains("@gmail.com")) ... else if (...)`).
  - Method `PrintClubReport` (chỉ in ra console, muốn xuất CSV phải viết thêm code hoặc sửa trực tiếp method).
- **Mô tả chi tiết:** 
  - Mỗi khi hệ thống cần hỗ trợ thêm kênh thông báo mới (ví dụ: SMS, Zalo, Slack) hoặc định dạng báo cáo mới (CSV, PDF), lập trình viên phải mở file `ClubManager.cs` ra và sửa lại cấu trúc `if-else` hoặc thêm `switch`.
- **Hậu quả:** 
  - Vi phạm nguyên tắc "Mở để mở rộng nhưng đóng để sửa đổi". Sửa code cũ dễ gây phát sinh lỗi (regression bugs).
- **Cách khắc phục:** 
  - Áp dụng **Factory Pattern** cho thông báo: Định nghĩa interface `INotificationService` với các class cài đặt riêng (`EmailNotificationService`, `SmsNotificationService`, `SlackNotificationService`), được tạo qua `INotificationServiceFactory`. Khi thêm kênh mới chỉ cần tạo class mới và thêm 1 nhánh trong Factory, không sửa code dịch vụ.
  - Áp dụng **Strategy Pattern** cho báo cáo: Định nghĩa `IReportStrategy` (`ConsoleReportStrategy`, `CsvReportStrategy`). Khi muốn đổi định dạng báo cáo chỉ cần truyền strategy tương ứng vào `ReportService`.

---

## 3. Vi phạm Dependency Inversion Principle (DIP) — Nguyên lý Đảo ngược Phụ thuộc

- **Vị trí vi phạm:** 
  - Gọi trực tiếp `File.AppendAllText(_logFilePath, ...)` bên trong các method nghiệp vụ.
- **Mô tả chi tiết:** 
  - Các module cấp cao (nghiệp vụ quản lý CLB) phụ thuộc trực tiếp vào module cấp thấp / chi tiết hạ tầng cụ thể (`File` I/O của hệ thống file).
- **Hậu quả:** 
  - Khó viết Unit Test cho nghiệp vụ vì mỗi lần chạy test sẽ thao tác thật trên ổ đĩa cứng (`club-log.txt`), gây chậm và phụ thuộc môi trường ngoài.
  - Không thể dễ dàng thay thế cơ chế ghi log (ví dụ đổi sang Console, database, hoặc mock logger khi test).
- **Cách khắc phục:** 
  - Tạo abstraction (interface) `IAppLogger` với phương thức `Info(string message)`.
  - Cài đặt `ConsoleLogger` và `FileLogger` kế thừa `IAppLogger`.
  - Tiêm (`inject`) `IAppLogger` qua constructor của service (`ClubService`).

---

## 4. Vi phạm Interface Segregation Principle (ISP) / Hoặc Liskov Substitution (LSP) liên quan đến Repository

- **Vị trí vi phạm:** 
  - `ClubManager` quản lý trực tiếp các collection `_clubs` và `_members` dạng `List<T>` bên trong class, không thông qua giao diện repository chuẩn.
- **Hậu quả:** 
  - Tăng độ chặt (tight coupling) giữa tầng nghiệp vụ và tầng lưu trữ dữ liệu, không thể thay đổi cách lưu trữ (từ InMemory sang Entity Framework / PostgreSQL) mà không sửa code nghiệp vụ.
- **Cách khắc phục:** 
  - Tách thành các interface repository nhỏ gọn, chuyên biệt (ISP): `IClubRepository`, `IMemberRepository`, `IEventRepository`.
  - Cài đặt `InMemoryClubRepository` và áp dụng **Decorator Pattern** (`LoggingClubRepository`) để bọc thêm tính năng ghi log truy cập repository mà không làm thay đổi code repository gốc.
