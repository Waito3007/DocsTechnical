# Fixture Pattern - Giải thích chi tiết

## 1. Fixture là gì?

**Fixture** là một đối tượng chứa **shared resources** (tài nguyên dùng chung) cho nhiều test, bao gồm:
- Database connection
- Seed data (dữ liệu mẫu)
- Configuration
- Service setup
- Test server

**Mục đích**: Setup 1 lần, dùng cho nhiều test → Tiết kiệm thời gian

## 2. Tại sao cần Fixture?

### ❌ Không dùng Fixture - Mỗi test setup lại
```csharp
public class AccountServiceIntegrationTest
{
    [Fact]
    public async Task CreateAccount_Test1()
    {
        // Setup database
        var dbContext = SetupDatabase();
        SeedData(dbContext);
        var service = new AccountService(dbContext);
        
        // Test...
        
        // Cleanup
        dbContext.Dispose();
    }
    
    [Fact]
    public async Task CreateAccount_Test2()
    {
        // ❌ Setup lại từ đầu (chậm!)
        var dbContext = SetupDatabase();
        SeedData(dbContext);
        var service = new AccountService(dbContext);
        
        // Test...
        
        dbContext.Dispose();
    }
    
    // ❌ Với 100 tests → Setup 100 lần!
}
```

### ✅ Dùng Fixture - Setup 1 lần
```csharp
// Fixture: Setup 1 lần
public class DatabaseFixture : IDisposable
{
    public ApplicationDbContext DbContext { get; }
    
    public DatabaseFixture()
    {
        // Setup database 1 LẦN duy nhất
        DbContext = SetupDatabase();
        SeedData(DbContext);
    }
    
    public void Dispose()
    {
        DbContext?.Dispose();
    }
}

// Test: Dùng chung fixture
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;
    
    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture; // xUnit inject fixture vào
    }
    
    [Fact]
    public async Task CreateAccount_Test1()
    {
        // ✅ Dùng database đã setup
        var service = new AccountService(_fixture.DbContext);
        // Test...
    }
    
    [Fact]
    public async Task CreateAccount_Test2()
    {
        // ✅ Dùng chung database, không setup lại
        var service = new AccountService(_fixture.DbContext);
        // Test...
    }
    
    // ✅ 100 tests → Setup chỉ 1 lần!
}
```

## 3. Folder Fixtures trong Project

### Cấu trúc folder
```
OutcomeManagementServiceTest/
  Fixtures/
    DatabaseFixture.cs       ← Setup database và seed data
    WebApplicationFixture.cs ← Setup test server
    ConfigurationFixture.cs  ← Setup configuration
```

### Mục đích của folder Fixtures
1. **Shared setup**: Setup tài nguyên 1 lần cho nhiều test
2. **Performance**: Test chạy nhanh hơn (không setup lại)
3. **Consistency**: Tất cả test dùng cùng data mẫu
4. **Cleanup tự động**: Dispose khi xong tất cả test

## 4. Chi tiết DatabaseFixture.cs

### Code đầy đủ với giải thích
```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Models;
using Models.Databases;
using OutcomeManagementService.ExtensionService;
using OutcomeManagementService.ExtensionService.Interfaces;
using Services;
using IServices;
using System;

namespace OutcomeManagementServiceTest.Fixtures;

/// <summary>
/// DatabaseFixture - Setup database và services 1 lần cho tất cả test
/// Implement IDisposable để tự động cleanup
/// </summary>
public class DatabaseFixture : IDisposable
{
    // Properties để test classes truy cập
    public IServiceProvider ServiceProvider { get; }
    public ApplicationDbContext DbContext { get; }

    /// <summary>
    /// Constructor - Chạy 1 LẦN khi bắt đầu test class
    /// </summary>
    public DatabaseFixture()
    {
        Console.WriteLine("🔧 DatabaseFixture: Setup starting...");
        
        var services = new ServiceCollection();

        // 1. Setup In-Memory Database
        // Mỗi fixture có database riêng với tên unique
        var dbName = $"IntegrationTestDb_{Guid.NewGuid()}";
        services.AddDbContext<ApplicationDbContext>(options =>
            options.UseInMemoryDatabase(dbName));
        
        Console.WriteLine($"📦 Created In-Memory Database: {dbName}");

        // 2. Register tất cả services (giống Program.cs)
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        services.AddScoped<IAccountService, AccountService>();
        services.AddScoped<IRoleService, RoleService>();
        services.AddScoped<IEmailService, EmailService>();
        // ... các services khác

        // 3. Build ServiceProvider
        ServiceProvider = services.BuildServiceProvider();
        
        // 4. Get DbContext
        DbContext = ServiceProvider.GetRequiredService<ApplicationDbContext>();

        // 5. Seed data mẫu
        SeedDatabase();
        
        Console.WriteLine("✅ DatabaseFixture: Setup completed");
    }

    /// <summary>
    /// Seed data mẫu - Chạy 1 lần khi setup
    /// Tạo data chuẩn cho tất cả test
    /// </summary>
    private void SeedDatabase()
    {
        Console.WriteLine("🌱 Seeding database...");
        
        // 1. Seed Permissions
        DbContext.Permissions.AddRange(
            new Permission 
            { 
                Id = (int)PermissionCode.ViewAccount, 
                Code = PermissionCode.ViewAccount.ToString(),
                Description = "Xem danh sách tài khoản" 
            },
            new Permission 
            { 
                Id = (int)PermissionCode.CreateAccount, 
                Code = PermissionCode.CreateAccount.ToString(),
                Description = "Tạo tài khoản mới" 
            },
            new Permission 
            { 
                Id = (int)PermissionCode.UpdateAccount, 
                Code = PermissionCode.UpdateAccount.ToString(),
                Description = "Cập nhật tài khoản" 
            },
            new Permission 
            { 
                Id = (int)PermissionCode.DeleteAccount, 
                Code = PermissionCode.DeleteAccount.ToString(),
                Description = "Xóa tài khoản" 
            }
        );

        // 2. Seed Roles
        var adminRole = new Role
        {
            Id = 1,
            Code = "ADMIN",
            Name = "Administrator",
            Status = RoleStatus.Active,
            CreatedDate = DateTime.Now,
            CreatedBy = 0
        };

        var userRole = new Role
        {
            Id = 2,
            Code = "USER",
            Name = "User",
            Status = RoleStatus.Active,
            CreatedDate = DateTime.Now,
            CreatedBy = 0
        };

        DbContext.Roles.AddRange(adminRole, userRole);

        // 3. Seed RolePermissions
        DbContext.RolePermissions.AddRange(
            // Admin có tất cả quyền
            new RolePermission { RoleId = 1, PermissionId = (int)PermissionCode.ViewAccount },
            new RolePermission { RoleId = 1, PermissionId = (int)PermissionCode.CreateAccount },
            new RolePermission { RoleId = 1, PermissionId = (int)PermissionCode.UpdateAccount },
            new RolePermission { RoleId = 1, PermissionId = (int)PermissionCode.DeleteAccount },
            
            // User chỉ có quyền xem
            new RolePermission { RoleId = 2, PermissionId = (int)PermissionCode.ViewAccount }
        );

        // 4. Seed 1 account admin để test
        DbContext.Accounts.Add(new Account
        {
            Id = 1,
            AccountName = "admin",
            FullName = "System Administrator",
            Password = "admin123", // Trong thực tế nên hash
            RoleId = 1,
            Status = AccountStatus.Active,
            CreatedDate = DateTime.Now,
            CreatedBy = 0,
            CreatedName = "System"
        });

        // 5. Save changes
        DbContext.SaveChanges();
        
        Console.WriteLine("✅ Database seeded successfully");
    }

    /// <summary>
    /// Dispose - Chạy khi XỨC tất cả test trong class
    /// Tự động cleanup
    /// </summary>
    public void Dispose()
    {
        Console.WriteLine("🧹 DatabaseFixture: Cleaning up...");
        
        DbContext?.Dispose();
        (ServiceProvider as IDisposable)?.Dispose();
        
        Console.WriteLine("✅ DatabaseFixture: Cleanup completed");
    }
}
```

## 5. Các loại Fixture trong xUnit

### 5.1. IClassFixture - Shared trong 1 class test

**Lifecycle**: 
- Constructor chạy 1 lần khi BẮT ĐẦU test class
- Dispose chạy 1 lần khi KẾT THÚC test class
- Mỗi test vẫn có instance test class riêng (isolated)

```csharp
// Fixture class
public class DatabaseFixture : IDisposable
{
    public ApplicationDbContext DbContext { get; }
    
    public DatabaseFixture()
    {
        Console.WriteLine("Setup: Chạy 1 lần");
        DbContext = new ApplicationDbContext();
    }
    
    public void Dispose()
    {
        Console.WriteLine("Cleanup: Chạy 1 lần");
        DbContext?.Dispose();
    }
}

// Test class sử dụng fixture
public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;
    
    // xUnit tự động inject fixture vào constructor
    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture;
        Console.WriteLine("Test constructor: Chạy cho MỖI test");
    }
    
    [Fact]
    public void Test1()
    {
        Console.WriteLine("Test1 running");
        // Dùng _fixture.DbContext
    }
    
    [Fact]
    public void Test2()
    {
        Console.WriteLine("Test2 running");
        // Dùng cùng _fixture.DbContext
    }
}

// Output:
// Setup: Chạy 1 lần
// Test constructor: Chạy cho MỖI test
// Test1 running
// Test constructor: Chạy cho MỖI test
// Test2 running
// Cleanup: Chạy 1 lần
```

### 5.2. ICollectionFixture - Shared giữa nhiều class test

**Lifecycle**:
- Constructor chạy 1 lần cho TOÀN BỘ collection
- Dispose chạy 1 lần khi KẾT THÚC collection
- Nhiều test class dùng CHUNG 1 fixture instance

```csharp
// 1. Định nghĩa Collection
[CollectionDefinition("Database collection")]
public class DatabaseCollection : ICollectionFixture<DatabaseFixture>
{
    // Class này không có code, chỉ để định nghĩa collection
}

// 2. Test class 1 - Thuộc collection
[Collection("Database collection")]
public class AccountServiceIntegrationTest
{
    private readonly DatabaseFixture _fixture;
    
    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture;
    }
    
    [Fact]
    public void AccountTest1() { }
    
    [Fact]
    public void AccountTest2() { }
}

// 3. Test class 2 - Thuộc CÙNG collection
[Collection("Database collection")]
public class RoleServiceIntegrationTest
{
    private readonly DatabaseFixture _fixture;
    
    public RoleServiceIntegrationTest(DatabaseFixture fixture)
    {
        _fixture = fixture; // CÙNG instance với AccountServiceIntegrationTest
    }
    
    [Fact]
    public void RoleTest1() { }
}

// Output:
// Setup: Chạy 1 lần cho cả 2 classes
// AccountTest1, AccountTest2, RoleTest1 chạy
// Cleanup: Chạy 1 lần sau khi tất cả test xong
```

### 5.3. So sánh IClassFixture vs ICollectionFixture

| Tiêu chí | IClassFixture | ICollectionFixture |
|----------|---------------|-------------------|
| **Scope** | 1 test class | Nhiều test classes |
| **Setup** | 1 lần/class | 1 lần/collection |
| **Performance** | Nhanh hơn | Nhanh nhất |
| **Isolation** | Tốt | Trung bình |
| **Use case** | Test 1 service | Test nhiều services liên quan |

## 6. Sử dụng DatabaseFixture trong Integration Test

### Ví dụ đầy đủ
```csharp
using IServices;
using Microsoft.Extensions.DependencyInjection;
using Models;
using Models.Databases;
using Models.Types;
using OutcomeManagementService.ExtensionService.Interfaces;
using OutcomeManagementServiceTest.Fixtures;
using Xunit;

namespace OutcomeManagementServiceTest.UnitTests.Account;

public class AccountServiceIntegrationTest : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;
    private readonly IAccountService _accountService;
    private readonly IUnitOfWork _unitOfWork;
    private readonly ApplicationDbContext _dbContext;

    public AccountServiceIntegrationTest(DatabaseFixture fixture)
    {
        // Nhận fixture từ xUnit (đã setup sẵn)
        _fixture = fixture;
        
        // Lấy services từ fixture
        _accountService = fixture.ServiceProvider.GetRequiredService<IAccountService>();
        _unitOfWork = fixture.ServiceProvider.GetRequiredService<IUnitOfWork>();
        _dbContext = fixture.DbContext;
    }

    [Fact]
    public async Task CreateAccount_WithValidData_ShouldSaveToDatabase()
    {
        // Arrange
        var uniqueName = "testuser_" + Guid.NewGuid().ToString()[..8];
        var request = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = uniqueName,
            FullName = "Test User",
            Password = "password123",
            RoleId = 2
        };

        // Act - Gọi service THẬT (không mock)
        var result = await _accountService.CreateAccountAsync(request);

        // Assert - Verify trong database THẬT
        var accountRepo = _unitOfWork.Repository<Models.Databases.Account>();
        var createdAccount = await accountRepo.GetFirstAsync(
            new GenericConditionQuery<Models.Databases.Account>
            {
                Filter = a => a.AccountName == uniqueName
            }
        );
        
        Assert.NotNull(createdAccount);
        Assert.Equal("Test User", createdAccount.FullName);
        Assert.Equal(2, createdAccount.RoleId);
    }

    [Fact]
    public async Task CreateAccount_WithDuplicateName_ShouldThrowException()
    {
        // Arrange
        var accountName = "duplicate_" + Guid.NewGuid().ToString()[..8];
        
        var request1 = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = accountName,
            FullName = "First User",
            Password = "pass123",
            RoleId = 2
        };

        // Tạo account lần đầu
        await _accountService.CreateAccountAsync(request1);

        // Tạo account trùng tên
        var request2 = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = accountName, // Trùng
            FullName = "Second User",
            Password = "pass456",
            RoleId = 2
        };

        // Assert - Phải throw exception
        await Assert.ThrowsAsync<ProjectException>(
            async () => await _accountService.CreateAccountAsync(request2)
        );
    }
}
```

## 7. Best Practices cho Fixture

### ✅ DO: Dùng In-Memory Database cho test
```csharp
services.AddDbContext<ApplicationDbContext>(options =>
    options.UseInMemoryDatabase($"TestDb_{Guid.NewGuid()}"));
```

**Lợi ích**:
- ✅ Nhanh (không cần SQL Server thật)
- ✅ Isolated (mỗi test có DB riêng)
- ✅ Không cần cleanup (tự động xóa khi Dispose)

### ✅ DO: Seed data chuẩn
```csharp
private void SeedDatabase()
{
    // Tạo data mẫu cần thiết cho test
    DbContext.Roles.AddRange(
        new Role { Id = 1, Code = "ADMIN" },
        new Role { Id = 2, Code = "USER" }
    );
    DbContext.SaveChanges();
}
```

### ✅ DO: Log lifecycle để debug
```csharp
public DatabaseFixture()
{
    Console.WriteLine("🔧 Setup starting...");
    // Setup code...
    Console.WriteLine("✅ Setup completed");
}

public void Dispose()
{
    Console.WriteLine("🧹 Cleaning up...");
    // Cleanup code...
    Console.WriteLine("✅ Cleanup completed");
}
```

### ✅ DO: Dùng unique data trong mỗi test
```csharp
[Fact]
public async Task Test1()
{
    // ✅ Tạo tên unique để tránh conflict
    var uniqueName = "test_" + Guid.NewGuid().ToString()[..8];
    
    var account = new Account { AccountName = uniqueName };
    // Test...
}
```

### ❌ DON'T: Modify shared seed data
```csharp
[Fact]
public async Task BadTest()
{
    // ❌ KHÔNG modify data đã seed
    var admin = await _dbContext.Accounts.FindAsync(1);
    admin.Status = AccountStatus.Delete; // ❌ Ảnh hưởng test khác
    await _dbContext.SaveChangesAsync();
}

// ✅ Tạo data mới cho test
[Fact]
public async Task GoodTest()
{
    var newAccount = new Account { AccountName = "test123" };
    _dbContext.Accounts.Add(newAccount);
    await _dbContext.SaveChangesAsync();
}
```

### ❌ DON'T: Setup quá nhiều trong Fixture
```csharp
// ❌ Fixture quá phức tạp
public class HeavyFixture
{
    public DatabaseFixture()
    {
        // Setup 10 databases
        // Load 1000 records
        // Initialize 50 services
        // → Chậm, khó maintain
    }
}

// ✅ Tách nhỏ fixtures
public class DatabaseFixture { } // Chỉ setup DB
public class ServiceFixture { }  // Chỉ setup Services
```

## 8. Khi nào dùng Fixture?

### ✅ Nên dùng Fixture khi:
- Integration Test với database
- Setup phức tạp và tốn thời gian
- Nhiều test cần cùng 1 setup
- Seed data chuẩn cho test
- Test với external resources (API, File...)

### ❌ Không nên dùng Fixture khi:
- Unit Test đơn giản
- Mỗi test cần setup khác nhau
- Setup nhanh (< 1ms)

## 9. Performance Comparison

### Không dùng Fixture
```
Test1: Setup (100ms) + Run (10ms) + Cleanup (50ms) = 160ms
Test2: Setup (100ms) + Run (10ms) + Cleanup (50ms) = 160ms
Test3: Setup (100ms) + Run (10ms) + Cleanup (50ms) = 160ms
Total: 480ms
```

### Dùng IClassFixture
```
Setup (100ms)
Test1: Run (10ms)
Test2: Run (10ms)
Test3: Run (10ms)
Cleanup (50ms)
Total: 180ms (Nhanh hơn 2.6x)
```

## 10. Tổng kết

### Fixture Pattern giúp:
1. ✅ **Performance**: Setup 1 lần, dùng cho nhiều test
2. ✅ **Consistency**: Tất cả test dùng cùng data mẫu
3. ✅ **Maintainability**: Thay đổi setup 1 chỗ
4. ✅ **Automatic cleanup**: Dispose tự động

### Folder Fixtures chứa:
- **DatabaseFixture**: Setup database và seed data
- **WebApplicationFixture**: Setup test server
- **ConfigurationFixture**: Setup config files

### Khi nào dùng gì:
- **IClassFixture**: Test 1 service → Setup cho 1 class
- **ICollectionFixture**: Test nhiều services → Setup cho nhiều classes
- **Constructor/Dispose**: Setup cho MỖI test

---

**Next**: Xem `03_Helpers_And_Utilities.md` để hiểu về Helpers trong test

