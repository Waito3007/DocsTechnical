# OutcomeManagementService - Test Documentation

## 🎯 Mục đích

Repository này chứa **Unit Tests** và **Integration Tests** cho OutcomeManagementService.

## 📚 Bắt đầu nhanh

### Bước 1: Đọc documents cơ bản

**Nếu bạn chưa từng viết test**, đọc theo thứ tự:

1. **[Unit Test vs Integration Test](./UnitTest_vs_IntegrationTest.md)** - Hiểu 2 loại test khác nhau
2. **[Tại sao dùng xUnit?](./Why_xUnit_For_IntegrationTest.md)** - Tại sao chọn xUnit framework
3. **[Mock Pattern](./01_Mock_Pattern.md)** - Hiểu Mock là gì và cách dùng
4. **[Fixture Pattern](./02_Fixture_Pattern.md)** - Setup Integration Test với Fixture
5. **[Helpers & Utilities](./03_Helpers_And_Utilities.md)** - Các tiện ích viết test nhanh
6. **[Project Structure](./04_Project_Structure.md)** - Cấu trúc tổng thể project

### Bước 2: Xem ví dụ thực tế

Mở `UnitTests/Account/` để xem 2 loại test:
- `AccountServiceTest.cs` - Unit Test với Mock
- `AccountServiceIntegrationTest.cs` - Integration Test với Fixture

### Bước 3: Chạy tests

```bash
# Chạy tất cả tests
dotnet test

# Chạy tests của Account service
dotnet test --filter "FullyQualifiedName~AccountServiceTest"

# Chạy chỉ Unit Tests
dotnet test --filter "FullyQualifiedName~Test&FullyQualifiedName!~Integration"

# Chạy chỉ Integration Tests
dotnet test --filter "FullyQualifiedName~IntegrationTest"
```

## 🏗️ Cấu trúc Project

```
OutcomeManagementServiceTest/
│
├── 📚 doc/                          ← Bạn đang ở đây
│   ├── README.md                    ← File này
│   ├── 01_Mock_Pattern.md           
│   ├── 02_Fixture_Pattern.md        
│   ├── 03_Helpers_And_Utilities.md  
│   ├── 04_Project_Structure.md      
│   ├── UnitTest_vs_IntegrationTest.md
│   └── Why_xUnit_For_IntegrationTest.md
│
├── 🔧 Fixtures/                     ← Setup cho Integration Test
│   └── DatabaseFixture.cs          
│
├── 🛠️ Helpers/                      ← Utilities
│   ├── TestDataHelper.cs           
│   ├── AssertionHelper.cs          
│   ├── DatabaseHelper.cs           
│   └── MockHelper.cs               
│
├── 🎭 Mocks/                        ← Mock cho Unit Test
│   ├── AccountMock.cs              
│   ├── RoleMock.cs                 
│   ├── EmailMock.cs                
│   └── ... (9 services)
│
└── 🧪 UnitTests/                    ← Test files
    ├── Account/
    │   ├── AccountServiceTest.cs
    │   └── AccountServiceIntegrationTest.cs
    ├── Role/
    ├── Email/
    ├── Voucher/
    └── ... (9 services)
```

## 📖 Documents Chi tiết

### 1. [Unit Test vs Integration Test](./UnitTest_vs_IntegrationTest.md)

**Đọc khi**: Bạn chưa rõ sự khác biệt giữa 2 loại test

**Nội dung**:
- Unit Test là gì? Integration Test là gì?
- Khi nào dùng loại nào?
- So sánh chi tiết với ví dụ code
- Làm sao để test "đúng" thay vì "auto đúng"

### 2. [Tại sao dùng xUnit cho Integration Test?](./Why_xUnit_For_IntegrationTest.md)

**Đọc khi**: Thắc mắc tại sao dùng xUnit thay vì NUnit/MSTest

**Nội dung**:
- So sánh xUnit vs NUnit vs MSTest
- Test Isolation trong xUnit
- Fixtures (IClassFixture, ICollectionFixture)
- Parallel Execution
- Theory Tests
- Ví dụ thực tế

### 3. [Mock Pattern](./01_Mock_Pattern.md)

**Đọc khi**: Viết Unit Test, cần hiểu Mock

**Nội dung**:
- Mock là gì? Tại sao cần Mock?
- Folder Mocks trong project
- Chi tiết AccountMock.cs
- Các kỹ thuật Mock với Moq
- Setup, Verify, Callback
- Best Practices

### 4. [Fixture Pattern](./02_Fixture_Pattern.md)

**Đọc khi**: Viết Integration Test, cần setup database

**Nội dung**:
- Fixture là gì? Tại sao cần Fixture?
- IClassFixture vs ICollectionFixture
- DatabaseFixture.cs chi tiết
- Seed data, cleanup
- Performance comparison
- Best Practices

### 5. [Helpers & Utilities](./03_Helpers_And_Utilities.md)

**Đọc khi**: Code test bị lặp, muốn viết nhanh hơn

**Nội dung**:
- TestDataHelper - Tạo test data
- AssertionHelper - Custom assertions
- DatabaseHelper - Database utilities
- MockHelper - Mock setup helpers
- Extension Methods
- Best Practices

### 6. [Project Structure](./04_Project_Structure.md)

**Đọc khi**: Muốn hiểu tổng quan project

**Nội dung**:
- Cấu trúc folder chi tiết
- Vai trò từng folder
- Workflow viết test
- Naming conventions
- Commands thường dùng
- Metrics & Goals

## 🚀 Quick Start - Viết test mới

### Viết Unit Test

**Bước 1**: Tạo file test
```
UnitTests/YourService/YourServiceTest.cs
```

**Bước 2**: Code template
```csharp
using IServices;
using Models.Types;
using Moq;
using Xunit;
using OutcomeManagementServiceTest.Helpers;

namespace OutcomeManagementServiceTest.UnitTests.YourService;

public class YourServiceTest
{
    private readonly Mock<IYourService> _mockService;

    public YourServiceTest()
    {
        _mockService = new Mock<IYourService>();
    }

    [Fact]
    public async Task YourMethod_WithValidData_ShouldSucceed()
    {
        // Arrange
        var request = TestDataHelper.CreateYourRequest();
        _mockService
            .Setup(x => x.YourMethodAsync(It.IsAny<YourRequest>()))
            .ReturnsAsync(new YourResponse());

        // Act
        var result = await _mockService.Object.YourMethodAsync(request);

        // Assert
        Assert.NotNull(result);
        _mockService.Verify(
            x => x.YourMethodAsync(It.IsAny<YourRequest>()), 
            Times.Once
        );
    }
}
```

### Viết Integration Test

**Bước 1**: Tạo file test
```
UnitTests/YourService/YourServiceIntegrationTest.cs
```

**Bước 2**: Code template
```csharp
using IServices;
using Microsoft.Extensions.DependencyInjection;
using Models;
using OutcomeManagementServiceTest.Fixtures;
using OutcomeManagementServiceTest.Helpers;
using Xunit;

namespace OutcomeManagementServiceTest.UnitTests.YourService;

public class YourServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly IYourService _service;
    private readonly ApplicationDbContext _dbContext;

    public YourServiceIntegrationTest(DatabaseFixture fixture)
    {
        _service = fixture.ServiceProvider.GetRequiredService<IYourService>();
        _dbContext = fixture.DbContext;
    }

    [Fact]
    public async Task YourMethod_WithValidData_ShouldSaveToDatabase()
    {
        // Arrange
        var request = TestDataHelper.CreateYourRequest();

        // Act
        await _service.YourMethodAsync(request);

        // Assert
        var entity = await _dbContext.YourEntities
            .FirstOrDefaultAsync(e => e.Id == request.Id);
        
        Assert.NotNull(entity);
    }
}
```

## 📊 Test Coverage

### Mục tiêu

```
✅ Services: 80%+
✅ Controllers: 70%+
✅ Repositories: 60%+
✅ Overall: 75%+
```

### Tỷ lệ khuyến nghị

```
📊 70% Unit Tests      (nhanh, test logic đơn giản)
📊 25% Integration     (chậm hơn, test flow quan trọng)
📊 5%  E2E Tests       (chậm nhất, test critical paths)
```

## 🎯 9 Services cần test

```
✅ 1. AccountService    → AccountMock.cs
✅ 2. RoleService       → RoleMock.cs
✅ 3. EmailService      → EmailMock.cs
✅ 4. VoucherService    → VoucherMock.cs
⬜ 5. ProjectService    → ProjectMock.cs (TODO)
⬜ 6. ProfileService    → ProfileMock.cs (TODO)
⬜ 7. CalendarService   → CalendarMock.cs (TODO)
⬜ 8. SystemService     → SystemMock.cs (TODO)
⬜ 9. BackgroundService → BackgroundMock.cs (TODO)
```

Mỗi service cần 2 files test:
- `ServiceTest.cs` - Unit Test
- `ServiceIntegrationTest.cs` - Integration Test

## 💡 Tips & Best Practices

### ✅ DO

- ✅ Đặt tên test rõ ràng: `MethodName_Scenario_ExpectedResult`
- ✅ Mỗi test chỉ test 1 điều
- ✅ Dùng Arrange-Act-Assert pattern
- ✅ Dùng TestDataHelper để tạo data
- ✅ Dùng AssertionHelper cho assertions phức tạp
- ✅ Unique data trong mỗi test (dùng Guid)

### ❌ DON'T

- ❌ Test private methods
- ❌ Test nhiều thứ trong 1 test
- ❌ Hard-code test data
- ❌ Modify seed data trong test
- ❌ Dependencies giữa các tests

## 🔧 Troubleshooting

### Test fail vì database conflict
```csharp
// ✅ Solution: Dùng unique name
var uniqueName = $"test_{Guid.NewGuid().ToString()[..8]}";
var account = new Account { AccountName = uniqueName };
```

### Test chạy chậm
```csharp
// ✅ Solution: Dùng Mock cho Unit Test
// ✅ Solution: Dùng Fixture để share setup
```

### Code test bị lặp
```csharp
// ✅ Solution: Tạo Helper method
public static class TestDataHelper
{
    public static CreateAccountRequest CreateAccountRequest() { }
}
```

## 📞 Support

### Gặp vấn đề?

1. **Đọc docs** trong folder `doc/`
2. **Xem examples** trong `UnitTests/Account/`
3. **Search** trong docs với Ctrl+F

### Muốn contribute?

1. Follow naming conventions
2. Thêm tests cho service mới
3. Update docs nếu cần
4. Ensure > 75% coverage

## 📈 Progress Tracking

### Current Status
```
📊 Test Files: 6/18 (33%)
📊 Unit Tests: 15 tests
📊 Integration Tests: 5 tests
📊 Total Coverage: ~40%

🎯 Goal: 75% coverage, 50+ tests
```

### Next Steps
```
1. ✅ Complete AccountService tests
2. ⬜ Add RoleService tests
3. ⬜ Add EmailService tests
4. ⬜ Add VoucherService tests
5. ⬜ Add remaining 5 services
```

## 🎓 Learning Path

### Beginner (Chưa biết test)
```
1. Đọc UnitTest_vs_IntegrationTest.md
2. Đọc Why_xUnit_For_IntegrationTest.md
3. Xem AccountServiceTest.cs (Unit Test example)
4. Viết test đơn giản cho 1 service
```

### Intermediate (Đã biết cơ bản)
```
1. Đọc Mock_Pattern.md
2. Đọc Fixture_Pattern.md
3. Xem AccountServiceIntegrationTest.cs
4. Viết cả Unit Test và Integration Test
```

### Advanced (Muốn optimize)
```
1. Đọc Helpers_And_Utilities.md
2. Tạo custom Helpers cho project
3. Optimize test performance
4. Setup CI/CD with code coverage
```

## 📚 External Resources

### Docs & Tutorials
- [xUnit Documentation](https://xunit.net/)
- [Moq Documentation](https://github.com/moq/moq4)
- [Microsoft Testing Guide](https://docs.microsoft.com/en-us/dotnet/core/testing/)

### Best Practices
- [Unit Testing Best Practices](https://docs.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)
- [Integration Testing Guide](https://docs.microsoft.com/en-us/aspnet/core/test/integration-tests)

---

## 🎉 Kết luận

Bạn đã có đầy đủ:
- ✅ Documents chi tiết về mọi khái niệm
- ✅ Examples thực tế để tham khảo
- ✅ Helpers & Utilities để viết test nhanh
- ✅ Best practices để code chất lượng

**Bắt đầu ngay**: Chọn 1 service và viết test đầu tiên!

---

*Last updated: 2025-10-29*

