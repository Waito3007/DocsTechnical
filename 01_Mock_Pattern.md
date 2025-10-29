# Mock Pattern - Giải thích chi tiết

## 1. Mock là gì?

**Mock** là một đối tượng giả lập (fake object) được dùng trong Unit Test để:
- Thay thế dependencies thật (Database, API, Services...)
- Kiểm soát kết quả trả về
- Verify xem method có được gọi đúng không

## 2. Tại sao cần Mock?

### ❌ Không dùng Mock - Test phụ thuộc vào nhiều thứ
```csharp
public class AccountController
{
    private readonly IAccountService _accountService;
    private readonly IEmailService _emailService;
    private readonly ILogService _logService;
    
    public async Task<IActionResult> CreateAccount(CreateAccountRequest request)
    {
        // ❌ Test này phụ thuộc vào:
        // - AccountService (logic phức tạp)
        // - Database (cần kết nối thật)
        // - EmailService (gửi email thật?)
        // - LogService (ghi log?)
        
        var result = await _accountService.CreateAccountAsync(request);
        await _emailService.SendWelcomeEmail(result.Email);
        await _logService.Log("Account created");
        
        return Ok(result);
    }
}

// ❌ Test khó viết và chậm
[Fact]
public async Task CreateAccount_Test()
{
    // Cần setup:
    // - Database thật
    // - SMTP server để gửi email
    // - Log service
    // → Quá phức tạp!
}
```

### ✅ Dùng Mock - Test độc lập
```csharp
[Fact]
public async Task CreateAccount_ShouldCallServiceAndSendEmail()
{
    // Arrange - Tạo mock objects
    var mockAccountService = new Mock<IAccountService>();
    var mockEmailService = new Mock<IEmailService>();
    var mockLogService = new Mock<ILogService>();
    
    // Setup mock trả về kết quả giả
    mockAccountService
        .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
        .ReturnsAsync(new CreateAccountResponse { Email = "test@test.com" });
    
    // Controller dùng mock thay vì service thật
    var controller = new AccountController(
        mockAccountService.Object,
        mockEmailService.Object,
        mockLogService.Object
    );
    
    // Act
    var result = await controller.CreateAccount(new CreateAccountRequest());
    
    // Assert - Verify các method được gọi đúng
    mockAccountService.Verify(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), Times.Once);
    mockEmailService.Verify(x => x.SendWelcomeEmail("test@test.com"), Times.Once);
    mockLogService.Verify(x => x.Log("Account created"), Times.Once);
}
```

## 3. Folder Mocks trong Project

### Cấu trúc folder
```
OutcomeManagementServiceTest/
  Mocks/
    AccountMock.cs        ← Mock cho AccountService
    RoleMock.cs           ← Mock cho RoleService
    EmailMock.cs          ← Mock cho EmailService
    VoucherMock.cs        ← Mock cho VoucherService
    ... (các mock khác)
```

### Mục đích của folder Mocks
1. **Tập trung mock logic**: Tất cả mock setup ở một chỗ
2. **Tái sử dụng**: Nhiều test có thể dùng chung mock
3. **Dễ maintain**: Khi service thay đổi, chỉ sửa 1 file mock
4. **Test data chuẩn**: Mock có sẵn data mẫu để test

## 4. Chi tiết AccountMock.cs

### Code đầy đủ
```csharp
using IServices;
using Models.Types;
using Moq;

namespace OutcomeManagementServiceTest.Mocks;

/// <summary>
/// AccountMock - Tạo mock cho IAccountService
/// Chứa các method setup mock sẵn với data mẫu
/// </summary>
public class AccountMock
{
    private readonly Mock<IAccountService> _accountService;

    public AccountMock()
    {
        // Khởi tạo Mock object
        _accountService = new Mock<IAccountService>();
    }

    /// <summary>
    /// Mock cho CreateAccountAsync với data mẫu
    /// </summary>
    public async Task<CreateAccountResponse> CreateAccount()
    {
        // 1. Tạo request mẫu
        var request = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "test_account",
            AccountNameCreated = "test_account_created",
            FullName = "Test Account",
            Password = "password123",
            RoleId = 2
        };

        // 2. Tạo response mẫu
        var response = new CreateAccountResponse();

        // 3. Setup mock: Khi gọi CreateAccountAsync với request này
        //    → Trả về response này
        _accountService
            .Setup(x => x.CreateAccountAsync(request))
            .ReturnsAsync(response);

        // 4. Gọi mock và trả về kết quả
        return await _accountService.Object.CreateAccountAsync(request);
    }

    /// <summary>
    /// Mock cho UpdateAccountAsync
    /// </summary>
    public async Task<UpdateAccountResponse> UpdateAccount()
    {
        var request = new UpdateAccountRequest
        {
            AccountId = 1,
            AccountName = "test_account",
            Id = 5,
            FullName = "Updated Full Name",
            Password = "newpassword123",
            RoleId = 3,
            Status = Models.Databases.AccountStatus.Active
        };

        var response = new UpdateAccountResponse();

        _accountService
            .Setup(x => x.UpdateAccountAsync(request))
            .ReturnsAsync(response);

        return await _accountService.Object.UpdateAccountAsync(request);
    }

    /// <summary>
    /// Lấy Mock object để verify
    /// </summary>
    public Mock<IAccountService> GetMock()
    {
        return _accountService;
    }
}
```

### Cách sử dụng AccountMock

#### Cách 1: Sử dụng trực tiếp trong test
```csharp
[Fact]
public async Task CreateAccount_Test()
{
    // Arrange - Dùng mock có sẵn
    var accountMock = new AccountMock();
    
    // Act - Gọi method đã setup sẵn
    var result = await accountMock.CreateAccount();
    
    // Assert
    Assert.NotNull(result);
    Assert.IsType<CreateAccountResponse>(result);
}
```

#### Cách 2: Customize data trong test
```csharp
[Fact]
public async Task CreateAccount_WithCustomData()
{
    // Arrange - Tạo mock mới để customize
    var mockService = new Mock<IAccountService>();
    
    var customRequest = new CreateAccountRequest
    {
        AccountName = "custom_account",
        FullName = "Custom User"
    };
    
    mockService
        .Setup(x => x.CreateAccountAsync(customRequest))
        .ReturnsAsync(new CreateAccountResponse());
    
    // Act
    var result = await mockService.Object.CreateAccountAsync(customRequest);
    
    // Assert
    Assert.NotNull(result);
}
```

#### Cách 3: Verify method được gọi
```csharp
[Fact]
public async Task CreateAccount_ShouldCallOnce()
{
    // Arrange
    var mockService = new Mock<IAccountService>();
    mockService
        .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
        .ReturnsAsync(new CreateAccountResponse());
    
    var controller = new AccountController(mockService.Object);
    
    // Act
    await controller.CreateAccount(new CreateAccountRequest());
    
    // Assert - Verify service được gọi đúng 1 lần
    mockService.Verify(
        x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
        Times.Once
    );
}
```

## 5. Các kỹ thuật Mock với Moq

### 5.1. Setup Mock trả về giá trị cố định
```csharp
mockService
    .Setup(x => x.GetAccountById(1))
    .Returns(new Account { Id = 1, Name = "Test" });
```

### 5.2. Setup Mock với tham số bất kỳ (It.IsAny)
```csharp
mockService
    .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
    .ReturnsAsync(new CreateAccountResponse());
```

### 5.3. Setup Mock với điều kiện (It.Is)
```csharp
mockService
    .Setup(x => x.CreateAccountAsync(It.Is<CreateAccountRequest>(
        r => r.AccountName == "admin"
    )))
    .ReturnsAsync(new CreateAccountResponse());
```

### 5.4. Setup Mock throw Exception
```csharp
mockService
    .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
    .ThrowsAsync(new Exception("Account already exists"));
```

### 5.5. Capture tham số với Callback
```csharp
CreateAccountRequest capturedRequest = null;

mockService
    .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
    .Callback<CreateAccountRequest>(req => capturedRequest = req)
    .ReturnsAsync(new CreateAccountResponse());

// Sau khi gọi method, kiểm tra capturedRequest
Assert.Equal("test", capturedRequest.AccountName);
```

### 5.6. Verify method được gọi
```csharp
// Verify được gọi đúng 1 lần
mockService.Verify(
    x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
    Times.Once
);

// Verify được gọi ít nhất 1 lần
mockService.Verify(
    x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
    Times.AtLeastOnce
);

// Verify được gọi đúng 3 lần
mockService.Verify(
    x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
    Times.Exactly(3)
);

// Verify KHÔNG được gọi
mockService.Verify(
    x => x.DeleteAccountAsync(It.IsAny<long>()), 
    Times.Never
);

// Verify không có method nào khác được gọi
mockService.VerifyNoOtherCalls();
```

## 6. Best Practices cho Mock

### ✅ DO: Mock dependencies bên ngoài
```csharp
// Mock các dependencies:
var mockDatabase = new Mock<IDbContext>();
var mockEmailService = new Mock<IEmailService>();
var mockLogger = new Mock<ILogger>();
```

### ✅ DO: Sử dụng It.IsAny cho tham số không quan trọng
```csharp
mockService
    .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
    .ReturnsAsync(new CreateAccountResponse());
```

### ✅ DO: Verify các method quan trọng
```csharp
// Verify email được gửi
mockEmailService.Verify(
    x => x.SendEmail(It.IsAny<string>()), 
    Times.Once
);
```

### ❌ DON'T: Mock quá nhiều
```csharp
// ❌ Mock quá nhiều → Test phức tạp
var mock1 = new Mock<IService1>();
var mock2 = new Mock<IService2>();
var mock3 = new Mock<IService3>();
// ... 10 mocks khác

// ✅ Nên tách test hoặc dùng Integration Test
```

### ❌ DON'T: Mock class đang test
```csharp
// ❌ KHÔNG mock class đang test
var mockAccountService = new Mock<AccountService>();

// ✅ Mock dependencies của class đang test
var mockRepository = new Mock<IAccountRepository>();
var accountService = new AccountService(mockRepository.Object);
```

## 7. Khi nào dùng Mock?

### ✅ Nên dùng Mock khi:
- Test **Controller** → Mock Service
- Test **Service** → Mock Repository
- Dependencies chậm (Database, API, File)
- Dependencies khó setup (Email, SMS, Payment Gateway)
- Test nhiều scenarios (success, error, timeout...)

### ❌ Không nên Mock khi:
- Test **Integration** (cần test toàn bộ flow)
- Test logic đơn giản (ví dụ: validation)
- Test Entity/Model (không có dependencies)

## 8. Ví dụ thực tế trong Project

### Test Controller với Mock Service
```csharp
public class AccountControllerTest
{
    [Fact]
    public async Task CreateAccount_WithValidData_ReturnsOk()
    {
        // Arrange
        var mockService = new Mock<IAccountService>();
        mockService
            .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
            .ReturnsAsync(new CreateAccountResponse());
        
        var controller = new AccountController(mockService.Object);
        
        // Act
        var result = await controller.CreateAccount(new CreateAccountRequest
        {
            AccountName = "test",
            FullName = "Test User"
        });
        
        // Assert
        var okResult = Assert.IsType<OkObjectResult>(result);
        Assert.NotNull(okResult.Value);
        
        // Verify service được gọi
        mockService.Verify(
            x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
            Times.Once
        );
    }
}
```

## 9. Tổng kết

### Mock Pattern giúp:
1. ✅ **Test nhanh**: Không cần database, API thật
2. ✅ **Test độc lập**: Mỗi test không phụ thuộc lẫn nhau
3. ✅ **Test dễ dàng**: Setup đơn giản, kiểm soát được kết quả
4. ✅ **Verify behavior**: Kiểm tra method có được gọi đúng không

### Folder Mocks giúp:
1. ✅ **Tái sử dụng**: Mock setup sẵn cho nhiều test
2. ✅ **Dễ maintain**: Thay đổi 1 chỗ, áp dụng cho tất cả test
3. ✅ **Chuẩn hóa**: Test data nhất quán
4. ✅ **Rõ ràng**: Tách biệt mock logic và test logic

### Cấu trúc khuyến nghị:
```
Mocks/
  AccountMock.cs       ← Setup mock cho Account
  RoleMock.cs         ← Setup mock cho Role
  EmailMock.cs        ← Setup mock cho Email

UnitTests/
  Account/
    AccountServiceTest.cs   ← Dùng Mock để test
```

---

**Next**: Xem `02_Fixture_Pattern.md` để hiểu về Fixture trong Integration Test

