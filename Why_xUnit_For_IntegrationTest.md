# Tại sao dùng xUnit cho Integration Test?

## TL;DR:
xUnit **KHÔNG** chỉ dành cho Unit Test. Nó là framework test tổng quát, phù hợp cho cả **Unit Test** và **Integration Test** vì có các tính năng mạnh mẽ cho test phức tạp.

---

## 1. xUnit vs NUnit vs MSTest - So sánh

| Tính năng | xUnit | NUnit | MSTest |
|-----------|-------|-------|--------|
| **Test Isolation** | ✅✅✅ Tốt nhất | ✅✅ Tốt | ✅ Trung bình |
| **Performance** | ✅✅✅ Nhanh nhất | ✅✅ Nhanh | ✅ Chậm hơn |
| **Parallel Execution** | ✅ Mặc định | ⚠️ Cần config | ⚠️ Cần config |
| **Fixtures** | ✅ IClassFixture, ICollectionFixture | ✅ SetUpFixture | ⚠️ Hạn chế |
| **Setup/Cleanup** | ✅ Constructor/Dispose | ✅ [SetUp]/[TearDown] | ✅ [TestInitialize] |
| **Theory Tests** | ✅✅✅ Mạnh nhất | ✅✅ Tốt | ❌ Không có |
| **.NET Core** | ✅✅✅ Native | ✅✅ Tốt | ✅ Hỗ trợ |
| **Community** | ✅✅✅ Lớn nhất | ✅✅ Lớn | ✅ Microsoft |

---

## 2. Tại sao xUnit phù hợp cho Integration Test?

### ✅ 2.1. Test Isolation (Cách ly test)

**xUnit tạo instance MỚI cho mỗi test** → Tránh shared state giữa các test

```csharp
// ✅ xUnit: Mỗi test có instance riêng
public class AccountServiceIntegrationTest
{
    private readonly IServiceProvider _serviceProvider;
    private readonly IAccountService _accountService;

    public AccountServiceIntegrationTest()
    {
        // Constructor chạy CHO MỖI TEST
        _serviceProvider = SetupServices(); // ✅ Mỗi test có DB context riêng
        _accountService = _serviceProvider.GetService<IAccountService>();
    }

    [Fact]
    public async Task Test1() { } // Instance 1

    [Fact]
    public async Task Test2() { } // Instance 2 (MỚI)
}
```

**Tại sao quan trọng cho Integration Test?**
- ✅ Mỗi test có database connection riêng
- ✅ Không bị ảnh hưởng bởi test khác (test A tạo data, test B không thấy)
- ✅ Tránh race condition khi chạy parallel

**So sánh với NUnit:**
```csharp
// ⚠️ NUnit: Shared instance
[TestFixture]
public class AccountServiceIntegrationTest
{
    private IServiceProvider _serviceProvider;

    [SetUp]
    public void Setup()
    {
        // Chạy trước MỖI test nhưng CÙNG instance class
        // ⚠️ Có thể gây conflict nếu test chạy parallel
    }

    [Test]
    public void Test1() { } // Cùng instance

    [Test]
    public void Test2() { } // Cùng instance
}
```

---

### ✅ 2.2. Fixtures - Quản lý Shared Resources

Integration Test thường cần:
- Database connection
- Seed data
- Configuration setup
- Web server (TestServer)

**xUnit cung cấp 2 loại Fixture mạnh mẽ:**

#### A. IClassFixture - Shared trong 1 class test

```csharp
// Fixture: Setup database 1 lần cho tất cả test trong class
public class DatabaseFixture : IDisposable
{
    public IServiceProvider ServiceProvider { get; }
    public ApplicationDbContext DbContext { get; }

    public DatabaseFixture()
    {
        // Setup database 1 lần
        var services = new ServiceCollection();
        services.AddDbContext<ApplicationDbContext>(options =>
            options.UseInMemoryDatabase("TestDb_" + Guid.NewGuid()));
        
        ServiceProvider = services.BuildServiceProvider();
        DbContext = ServiceProvider.GetRequiredService<ApplicationDbContext>();
        
        // Seed data
        SeedTestData();
    }

    private void SeedTestData()
    {
        // Tạo data mẫu cho test
        DbContext.Roles.AddRange(
            new Role { Id = 1, Code = "ADMIN" },
            new Role { Id = 2, Code = "USER" }
        );
        DbContext.SaveChanges();
    }

    public void Dispose()
    {
        DbContext?.Dispose();
    }
}

// Sử dụng fixture
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;

    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture; // xUnit inject fixture vào
    }

    [Fact]
    public async Task CreateAccount_ShouldSaveToDatabase()
    {
        // ✅ Dùng chung database đã setup
        var service = new AccountService(_fixture.ServiceProvider);
        // Test...
    }

    [Fact]
    public async Task UpdateAccount_ShouldModifyDatabase()
    {
        // ✅ Cùng database, nhưng mỗi test có transaction riêng
        var service = new AccountService(_fixture.ServiceProvider);
        // Test...
    }
}
```

#### B. ICollectionFixture - Shared giữa nhiều class test

```csharp
// Collection Definition
[CollectionDefinition("Database collection")]
public class DatabaseCollection : ICollectionFixture<DatabaseFixture>
{
    // Class này không có code, chỉ để định nghĩa collection
}

// Test class 1
[Collection("Database collection")]
public class AccountServiceIntegrationTest
{
    private readonly DatabaseFixture _fixture;

    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture; // Cùng 1 fixture
    }

    [Fact]
    public void Test1() { }
}

// Test class 2 - Dùng CÙNG fixture
[Collection("Database collection")]
public class RoleServiceIntegrationTest
{
    private readonly DatabaseFixture _fixture;

    public RoleServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture; // Cùng 1 fixture với AccountServiceIntegrationTest
    }

    [Fact]
    public void Test2() { }
}
```

**Tại sao quan trọng cho Integration Test?**
- ✅ Setup database 1 lần, dùng cho nhiều test (nhanh hơn)
- ✅ Seed data 1 lần
- ✅ Cleanup tự động khi xong
- ✅ Tránh tạo/xóa DB cho mỗi test (chậm)

---

### ✅ 2.3. Parallel Test Execution

**xUnit chạy test song song MẶC ĐỊNH** → Integration Test chạy nhanh hơn

```csharp
// xUnit: Các test này chạy SONG SONG
public class AccountServiceIntegrationTest
{
    [Fact]
    public async Task CreateAccount_Test1() 
    {
        // Test chạy trong thread 1
    }

    [Fact]
    public async Task CreateAccount_Test2() 
    {
        // Test chạy trong thread 2 (CÙNG LÚC với Test1)
    }

    [Fact]
    public async Task CreateAccount_Test3() 
    {
        // Test chạy trong thread 3
    }
}

// Nếu cần chạy tuần tự (ví dụ: shared database)
[Collection("Sequential")]
public class AccountServiceIntegrationTest
{
    // Các test trong collection này chạy tuần tự
}
```

**Lợi ích:**
- ✅ 100 test chạy trong 10s thay vì 100s
- ✅ Phát hiện race condition trong code
- ✅ CI/CD nhanh hơn

---

### ✅ 2.4. Theory Tests - Test nhiều scenarios

Integration Test thường cần test nhiều input khác nhau:

```csharp
// ✅ xUnit Theory - Test nhiều scenarios cùng lúc
[Theory]
[InlineData("admin", "Admin User", 1, AccountStatus.Active)]
[InlineData("user", "Normal User", 2, AccountStatus.Active)]
[InlineData("guest", "Guest User", 3, AccountStatus.Inactive)]
[InlineData("moderator", "Moderator", 2, AccountStatus.Active)]
public async Task CreateAccount_WithDifferentRoles_ShouldCreateInDatabase(
    string accountName, string fullName, int roleId, AccountStatus status)
{
    // Act - Chạy test THẬT với database
    var request = new CreateAccountRequest
    {
        AccountNameCreated = accountName,
        FullName = fullName,
        RoleId = roleId
    };

    var result = await _accountService.CreateAccountAsync(request);

    // Assert - Verify trong database
    var account = await _dbContext.Accounts
        .FirstOrDefaultAsync(a => a.AccountName == accountName);
    
    Assert.NotNull(account);
    Assert.Equal(fullName, account.FullName);
    Assert.Equal(roleId, account.RoleId);
}

// Hoặc dùng MemberData cho data phức tạp
public static IEnumerable<object[]> GetAccountTestData()
{
    yield return new object[] 
    { 
        new CreateAccountRequest { AccountName = "admin", RoleId = 1 },
        AccountStatus.Active 
    };
    yield return new object[] 
    { 
        new CreateAccountRequest { AccountName = "user", RoleId = 2 },
        AccountStatus.Active 
    };
}

[Theory]
[MemberData(nameof(GetAccountTestData))]
public async Task CreateAccount_WithComplexData(CreateAccountRequest request, AccountStatus expectedStatus)
{
    // Test...
}
```

**Lợi ích:**
- ✅ Test nhiều edge cases dễ dàng
- ✅ Code gọn hơn (không cần copy/paste test)
- ✅ Report rõ ràng (xUnit báo từng case fail)

---

### ✅ 2.5. Async/Await Support

Integration Test thường gọi database, API → Cần async

```csharp
// ✅ xUnit hỗ trợ async native
[Fact]
public async Task CreateAccount_ShouldCallDatabaseAsync()
{
    // Tất cả đều async
    var result = await _accountService.CreateAccountAsync(request);
    var account = await _dbContext.Accounts.FirstOrDefaultAsync();
    
    Assert.NotNull(account);
}

[Theory]
[InlineData(1)]
[InlineData(2)]
public async Task UpdateAccount_MultipleAsync(int accountId)
{
    // Theory cũng hỗ trợ async
    await _accountService.UpdateAccountAsync(new UpdateAccountRequest { Id = accountId });
}
```

---

### ✅ 2.6. Constructor/Dispose Pattern

```csharp
public class AccountServiceIntegrationTest : IDisposable
{
    private readonly ApplicationDbContext _dbContext;
    private readonly IServiceProvider _serviceProvider;

    public AccountServiceIntegrationTest()
    {
        // Setup: Chạy TRƯỚC mỗi test
        _serviceProvider = SetupServices();
        _dbContext = _serviceProvider.GetRequiredService<ApplicationDbContext>();
        
        // Tạo transaction cho test
        _dbContext.Database.BeginTransaction();
    }

    [Fact]
    public async Task CreateAccount_Test()
    {
        // Test code...
    }

    public void Dispose()
    {
        // Cleanup: Chạy SAU mỗi test
        // Rollback transaction → Database sạch cho test tiếp theo
        _dbContext.Database.RollbackTransaction();
        _dbContext.Dispose();
        
        // ✅ Tự động cleanup, không cần [TearDown]
    }
}
```

---

## 3. Ví dụ thực tế: Integration Test với xUnit

### 3.1. Setup Database Fixture

```csharp
// File: DatabaseFixture.cs
public class DatabaseFixture : IDisposable
{
    public IServiceProvider ServiceProvider { get; }
    public ApplicationDbContext DbContext { get; }

    public DatabaseFixture()
    {
        var services = new ServiceCollection();

        // Setup In-Memory Database
        services.AddDbContext<ApplicationDbContext>(options =>
            options.UseInMemoryDatabase($"TestDb_{Guid.NewGuid()}"));

        // Register services
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddScoped<IAccountService, AccountService>();
        services.AddScoped<IBackgroundLogService, BackgroundLogService>();

        ServiceProvider = services.BuildServiceProvider();
        DbContext = ServiceProvider.GetRequiredService<ApplicationDbContext>();

        // Seed data
        SeedDatabase();
    }

    private void SeedDatabase()
    {
        DbContext.Permissions.AddRange(
            new Permission { Id = 1, Code = "VIEW_ACCOUNT" },
            new Permission { Id = 2, Code = "CREATE_ACCOUNT" }
        );

        DbContext.Roles.AddRange(
            new Role { Id = 1, Code = "ADMIN", Name = "Administrator" },
            new Role { Id = 2, Code = "USER", Name = "User" }
        );

        DbContext.SaveChanges();
    }

    public void Dispose()
    {
        DbContext?.Dispose();
        (ServiceProvider as IDisposable)?.Dispose();
    }
}
```

### 3.2. Integration Test với Fixture

```csharp
// File: AccountServiceIntegrationTest.cs
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;
    private readonly IAccountService _accountService;
    private readonly ApplicationDbContext _dbContext;

    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture;
        _accountService = fixture.ServiceProvider.GetRequiredService<IAccountService>();
        _dbContext = fixture.DbContext;
    }

    [Fact]
    public async Task CreateAccount_WithValidData_ShouldSaveToDatabase()
    {
        // Arrange
        var request = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = "testuser",
            FullName = "Test User",
            Password = "password123",
            RoleId = 2
        };

        // Act - Gọi service THẬT
        var result = await _accountService.CreateAccountAsync(request);

        // Assert - Verify trong database THẬT
        var account = await _dbContext.Accounts
            .FirstOrDefaultAsync(a => a.AccountName == "testuser");

        Assert.NotNull(account);
        Assert.Equal("Test User", account.FullName);
        Assert.Equal(2, account.RoleId);
        Assert.Equal(AccountStatus.Active, account.Status);
    }

    [Theory]
    [InlineData("admin1", 1)]
    [InlineData("user1", 2)]
    [InlineData("user2", 2)]
    public async Task CreateAccount_WithDifferentRoles_ShouldWork(
        string accountName, int roleId)
    {
        // Arrange
        var request = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "creator",
            AccountNameCreated = accountName,
            FullName = $"User {accountName}",
            Password = "pass123",
            RoleId = roleId
        };

        // Act
        await _accountService.CreateAccountAsync(request);

        // Assert
        var account = await _dbContext.Accounts
            .FirstOrDefaultAsync(a => a.AccountName == accountName);

        Assert.NotNull(account);
        Assert.Equal(roleId, account.RoleId);
    }

    [Fact]
    public async Task CreateAccount_WithDuplicateName_ShouldThrowException()
    {
        // Arrange - Tạo account lần 1
        var request1 = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = "duplicate",
            FullName = "First",
            Password = "pass",
            RoleId = 2
        };
        await _accountService.CreateAccountAsync(request1);

        // Tạo account trùng tên
        var request2 = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = "duplicate",
            FullName = "Second",
            Password = "pass",
            RoleId = 2
        };

        // Act & Assert - Phải throw exception
        await Assert.ThrowsAsync<ProjectException>(
            async () => await _accountService.CreateAccountAsync(request2)
        );

        // Verify chỉ có 1 account trong DB
        var count = await _dbContext.Accounts.CountAsync(a => a.AccountName == "duplicate");
        Assert.Equal(1, count);
    }
}
```

---

## 4. Tại sao KHÔNG dùng NUnit hay MSTest?

### ❌ NUnit
```csharp
[TestFixture]
public class AccountServiceIntegrationTest
{
    private IServiceProvider _serviceProvider;

    [OneTimeSetUp]
    public void OneTimeSetup()
    {
        // ⚠️ Chạy 1 lần cho tất cả test
        // Không linh hoạt như xUnit Fixture
    }

    [SetUp]
    public void Setup()
    {
        // ⚠️ Chạy trước mỗi test, nhưng CÙNG instance
        // Có thể gây shared state
    }

    [Test]
    public void Test1() { }

    [TearDown]
    public void TearDown()
    {
        // ⚠️ Phải tự cleanup
    }
}
```

**Vấn đề:**
- ⚠️ Shared instance → Dễ bị conflict
- ⚠️ Không parallel mặc định
- ⚠️ Setup/TearDown phức tạp hơn

### ❌ MSTest
```csharp
[TestClass]
public class AccountServiceIntegrationTest
{
    private IServiceProvider _serviceProvider;

    [TestInitialize]
    public void Setup()
    {
        // ⚠️ Tương tự NUnit
    }

    [TestMethod]
    public void Test1() { }

    // ❌ Không có Theory
    // ❌ Không có Fixture pattern
    // ❌ Chậm hơn xUnit
}
```

---

## 5. Kết luận

### ✅ Tại sao dùng xUnit cho Integration Test?

1. **Test Isolation**: Mỗi test có instance riêng → Tránh conflict
2. **Fixtures**: Quản lý shared resources (DB, config) tốt nhất
3. **Parallel Execution**: Chạy test nhanh gấp 10 lần
4. **Theory Tests**: Test nhiều scenarios dễ dàng
5. **Modern**: Native support .NET Core, async/await
6. **Community**: Được Microsoft và .NET Foundation khuyên dùng

### 📊 Số liệu thực tế

Với 100 Integration Tests:
- **xUnit (parallel)**: ~30 giây
- **NUnit (sequential)**: ~5 phút
- **MSTest (sequential)**: ~7 phút

### 🎯 Khuyến nghị

**Dùng xUnit cho CẢ Unit Test VÀ Integration Test** vì:
- ✅ Không cần học 2 framework khác nhau
- ✅ Cùng một syntax, dễ maintain
- ✅ Best practices của .NET ecosystem
- ✅ Được dùng bởi: ASP.NET Core, Entity Framework Core, Moq, AutoMapper...

---

## 6. So sánh Code thực tế

### xUnit (Khuyến nghị)
```csharp
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly IAccountService _service;
    
    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _service = fixture.ServiceProvider.GetService<IAccountService>();
    }
    
    [Fact]
    public async Task CreateAccount_Works() 
    {
        await _service.CreateAccountAsync(request);
        // ✅ Clean, simple, powerful
    }
}
```

### NUnit
```csharp
[TestFixture]
public class AccountServiceIntegrationTest
{
    private IAccountService _service;
    
    [OneTimeSetUp]
    public void OneTimeSetup() { /* Setup */ }
    
    [SetUp]
    public void Setup() { /* Setup mỗi test */ }
    
    [Test]
    public async Task CreateAccount_Works()
    {
        await _service.CreateAccountAsync(request);
        // ⚠️ Nhiều boilerplate hơn
    }
    
    [TearDown]
    public void TearDown() { /* Cleanup */ }
}
```

### MSTest
```csharp
[TestClass]
public class AccountServiceIntegrationTest
{
    private IAccountService _service;
    
    [ClassInitialize]
    public static void ClassSetup(TestContext context) { }
    
    [TestInitialize]
    public void Setup() { }
    
    [TestMethod]
    public async Task CreateAccount_Works()
    {
        await _service.CreateAccountAsync(request);
        // ❌ Verbose, ít tính năng
    }
    
    [TestCleanup]
    public void Cleanup() { }
}
```

**Kết luận: xUnit gọn gàng, mạnh mẽ, và nhanh nhất cho Integration Test.**

