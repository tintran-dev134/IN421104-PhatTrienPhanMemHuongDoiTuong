## Checklist hoàn thành Bài tập Ch02 — Refactoring EduHub

### Vi phạm SOLID đã được giải quyết

| # | Nguyên lý | Vi phạm ban đầu | Cách sửa |
|---|----------|----------------|-----------|
| 1 | **SRP** | `CreateClub` vừa validate, lưu, log, thông báo | Tách thành `ClubService` + `IAppLogger` + `INotificationService` |
| 2 | **OCP** | `if/else` Gmail/Yahoo/SMS cần sửa code cũ | Sử dụng `INotificationService` + `NotificationServiceFactory` |
| 3 | **DIP** | `File.AppendAllText`, `Console.WriteLine` trực tiếp | Dùng `IAppLogger`, `INotificationService` qua constructor |
| 4 | **SRP** | `CreateEvent` vừa tạo sự kiện vừa gửi thông báo | `EventService` chỉ gọi observer, không gửi trực tiếp |
| 5 | **SRP** | `PrintClubReport` vừa tính vừa in vừa ghi log | Dùng `IReportStrategy` cho định dạng, `ReportService` chỉ thống kê |

### Các Pattern đã áp dụng

| Pattern | Các thành phần | Mục đích |
|---------|---------------|----------|
| **Factory** | `NotificationServiceFactory`, `INotificationServiceFactory`, `NotificationChannel` | Tạo `INotificationService` theo kênh, dễ thêm kênh mới |
| **Decorator** | `LoggingClubRepository` | Bọc repository để ghi log truy cập, không sửa repository gốc |
| **Strategy** | `IReportStrategy`, `ConsoleReportStrategy`, `CsvReportStrategy` | Đa dạng hóa định dạng báo cáo không sửa logic nghiệp vụ |
| **Observer** | `IEventObserver`, `EmailNotifier`, `LogNotifier` | Báo cho các thành viên khi có sự kiện mới |

### Cấu trúc thư mục

```
EduHub.Ch02/
├─ Domain/         # Entity: Club, Member, Event (quy tắc nghiệp vụ)
├─ Logging/        # IAppLogger, ConsoleLogger, FileLogger
├─ Notifications/  # INotificationService, INotificationServiceFactory, NotificationChannel
│   ├─ EmailNotificationService, SmsNotificationService, SlackNotificationService
├─ Patterns/
│   ├─ Observers/  # IEventObserver, EmailNotifier, LogNotifier
│   └─ Strategies/ # IReportStrategy, ConsoleReportStrategy, CsvReportStrategy, ClubStat
├─ Repositories/   # IClubRepository, IMemberRepository, IEventRepository
│   ├─ InMemory*Repositories
│   └─ LoggingClubRepository (Decorator)
└─ Services/       # IClubService, IEventService, IReportService
    ├─ ClubService, EventService, ReportService

EduHub.Ch02.Tests/
├─ Domain/         # ClubTests, EventTests (xUnit, AAA)
├─ Patterns/       # PatternTests (4 pattern)
└─ Services/       # (bổ sung test service nếu cần)
```

### Chạy bài test

```bash
dotnet build EduHub.Ch02.sln
dotnet test EduHub.Ch02.sln       # 21 test qua
dotnet run --project EduHub.Ch02  # demo 5 khối output
```

### Workflow Git (yêu cầu bài tập)

1. **Tạo nhánh**: `git checkout -b feature/solid-refactor main`
2. **Commit theo Conventional Commits** (ít nhất 5 commit):
   - `feat: tách ClubManager thành ClubService + repositories`
   - `feat: thêm INotificationService + Factory`
   - `feat: áp dụng Decorator cho LoggingClubRepository`
   - `feat: áp dụng Strategy cho IReportStrategy`
   - `feat: áp dụng Observer cho EventService`
3. **Rebase lên main mới nhất**: `git rebase main`
4. **Xử lý conflict** nếu có (dùng `git status`, `git add`, `git rebase --continue`)
5. **Mở Pull Request** trên LMS với mô tả:
   - **What**: Refactoring ClubManager thành các class nhỏ, áp SOLID + 4 pattern
   - **Why**: Code cũ vi phạm SRP/OCP/DIP, khó test, khó mở rộng kênh thông báo/báo cáo
   - **How to test**: Chạy `dotnet test`, kiểm tra 5 khối output khi chạy chương trình
6. **Review PR**: Có ít nhất 2 nhận xét review trên PR của chính bạn

### Tiêu chuẩn chấm (Rubric)

| # | Mô tả | Điểm |
|---|-------|------|
| 1 | Phân tích ≥4 vi phạm SOLID trong docs/solid-analysis.md | 15 |
| 2 | Refactor thành tối thiểu 4 class, phụ thuộc qua interface | 30 |
| 3 | Áp dụng Factory, Decorator, Strategy, Observer | 25 |
| 4 | 6 unit test xUnit theo Arrange-Act-Assert cho Domain | 15 |
| 5 | Nhánh, 5 commit trở lên, rebase, Pull Request có mô tả | 15 |

**Tổng cộng: 100 điểm**