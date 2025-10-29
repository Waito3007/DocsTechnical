# Test Helpers và Utilities - Giải thích chi tiết

## 1. Helpers là gì?

**Helpers** là các class tiện ích chứa:
- Methods dùng chung cho nhiều test
- Test data generators
- Assertion helpers
- Extension methods cho test

**Mục đích**: Giảm code trùng lặp, làm test ngắn gọn và dễ đọc hơn

## 2. Tại sao cần Helpers?

### ❌ Không dùng Helpers - Code trùng lặp
```csharp
public class AccountServiceTest
{
    [Fact]
    public async Task CreateAccount_Test1()
    {
        // ❌ Tạo request thủ công
        var request = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = "user1",
            FullName = "User One",
            Password = "pass123",
            RoleId = 2
        };
        
        // Test...
    }
    
    [Fact]
    public async Task CreateAccount_Test2()
    {
        // ❌ Copy/paste code tương tự
        var request = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = "user2",
            FullName = "User Two",
            Password = "pass456",
            RoleId = 2
        };
        
        // Test...
    }
}
```

### ✅ Dùng Helpers - Code gọn gàng
```csharp
public class AccountServiceTest
{
    [Fact]
    public async Task CreateAccount_Test1()
    {
        // ✅ Dùng helper method
        var request = TestDataHelper.CreateAccountRequest("user1", "User One");
        
        // Test...
    }
    
    [Fact]
    public async Task CreateAccount_Test2()
    {
        // ✅ Code ngắn gọn, dễ đọc
        var request = TestDataHelper.CreateAccountRequest("user2", "User Two");
        
        // Test...
    }
}
```

## 3. Folder Helpers trong Project

### Cấu trúc folder
```
OutcomeManagementServiceTest/
  Helpers/
    TestDataHelper.cs          ← Tạo test data
    AssertionHelper.cs         ← Custom assertions
    DatabaseHelper.cs          ← Database utilities
    MockHelper.cs              ← Mock setup helpers
    StringExtensions.cs        ← Extension methods
```

### Mục đích của folder Helpers
1. **Test Data Generation**: Tạo data mẫu nhanh chóng
2. **Custom Assertions**: Kiểm tra phức tạp dễ dàng
3. **Utilities**: Các tiện ích dùng chung
4. **Extensions**: Mở rộng functionality cho test

## 4. TestDataHelper.cs - Tạo Test Data

### Code đầy đủ
```csharp
using Models.Databases;
using Models.Types;
using System;

namespace OutcomeManagementServiceTest.Helpers;

/// <summary>
/// TestDataHelper - Tạo test data nhanh chóng
/// </summary>
public static class TestDataHelper
{
    #region Account Test Data
    
    /// <summary>
    /// Tạo CreateAccountRequest với default values
    /// </summary>
    public static CreateAccountRequest CreateAccountRequest(
        string accountName = null,
        string fullName = null,
        long? roleId = null)
    {
        return new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = accountName ?? $"user_{Guid.NewGuid().ToString()[..8]}",
            FullName = fullName ?? "Test User",
            Password = "password123",
            RoleId = roleId ?? 2
        };
    }
    
    /// <summary>
    /// Tạo UpdateAccountRequest với default values
    /// </summary>
    public static UpdateAccountRequest UpdateAccountRequest(
        long id,
        string fullName = null,
        string password = null,
        long? roleId = null)
    {
        return new UpdateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            Id = id,
            FullName = fullName ?? "Updated User",
            Password = password,
            RoleId = roleId,
            Status = AccountStatus.Active
        };
    }
    
    /// <summary>
    /// Tạo Account entity với unique name
    /// </summary>
    public static Account CreateAccount(
        string accountName = null,
        long? roleId = null)
    {
        return new Account
        {
            AccountName = accountName ?? $"account_{Guid.NewGuid().ToString()[..8]}",
            FullName = "Test Account",
            Password = "pass123",
            RoleId = roleId ?? 2,
            Status = AccountStatus.Active,
            CreatedDate = DateTime.Now,
            CreatedBy = 1,
            CreatedName = "admin"
        };
    }
    
    #endregion
    
    #region Role Test Data
    
    /// <summary>
    /// Tạo Role với default values
    /// </summary>
    public static Role CreateRole(string code = null, string name = null)
    {
        return new Role
        {
            Code = code ?? $"ROLE_{Guid.NewGuid().ToString()[..8]}",
            Name = name ?? "Test Role",
            Status = RoleStatus.Active,
            CreatedDate = DateTime.Now,
            CreatedBy = 1
        };
    }
    
    #endregion
    
    #region Email Test Data
    
    /// <summary>
    /// Tạo CreateEmailRequest với default values
    /// </summary>
    public static CreateEmailRequest CreateEmailRequest(
        long? projectId = null,
        long? profileId = null)
    {
        return new CreateEmailRequest
        {
            ProjectId = projectId ?? 1,
            ProfileId = profileId ?? 1,
            Subject = "Test Email",
            EmailAddresses = new List<EmailAddress>
            {
                new EmailAddress
                {
                    Address = "test@example.com",
                    DisplayName = "Test User",
                    Type = EmailAddressType.To
                }
            },
            RetryTimesLimit = 5,
            Interval = 2,
            IntervalMore = 60
        };
    }
    
    #endregion
    
    #region Voucher Test Data
    
    /// <summary>
    /// Tạo Voucher với default values
    /// </summary>
    public static Voucher CreateVoucher(
        string code = null,
        decimal? amount = null)
    {
        return new Voucher
        {
            Code = code ?? $"VOUCHER_{Guid.NewGuid().ToString()[..8]}",
            Amount = amount ?? 100000,
            Status = VoucherStatus.Active,
            ExpiredDate = DateTime.Now.AddDays(30),
            CreatedDate = DateTime.Now,
            CreatedBy = 1
        };
    }
    
    #endregion
    
    #region Helper Methods
    
    /// <summary>
    /// Tạo unique string với prefix
    /// </summary>
    public static string UniqueString(string prefix = "test")
    {
        return $"{prefix}_{Guid.NewGuid().ToString()[..8]}";
    }
    
    /// <summary>
    /// Tạo random email
    /// </summary>
    public static string RandomEmail()
    {
        return $"test_{Guid.NewGuid().ToString()[..8]}@example.com";
    }
    
    /// <summary>
    /// Tạo random phone number
    /// </summary>
    public static string RandomPhone()
    {
        return $"09{Random.Shared.Next(10000000, 99999999)}";
    }
    
    #endregion
}
```

### Cách sử dụng TestDataHelper

#### Ví dụ 1: Tạo request nhanh
```csharp
[Fact]
public async Task CreateAccount_Test()
{
    // ✅ Tạo request với 1 dòng
    var request = TestDataHelper.CreateAccountRequest();
    
    var result = await _service.CreateAccountAsync(request);
    
    Assert.NotNull(result);
}
```

#### Ví dụ 2: Customize một số field
```csharp
[Fact]
public async Task CreateAccount_WithAdminRole()
{
    // ✅ Override roleId, giữ các field khác mặc định
    var request = TestDataHelper.CreateAccountRequest(
        accountName: "admin_user",
        roleId: 1 // Admin role
    );
    
    var result = await _service.CreateAccountAsync(request);
    
    Assert.Equal(1, result.RoleId);
}
```

#### Ví dụ 3: Tạo nhiều test data
```csharp
[Fact]
public async Task CreateMultipleAccounts()
{
    // ✅ Tạo nhanh nhiều accounts
    var accounts = Enumerable.Range(1, 10)
        .Select(i => TestDataHelper.CreateAccount())
        .ToList();
    
    _dbContext.Accounts.AddRange(accounts);
    await _dbContext.SaveChangesAsync();
    
    Assert.Equal(10, await _dbContext.Accounts.CountAsync());
}
```

## 5. AssertionHelper.cs - Custom Assertions

### Code đầy đủ
```csharp
using Models.Databases;
using Xunit;

namespace OutcomeManagementServiceTest.Helpers;

/// <summary>
/// AssertionHelper - Custom assertions để test dễ đọc hơn
/// </summary>
public static class AssertionHelper
{
    /// <summary>
    /// Assert account có các field đúng
    /// </summary>
    public static void AssertAccount(
        Account actual,
        string expectedName = null,
        string expectedFullName = null,
        long? expectedRoleId = null,
        AccountStatus? expectedStatus = null)
    {
        Assert.NotNull(actual);
        
        if (expectedName != null)
            Assert.Equal(expectedName, actual.AccountName);
            
        if (expectedFullName != null)
            Assert.Equal(expectedFullName, actual.FullName);
            
        if (expectedRoleId.HasValue)
            Assert.Equal(expectedRoleId.Value, actual.RoleId);
            
        if (expectedStatus.HasValue)
            Assert.Equal(expectedStatus.Value, actual.Status);
    }
    
    /// <summary>
    /// Assert email có format đúng
    /// </summary>
    public static void AssertValidEmail(string email)
    {
        Assert.NotNull(email);
        Assert.Contains("@", email);
        Assert.Contains(".", email.Split('@')[1]);
    }
    
    /// <summary>
    /// Assert datetime trong khoảng cho phép
    /// </summary>
    public static void AssertDateTimeInRange(
        DateTime actual,
        DateTime expected,
        TimeSpan tolerance)
    {
        var diff = (actual - expected).Duration();
        Assert.True(diff <= tolerance,
            $"DateTime difference {diff} exceeds tolerance {tolerance}");
    }
    
    /// <summary>
    /// Assert collection có đúng số lượng phần tử
    /// </summary>
    public static void AssertCollectionCount<T>(
        IEnumerable<T> collection,
        int expectedCount)
    {
        var actual = collection?.Count() ?? 0;
        Assert.Equal(expectedCount, actual);
    }
    
    /// <summary>
    /// Assert object không null và có property đúng
    /// </summary>
    public static void AssertObjectWithProperty<T>(
        T obj,
        string propertyName,
        object expectedValue)
    {
        Assert.NotNull(obj);
        
        var property = typeof(T).GetProperty(propertyName);
        Assert.NotNull(property);
        
        var actualValue = property.GetValue(obj);
        Assert.Equal(expectedValue, actualValue);
    }
}
```

### Cách sử dụng AssertionHelper

#### Ví dụ 1: Assert account
```csharp
[Fact]
public async Task CreateAccount_ShouldHaveCorrectValues()
{
    var request = TestDataHelper.CreateAccountRequest("testuser");
    await _service.CreateAccountAsync(request);
    
    var account = await _dbContext.Accounts
        .FirstOrDefaultAsync(a => a.AccountName == "testuser");
    
    // ✅ Assert nhiều field cùng lúc
    AssertionHelper.AssertAccount(
        account,
        expectedName: "testuser",
        expectedRoleId: 2,
        expectedStatus: AccountStatus.Active
    );
}
```

#### Ví dụ 2: Assert email format
```csharp
[Fact]
public void ValidateEmail_Test()
{
    var email = "test@example.com";
    
    // ✅ Thay vì nhiều Assert
    AssertionHelper.AssertValidEmail(email);
}
```

## 6. DatabaseHelper.cs - Database Utilities

### Code đầy đủ
```csharp
using Microsoft.EntityFrameworkCore;
using Models;
using Models.Databases;
using System.Linq.Expressions;

namespace OutcomeManagementServiceTest.Helpers;

/// <summary>
/// DatabaseHelper - Utilities cho database operations
/// </summary>
public static class DatabaseHelper
{
    /// <summary>
    /// Clear tất cả data trong table
    /// </summary>
    public static async Task ClearTable<T>(ApplicationDbContext context) where T : class
    {
        var entities = await context.Set<T>().ToListAsync();
        context.Set<T>().RemoveRange(entities);
        await context.SaveChangesAsync();
    }
    
    /// <summary>
    /// Clear tất cả data trong database
    /// </summary>
    public static async Task ClearAllTables(ApplicationDbContext context)
    {
        await ClearTable<Account>(context);
        await ClearTable<Role>(context);
        await ClearTable<Permission>(context);
        await ClearTable<Email>(context);
        await ClearTable<Voucher>(context);
    }
    
    /// <summary>
    /// Seed data mẫu cho test
    /// </summary>
    public static async Task SeedTestData(ApplicationDbContext context)
    {
        // Seed roles
        if (!await context.Roles.AnyAsync())
        {
            context.Roles.AddRange(
                new Role { Id = 1, Code = "ADMIN", Name = "Admin", Status = RoleStatus.Active },
                new Role { Id = 2, Code = "USER", Name = "User", Status = RoleStatus.Active }
            );
        }
        
        // Seed permissions
        if (!await context.Permissions.AnyAsync())
        {
            context.Permissions.AddRange(
                new Permission { Id = 1, Code = "VIEW", Description = "View" },
                new Permission { Id = 2, Code = "CREATE", Description = "Create" }
            );
        }
        
        await context.SaveChangesAsync();
    }
    
    /// <summary>
    /// Get entity by condition, throw nếu không tìm thấy
    /// </summary>
    public static async Task<T> GetRequiredAsync<T>(
        ApplicationDbContext context,
        Expression<Func<T, bool>> predicate) where T : class
    {
        var entity = await context.Set<T>().FirstOrDefaultAsync(predicate);
        
        if (entity == null)
            throw new Exception($"Entity {typeof(T).Name} not found");
            
        return entity;
    }
    
    /// <summary>
    /// Check entity có tồn tại không
    /// </summary>
    public static async Task<bool> ExistsAsync<T>(
        ApplicationDbContext context,
        Expression<Func<T, bool>> predicate) where T : class
    {
        return await context.Set<T>().AnyAsync(predicate);
    }
}
```

### Cách sử dụng DatabaseHelper

```csharp
[Fact]
public async Task Test_WithCleanDatabase()
{
    // ✅ Clear database trước khi test
    await DatabaseHelper.ClearAllTables(_dbContext);
    
    // ✅ Seed data cần thiết
    await DatabaseHelper.SeedTestData(_dbContext);
    
    // Test...
}

[Fact]
public async Task Test_CheckEntityExists()
{
    // ✅ Check account có tồn tại không
    var exists = await DatabaseHelper.ExistsAsync<Account>(
        _dbContext,
        a => a.AccountName == "admin"
    );
    
    Assert.True(exists);
}
```

## 7. MockHelper.cs - Mock Setup Helpers

### Code đầy đủ
```csharp
using IServices;
using Models.Types;
using Moq;

namespace OutcomeManagementServiceTest.Helpers;

/// <summary>
/// MockHelper - Giúp setup mock nhanh chóng
/// </summary>
public static class MockHelper
{
    /// <summary>
    /// Setup mock AccountService với behavior mặc định
    /// </summary>
    public static Mock<IAccountService> SetupAccountService()
    {
        var mock = new Mock<IAccountService>();
        
        // Setup CreateAccountAsync luôn thành công
        mock.Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
            .ReturnsAsync(new CreateAccountResponse());
        
        // Setup UpdateAccountAsync luôn thành công
        mock.Setup(x => x.UpdateAccountAsync(It.IsAny<UpdateAccountRequest>()))
            .ReturnsAsync(new UpdateAccountResponse());
        
        return mock;
    }
    
    /// <summary>
    /// Setup mock AccountService throw exception
    /// </summary>
    public static Mock<IAccountService> SetupAccountServiceWithError(string errorMessage)
    {
        var mock = new Mock<IAccountService>();
        
        mock.Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
            .ThrowsAsync(new Exception(errorMessage));
        
        return mock;
    }
    
    /// <summary>
    /// Setup mock EmailService
    /// </summary>
    public static Mock<IEmailService> SetupEmailService()
    {
        var mock = new Mock<IEmailService>();
        
        mock.Setup(x => x.CreateEmailAsync(It.IsAny<CreateEmailRequest>()))
            .ReturnsAsync(new CreateEmailResponse());
        
        return mock;
    }
}
```

### Cách sử dụng MockHelper

```csharp
[Fact]
public async Task Test_WithMockService()
{
    // ✅ Setup mock với 1 dòng
    var mockService = MockHelper.SetupAccountService();
    
    var controller = new AccountController(mockService.Object);
    
    var result = await controller.CreateAccount(
        TestDataHelper.CreateAccountRequest()
    );
    
    Assert.NotNull(result);
}

[Fact]
public async Task Test_WithErrorService()
{
    // ✅ Setup mock throw error
    var mockService = MockHelper.SetupAccountServiceWithError("Test error");
    
    var controller = new AccountController(mockService.Object);
    
    await Assert.ThrowsAsync<Exception>(
        async () => await controller.CreateAccount(
            TestDataHelper.CreateAccountRequest()
        )
    );
}
```

## 8. Extension Methods cho Test

### StringExtensions.cs
```csharp
namespace OutcomeManagementServiceTest.Helpers;

public static class StringExtensions
{
    /// <summary>
    /// Tạo unique string từ base string
    /// </summary>
    public static string MakeUnique(this string baseString)
    {
        return $"{baseString}_{Guid.NewGuid().ToString()[..8]}";
    }
    
    /// <summary>
    /// Truncate string
    /// </summary>
    public static string Truncate(this string value, int maxLength)
    {
        if (string.IsNullOrEmpty(value)) return value;
        return value.Length <= maxLength ? value : value[..maxLength];
    }
}
```

### Cách sử dụng Extensions
```csharp
[Fact]
public void Test_WithExtensions()
{
    // ✅ Tạo unique name
    var accountName = "testuser".MakeUnique();
    // Result: "testuser_a1b2c3d4"
    
    // ✅ Truncate string
    var longText = "This is a very long text";
    var short = longText.Truncate(10);
    // Result: "This is a "
}
```

## 9. Best Practices cho Helpers

### ✅ DO: Tạo helper cho code lặp lại > 3 lần
```csharp
// ✅ Nếu bạn tạo CreateAccountRequest > 3 lần
// → Tạo helper method
public static CreateAccountRequest CreateAccountRequest() { }
```

### ✅ DO: Đặt tên helper rõ ràng
```csharp
// ✅ Good
TestDataHelper.CreateAccountRequest()
AssertionHelper.AssertValidEmail()

// ❌ Bad
Helper.Create()
Utils.Check()
```

### ✅ DO: Sử dụng default parameters
```csharp
public static CreateAccountRequest CreateAccountRequest(
    string accountName = null,  // ✅ Optional
    long? roleId = null         // ✅ Optional
)
{
    return new CreateAccountRequest
    {
        AccountName = accountName ?? "default_name",
        RoleId = roleId ?? 2
    };
}
```

### ❌ DON'T: Helpers quá phức tạp
```csharp
// ❌ Helper làm quá nhiều thứ
public static ComplexObject CreateComplexWithEverything() 
{
    // 100 lines of code
}

// ✅ Tách nhỏ helpers
public static SimpleObject CreateBasic() { }
public static SimpleObject CreateWithRole(long roleId) { }
```

## 10. Tổng kết

### Helpers giúp:
1. ✅ **Giảm code trùng lặp**: Viết 1 lần, dùng nhiều nơi
2. ✅ **Test dễ đọc**: Code ngắn gọn, rõ ràng
3. ✅ **Dễ maintain**: Thay đổi 1 chỗ, áp dụng toàn bộ
4. ✅ **Tăng productivity**: Viết test nhanh hơn

### Folder Helpers chứa:
- **TestDataHelper**: Tạo test data
- **AssertionHelper**: Custom assertions
- **DatabaseHelper**: Database utilities
- **MockHelper**: Mock setup helpers
- **Extensions**: Extension methods

### Workflow sử dụng:
```csharp
[Fact]
public async Task CompleteTest()
{
    // 1. Tạo test data với Helper
    var request = TestDataHelper.CreateAccountRequest();
    
    // 2. Setup mock với MockHelper
    var mockService = MockHelper.SetupAccountService();
    
    // 3. Thực hiện test
    var result = await mockService.Object.CreateAccountAsync(request);
    
    // 4. Assert với AssertionHelper
    AssertionHelper.AssertObjectWithProperty(result, "Success", true);
}
```

---

**Next**: Xem `04_Project_Structure.md` để hiểu tổng quan về cấu trúc project test

