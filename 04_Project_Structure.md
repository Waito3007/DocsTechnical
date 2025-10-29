# Cấu trúc Project Test - Tổng quan

## 1. Cấu trúc Folder

```
OutcomeManagementServiceTest/
│
├── doc/                                      ← 📚 Documents
│   ├── README.md                            ← Hướng dẫn tổng quan
│   ├── 01_Mock_Pattern.md                   ← Giải thích Mock
│   ├── 02_Fixture_Pattern.md                ← Giải thích Fixture
│   ├── 03_Helpers_And_Utilities.md          ← Giải thích Helpers
│   ├── 04_Project_Structure.md              ← File này
│   ├── UnitTest_vs_IntegrationTest.md       ← So sánh Unit vs Integration
│   └── Why_xUnit_For_IntegrationTest.md     ← Tại sao dùng xUnit
│
├── Fixtures/                                 ← 🔧 Setup cho Integration Test
│   ├── DatabaseFixture.cs                   ← Setup database & seed data
│   ├── WebApplicationFixture.cs             ← Setup test server (nếu cần)
│   └── ConfigurationFixture.cs              ← Setup configuration
│
├── Helpers/                                  ← 🛠️ Utilities & Extensions
│   ├── TestDataHelper.cs                    ← Tạo test data nhanh
│   ├── AssertionHelper.cs                   ← Custom assertions
│   ├── DatabaseHelper.cs                    ← Database utilities
│   ├── MockHelper.cs                        ← Mock setup helpers
│   └── StringExtensions.cs                  ← Extension methods
│
├── Mocks/                                    ← 🎭 Mock objects cho Unit Test
│   ├── AccountMock.cs                       ← Mock AccountService
│   ├── RoleMock.cs                          ← Mock RoleService
│   ├── EmailMock.cs                         ← Mock EmailService
│   ├── VoucherMock.cs                       ← Mock VoucherService
│   ├── ProjectMock.cs                       ← Mock ProjectService
│   ├── ProfileMock.cs                       ← Mock ProfileService
│   ├── CalendarMock.cs                      ← Mock CalendarService
│   ├── SystemMock.cs                        ← Mock SystemService
│   └── BackgroundMock.cs                    ← Mock BackgroundService
│
└── UnitTests/                                ← 🧪 Test files
    ├── Account/
    │   ├── AccountServiceTest.cs            ← Unit Test (dùng Mock)
    │   └── AccountServiceIntegrationTest.cs ← Integration Test (dùng Fixture)
    │
    ├── Role/
    │   ├── RoleServiceTest.cs
    │   └── RoleServiceIntegrationTest.cs
    │
    ├── Email/
    │   ├── EmailServiceTest.cs
    │   └── EmailServiceIntegrationTest.cs
    │
    ├── Voucher/
    │   ├── VoucherServiceTest.cs
    │   └── VoucherServiceIntegrationTest.cs
    │
    ├── Project/
    │   └── ProjectServiceTest.cs
    │
    ├── Profile/
    │   └── ProfileServiceTest.cs
    │
    ├── Calendar/
    │   └── CalendarServiceTest.cs
    │
    ├── System/
    │   └── SystemServiceTest.cs
    │
    └── Background/
        └── BackgroundServiceTest.cs
```

## 2. Vai trò của từng folder

### 📚 doc/ - Documentation
**Mục đích**: Chứa tất cả documents giải thích cách viết test

**Các file quan trọng**:
- `README.md` - Điểm bắt đầu, hướng dẫn tổng quan
- `01_Mock_Pattern.md` - Hiểu Mock là gì, khi nào dùng
- `02_Fixture_Pattern.md` - Hiểu Fixture, setup Integration Test
- `03_Helpers_And_Utilities.md` - Các tiện ích viết test
- `UnitTest_vs_IntegrationTest.md` - So sánh 2 loại test
- `Why_xUnit_For_IntegrationTest.md` - Tại sao chọn xUnit

**Khi nào đọc**:
- ✅ Lần đầu viết test → Đọc README
- ✅ Muốn hiểu Mock → Đọc 01_Mock_Pattern
- ✅ Viết Integration Test → Đọc 02_Fixture_Pattern
- ✅ Test bị trùng code → Đọc 03_Helpers_And_Utilities

---

### 🔧 Fixtures/ - Integration Test Setup

**Mục đích**: Setup tài nguyên dùng chung cho Integration Test

#### DatabaseFixture.cs
```csharp
// Setup database 1 lần, dùng cho nhiều test
public class DatabaseFixture : IDisposable
{
    public IServiceProvider ServiceProvider { get; }
    public ApplicationDbContext DbContext { get; }
    
    public DatabaseFixture()
    {
        // 1. Setup In-Memory Database
        // 2. Register services
        // 3. Seed data mẫu
    }
    
    public void Dispose()
    {
        // Cleanup khi xong test
    }
}
```

**Khi nào dùng**:
- ✅ Integration Test với database
- ✅ Test Service với Repository thật
- ✅ Test toàn bộ flow từ Service → Repository → Database

**Cách dùng**:
```csharp
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;
    
    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture;
    }
}
```

---

### 🛠️ Helpers/ - Utilities & Extensions

**Mục đích**: Chứa các tiện ích giúp viết test nhanh hơn

#### TestDataHelper.cs - Tạo test data
```csharp
// Tạo request nhanh
var request = TestDataHelper.CreateAccountRequest();
var account = TestDataHelper.CreateAccount();
```

#### AssertionHelper.cs - Custom assertions
```csharp
// Assert phức tạp với 1 dòng
AssertionHelper.AssertAccount(account, 
    expectedName: "test",
    expectedRoleId: 2
);
```

#### DatabaseHelper.cs - Database utilities
```csharp
// Clear database
await DatabaseHelper.ClearAllTables(dbContext);

// Seed data
await DatabaseHelper.SeedTestData(dbContext);
```

#### MockHelper.cs - Mock setup
```csharp
// Setup mock nhanh
var mockService = MockHelper.SetupAccountService();
```

**Khi nào dùng**:
- ✅ Khi code test bị lặp lại > 3 lần
- ✅ Cần tạo test data nhanh
- ✅ Assertion phức tạp

---

### 🎭 Mocks/ - Mock Objects

**Mục đích**: Chứa mock setup sẵn cho Unit Test

#### Cấu trúc 1 Mock file
```csharp
public class AccountMock
{
    private readonly Mock<IAccountService> _accountService;
    
    public AccountMock()
    {
        _accountService = new Mock<IAccountService>();
    }
    
    // Method setup mock với data mẫu
    public async Task<CreateAccountResponse> CreateAccount()
    {
        var request = new CreateAccountRequest { /* data mẫu */ };
        var response = new CreateAccountResponse();
        
        _accountService
            .Setup(x => x.CreateAccountAsync(request))
            .ReturnsAsync(response);
        
        return await _accountService.Object.CreateAccountAsync(request);
    }
    
    // Các methods khác: UpdateAccount, DeleteAccount, etc.
}
```

**Mapping với Services** (9 services):
```
Services (Production)          →    Mocks (Test)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AccountService.cs              →    AccountMock.cs
RoleService.cs                 →    RoleMock.cs
EmailService.cs                →    EmailMock.cs
VoucherService.cs              →    VoucherMock.cs
ProjectService.cs              →    ProjectMock.cs
ProfileService.cs              →    ProfileMock.cs
CalendarService.cs             →    CalendarMock.cs
SystemService.cs               →    SystemMock.cs
BackgroundService.cs           →    BackgroundMock.cs
```

**Khi nào dùng**:
- ✅ Unit Test (test Controller, test logic riêng lẻ)
- ✅ Không muốn gọi database thật
- ✅ Cần kiểm soát kết quả trả về

---

### 🧪 UnitTests/ - Test Files

**Mục đích**: Chứa tất cả test files

#### Cấu trúc theo Service
```
UnitTests/
  Account/              ← Tất cả test cho Account
    AccountServiceTest.cs
    AccountServiceIntegrationTest.cs
  Role/                 ← Tất cả test cho Role
    RoleServiceTest.cs
    RoleServiceIntegrationTest.cs
```

#### 2 loại test trong mỗi folder

**1. ServiceTest.cs - Unit Test với Mock**
```csharp
public class AccountServiceTest
{
    private readonly Mock<IAccountService> _mockService;
    
    public AccountServiceTest()
    {
        _mockService = new Mock<IAccountService>();
    }
    
    [Fact]
    public async Task CreateAccount_ShouldCallOnce()
    {
        // Arrange - Setup mock
        _mockService
            .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
            .ReturnsAsync(new CreateAccountResponse());
        
        // Act
        await _mockService.Object.CreateAccountAsync(new CreateAccountRequest());
        
        // Assert - Verify được gọi
        _mockService.Verify(
            x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
            Times.Once
        );
    }
}
```

**2. ServiceIntegrationTest.cs - Integration Test với Fixture**
```csharp
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly IAccountService _service;
    private readonly ApplicationDbContext _dbContext;
    
    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _service = fixture.ServiceProvider.GetRequiredService<IAccountService>();
        _dbContext = fixture.DbContext;
    }
    
    [Fact]
    public async Task CreateAccount_ShouldSaveToDatabase()
    {
        // Arrange
        var request = TestDataHelper.CreateAccountRequest("testuser");
        
        // Act - Gọi service THẬT
        await _service.CreateAccountAsync(request);
        
        // Assert - Verify trong DB THẬT
        var account = await _dbContext.Accounts
            .FirstOrDefaultAsync(a => a.AccountName == "testuser");
        
        Assert.NotNull(account);
    }
}
```

## 3. Workflow viết test

### Bước 1: Quyết định loại test

```
Cần test gì?
│
├─ Test logic đơn giản, verify method được gọi?
│  └─ → Unit Test (dùng Mock)
│     └─ File: ServiceTest.cs
│
└─ Test logic phức tạp, database, toàn bộ flow?
   └─ → Integration Test (dùng Fixture)
      └─ File: ServiceIntegrationTest.cs
```

### Bước 2: Unit Test Workflow

```
1. Tạo file: UnitTests/Account/AccountServiceTest.cs

2. Setup Mock
   └─ Dùng MockHelper hoặc tạo Mock mới

3. Viết test
   ├─ Arrange: Setup mock, tạo data với TestDataHelper
   ├─ Act: Gọi method cần test
   └─ Assert: Verify mock được gọi đúng

4. Chạy test
   └─ dotnet test --filter "FullyQualifiedName~AccountServiceTest"
```

**Ví dụ code**:
```csharp
// 1. Create file
public class AccountServiceTest
{
    [Fact]
    public async Task CreateAccount_Test()
    {
        // 2. Setup mock
        var mockService = MockHelper.SetupAccountService();
        
        // 3. Test
        // Arrange
        var request = TestDataHelper.CreateAccountRequest();
        
        // Act
        var result = await mockService.Object.CreateAccountAsync(request);
        
        // Assert
        Assert.NotNull(result);
        mockService.Verify(
            x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
            Times.Once
        );
    }
}
```

### Bước 3: Integration Test Workflow

```
1. Tạo file: UnitTests/Account/AccountServiceIntegrationTest.cs

2. Dùng DatabaseFixture
   └─ : IClassFixture<DatabaseFixture>

3. Viết test
   ├─ Arrange: Tạo data với TestDataHelper
   ├─ Act: Gọi service THẬT (không mock)
   └─ Assert: Verify trong database THẬT

4. Chạy test
   └─ dotnet test --filter "FullyQualifiedName~IntegrationTest"
```

**Ví dụ code**:
```csharp
// 1. Create file với Fixture
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly IAccountService _service;
    private readonly ApplicationDbContext _dbContext;
    
    // 2. Constructor inject fixture
    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _service = fixture.ServiceProvider.GetRequiredService<IAccountService>();
        _dbContext = fixture.DbContext;
    }
    
    [Fact]
    public async Task CreateAccount_Test()
    {
        // 3. Test
        // Arrange
        var request = TestDataHelper.CreateAccountRequest();
        
        // Act - Service THẬT
        await _service.CreateAccountAsync(request);
        
        // Assert - Database THẬT
        var account = await _dbContext.Accounts
            .FirstOrDefaultAsync(a => a.AccountName == request.AccountNameCreated);
        
        AssertionHelper.AssertAccount(account, 
            expectedName: request.AccountNameCreated
        );
    }
}
```

## 4. Naming Conventions

### File names
```
✅ Good:
- AccountServiceTest.cs              (Unit Test)
- AccountServiceIntegrationTest.cs   (Integration Test)
- AccountMock.cs                     (Mock)
- DatabaseFixture.cs                 (Fixture)
- TestDataHelper.cs                  (Helper)

❌ Bad:
- AccountTest.cs                     (không rõ test gì)
- Test1.cs                           (không descriptive)
- AccountServiceTests.cs             (không dùng số nhiều)
```

### Test method names
```
Pattern: MethodName_Scenario_ExpectedResult

✅ Good:
- CreateAccount_WithValidData_ShouldReturnSuccess()
- CreateAccount_WithDuplicateName_ShouldThrowException()
- UpdateAccount_WithNonExistentId_ShouldReturnNotFound()

❌ Bad:
- Test1()
- CreateAccountTest()
- TestCreateAccount()
```

### Variable names
```
✅ Good:
var mockService = new Mock<IAccountService>();
var request = TestDataHelper.CreateAccountRequest();
var expectedResult = new CreateAccountResponse();

❌ Bad:
var m = new Mock<IAccountService>();
var req = new CreateAccountRequest();
var result1 = new CreateAccountResponse();
```

## 5. Best Practices Tổng hợp

### ✅ DO: Tổ chức test theo service
```
UnitTests/
  Account/
    AccountServiceTest.cs
    AccountServiceIntegrationTest.cs
  Role/
    RoleServiceTest.cs
    RoleServiceIntegrationTest.cs
```

### ✅ DO: Dùng Helpers cho code lặp
```csharp
// ✅ Dùng helper
var request = TestDataHelper.CreateAccountRequest();

// ❌ Tạo thủ công mỗi lần
var request = new CreateAccountRequest 
{ 
    AccountId = 1, 
    /* 10 lines more... */ 
};
```

### ✅ DO: Mỗi test chỉ test 1 điều
```csharp
// ✅ Good - Test 1 điều
[Fact]
public void CreateAccount_WithValidData_ShouldSucceed() { }

[Fact]
public void CreateAccount_WithInvalidData_ShouldFail() { }

// ❌ Bad - Test nhiều thứ
[Fact]
public void CreateAccount_AllScenarios() 
{
    // Test success
    // Test error
    // Test edge cases
    // → Khó debug khi fail
}
```

### ✅ DO: Dùng Arrange-Act-Assert pattern
```csharp
[Fact]
public async Task CreateAccount_Test()
{
    // Arrange - Setup
    var request = TestDataHelper.CreateAccountRequest();
    
    // Act - Thực hiện
    var result = await _service.CreateAccountAsync(request);
    
    // Assert - Kiểm tra
    Assert.NotNull(result);
}
```

### ❌ DON'T: Test private methods
```csharp
// ❌ Không test private methods trực tiếp
[Fact]
public void TestPrivateMethod() 
{
    // Using reflection to test private method
}

// ✅ Test thông qua public methods
[Fact]
public void PublicMethod_CallsPrivateMethod() { }
```

## 6. Commands thường dùng

### Chạy tất cả tests
```bash
dotnet test
```

### Chạy tests của 1 service
```bash
dotnet test --filter "FullyQualifiedName~AccountServiceTest"
```

### Chạy chỉ Unit Tests
```bash
dotnet test --filter "FullyQualifiedName~Test&FullyQualifiedName!~Integration"
```

### Chạy chỉ Integration Tests
```bash
dotnet test --filter "FullyQualifiedName~IntegrationTest"
```

### Chạy với code coverage
```bash
dotnet test --collect:"XPlat Code Coverage"
```

### Chạy test cụ thể
```bash
dotnet test --filter "FullyQualifiedName~CreateAccount_WithValidData"
```

## 7. Metrics & Goals

### Test Coverage Goals
```
📊 Target Coverage:
- Services: 80%+
- Controllers: 70%+
- Repositories: 60%+
- Overall: 75%+
```

### Test Distribution
```
📊 Recommended Ratio:
- Unit Tests: 70%        (nhanh, test logic đơn giản)
- Integration Tests: 25% (chậm, test flow quan trọng)
- E2E Tests: 5%          (rất chậm, test critical paths)
```

## 8. Tổng kết

### Cấu trúc hoàn chỉnh
```
📦 OutcomeManagementServiceTest
├── 📚 doc/          → Documents & guides
├── 🔧 Fixtures/     → Integration test setup
├── 🛠️ Helpers/      → Utilities & extensions
├── 🎭 Mocks/        → Mock objects
└── 🧪 UnitTests/    → Test files
    ├── Account/     → 2 files per service
    ├── Role/        → (Unit + Integration)
    └── ...          → 9 services total
```

### Workflow tóm tắt
1. **Quyết định**: Unit Test hay Integration Test?
2. **Setup**: Dùng Mock hay Fixture?
3. **Data**: Dùng TestDataHelper
4. **Assert**: Dùng AssertionHelper
5. **Chạy**: `dotnet test`

### Resources
- 📖 Đọc docs trong `doc/` folder
- 🔍 Xem examples trong `UnitTests/Account/`
- 💡 Tham khảo Helpers khi viết test
- 🎯 Follow best practices

---

**Bắt đầu**: Đọc `doc/README.md` để bắt đầu viết test!

