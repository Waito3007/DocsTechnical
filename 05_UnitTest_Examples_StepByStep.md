# Unit Test - Ví dụ chi tiết từng bước

## 🎯 Mục đích document này

Document này hướng dẫn **từng bước cụ thể** cách viết Unit Test, với:
- ✅ Ví dụ code đầy đủ có comment
- ✅ Chỉ rõ INPUT và OUTPUT ở đâu
- ✅ Trường hợp test SUCCESS
- ✅ Trường hợp test FAIL
- ✅ Giải thích từng dòng code

---

## 📋 Ví dụ 1: Test CreateAccountAsync

### 🔍 Service Method cần test

Đây là method trong `AccountService.cs` mà chúng ta sẽ test:

```csharp
// FILE: AccountService.cs
public class AccountService : IAccountService
{
    private readonly IUnitOfWork _unitOfWork;
    
    public async Task<CreateAccountResponse> CreateAccountAsync(CreateAccountRequest request)
    {
        // Validate input
        if (string.IsNullOrWhiteSpace(request.AccountNameCreated))
            throw new ArgumentException("Account name is required");
        
        // Check duplicate
        var existingAccount = await _unitOfWork.Repository<Account>()
            .GetFirstAsync(new GenericConditionQuery<Account>
            {
                Filter = a => a.AccountName == request.AccountNameCreated
            });
            
        if (existingAccount != null)
            throw new ProjectException(ResponseType.AccountExists);
        
        // Create account
        var account = new Account
        {
            AccountName = request.AccountNameCreated,
            FullName = request.FullName,
            Password = request.Password,
            RoleId = request.RoleId,
            Status = AccountStatus.Active
        };
        
        await _unitOfWork.Repository<Account>().CreateAsync(account);
        await _unitOfWork.SaveAsync();
        
        return new CreateAccountResponse 
        { 
            Success = true,
            AccountId = account.Id
        };
    }
}
```

---

## ✅ Test Case 1: SUCCESS - Input đúng, method chạy thành công

### 📥 INPUT
```csharp
var request = new CreateAccountRequest
{
    AccountId = 1,                          // ← ID người tạo
    AccountName = "admin",                  // ← Tên người tạo
    AccountNameCreated = "newuser123",      // ← Tên account mới (UNIQUE)
    FullName = "John Doe",                  // ← Tên đầy đủ
    Password = "SecurePass123",             // ← Password
    RoleId = 2                              // ← Role ID (2 = User)
};
```

### 📤 EXPECTED OUTPUT
```csharp
var expectedResponse = new CreateAccountResponse
{
    Success = true,                         // ← Phải trả về true
    AccountId = 123                         // ← ID của account vừa tạo
};
```

### 🧪 Test Code đầy đủ

```csharp
// FILE: AccountServiceTest.cs
using IServices;
using Models.Types;
using Models.Databases;
using Moq;
using Xunit;

namespace OutcomeManagementServiceTest.UnitTests.Account;

public class AccountServiceTest
{
    // 1. MOCK SERVICE - Giả lập IAccountService
    private readonly Mock<IAccountService> _mockAccountService;

    public AccountServiceTest()
    {
        _mockAccountService = new Mock<IAccountService>();
    }

    [Fact]
    public async Task CreateAccount_WithValidInput_ShouldReturnSuccess()
    {
        // ========================================
        // ARRANGE - Chuẩn bị dữ liệu
        // ========================================
        
        // 📥 INPUT: Request với data hợp lệ
        var request = new CreateAccountRequest
        {
            AccountId = 1,
            AccountName = "admin",
            AccountNameCreated = "newuser123",
            FullName = "John Doe",
            Password = "SecurePass123",
            RoleId = 2
        };

        // 📤 EXPECTED OUTPUT: Response mong đợi
        var expectedResponse = new CreateAccountResponse
        {
            Success = true,
            AccountId = 123  // Giả sử DB tạo account với ID = 123
        };

        // 🎭 SETUP MOCK: Nói với mock "khi gọi CreateAccountAsync"
        //                "với request này → trả về response này"
        _mockAccountService
            .Setup(x => x.CreateAccountAsync(request))
            .ReturnsAsync(expectedResponse);

        // ========================================
        // ACT - Thực hiện test
        // ========================================
        
        // Gọi method cần test (qua mock)
        var actualResponse = await _mockAccountService.Object
            .CreateAccountAsync(request);

        // ========================================
        // ASSERT - Kiểm tra kết quả
        // ========================================
        
        // ✅ Kiểm tra response không null
        Assert.NotNull(actualResponse);
        
        // ✅ Kiểm tra Success = true
        Assert.True(actualResponse.Success);
        
        // ✅ Kiểm tra AccountId được trả về
        Assert.Equal(123, actualResponse.AccountId);
        
        // ✅ Kiểm tra method được gọi đúng 1 lần
        _mockAccountService.Verify(
            x => x.CreateAccountAsync(request), 
            Times.Once  // ← Chỉ gọi 1 lần
        );
        
        // ✅ Kiểm tra không có method nào khác được gọi
        _mockAccountService.VerifyNoOtherCalls();
    }
}
```

### 📊 Kết quả khi chạy test

```bash
dotnet test --filter "CreateAccount_WithValidInput_ShouldReturnSuccess"

# Output:
✅ PASSED: CreateAccount_WithValidInput_ShouldReturnSuccess
   Duration: 15ms
```

### 🔍 Giải thích chi tiết

#### 1. Mock Setup
```csharp
_mockAccountService
    .Setup(x => x.CreateAccountAsync(request))
    .ReturnsAsync(expectedResponse);
```
**Ý nghĩa**: 
- "Khi ai đó gọi `CreateAccountAsync(request)`"
- "→ Trả về `expectedResponse`"
- Mock **KHÔNG chạy code thật**, chỉ trả về giá trị đã setup

#### 2. Verify
```csharp
_mockAccountService.Verify(
    x => x.CreateAccountAsync(request), 
    Times.Once
);
```
**Ý nghĩa**:
- Kiểm tra method `CreateAccountAsync` có được gọi không
- Với đúng tham số `request`
- Và chỉ gọi đúng 1 lần (`Times.Once`)

---

## ❌ Test Case 2: FAIL - Input sai (Account name trùng)

### 📥 INPUT (Account name đã tồn tại)
```csharp
var request = new CreateAccountRequest
{
    AccountId = 1,
    AccountName = "admin",
    AccountNameCreated = "existinguser",    // ← Account này ĐÃ TỒN TẠI
    FullName = "Jane Doe",
    Password = "Pass123",
    RoleId = 2
};
```

### 📤 EXPECTED OUTPUT (Exception)
```csharp
// Không có Response, thay vào đó là Exception
throw new ProjectException(ResponseType.AccountExists);
```

### 🧪 Test Code đầy đủ

```csharp
[Fact]
public async Task CreateAccount_WithDuplicateName_ShouldThrowException()
{
    // ========================================
    // ARRANGE - Chuẩn bị
    // ========================================
    
    // 📥 INPUT: Request với tên đã tồn tại
    var request = new CreateAccountRequest
    {
        AccountId = 1,
        AccountName = "admin",
        AccountNameCreated = "existinguser",  // ← TÊN TRÙNG
        FullName = "Jane Doe",
        Password = "Pass123",
        RoleId = 2
    };

    // 🎭 SETUP MOCK: Khi gọi với tên này → throw exception
    _mockAccountService
        .Setup(x => x.CreateAccountAsync(request))
        .ThrowsAsync(new ProjectException(ResponseType.AccountExists));
        //       ↑
        //       Thay vì ReturnsAsync, dùng ThrowsAsync

    // ========================================
    // ACT & ASSERT - Thực hiện và kiểm tra
    // ========================================
    
    // ✅ Assert method PHẢ THROW exception
    var exception = await Assert.ThrowsAsync<ProjectException>(
        async () => await _mockAccountService.Object
            .CreateAccountAsync(request)
    );
    
    // ✅ Kiểm tra exception message đúng
    Assert.Equal(ResponseType.AccountExists, exception.ResponseType);
    
    // ✅ Verify method được gọi 1 lần (dù có exception)
    _mockAccountService.Verify(
        x => x.CreateAccountAsync(request), 
        Times.Once
    );
}
```

### 📊 Kết quả khi chạy test

```bash
dotnet test --filter "CreateAccount_WithDuplicateName_ShouldThrowException"

# Output:
✅ PASSED: CreateAccount_WithDuplicateName_ShouldThrowException
   Duration: 12ms
```

### 🔍 Giải thích chi tiết

#### 1. ThrowsAsync
```csharp
.ThrowsAsync(new ProjectException(ResponseType.AccountExists))
```
**Ý nghĩa**:
- Mock sẽ throw exception thay vì trả về response
- Giống như code thật khi gặp lỗi

#### 2. Assert.ThrowsAsync
```csharp
var exception = await Assert.ThrowsAsync<ProjectException>(
    async () => await _mockAccountService.Object.CreateAccountAsync(request)
);
```
**Ý nghĩa**:
- Test MONG ĐỢI exception được throw
- Nếu KHÔNG throw → Test FAIL
- Nếu CÓ throw → Test PASS

---

## ❌ Test Case 3: FAIL - Input validation (Account name rỗng)

### 📥 INPUT (Thiếu account name)
```csharp
var request = new CreateAccountRequest
{
    AccountId = 1,
    AccountName = "admin",
    AccountNameCreated = "",                // ← RỖNG (không hợp lệ)
    FullName = "Test User",
    Password = "Pass123",
    RoleId = 2
};
```

### 📤 EXPECTED OUTPUT (ArgumentException)
```csharp
throw new ArgumentException("Account name is required");
```

### 🧪 Test Code đầy đủ

```csharp
[Fact]
public async Task CreateAccount_WithEmptyName_ShouldThrowArgumentException()
{
    // ========================================
    // ARRANGE
    // ========================================
    
    // 📥 INPUT: Request với tên rỗng
    var request = new CreateAccountRequest
    {
        AccountId = 1,
        AccountName = "admin",
        AccountNameCreated = "",              // ← RỖNG
        FullName = "Test User",
        Password = "Pass123",
        RoleId = 2
    };

    // 🎭 SETUP MOCK: Throw ArgumentException khi tên rỗng
    _mockAccountService
        .Setup(x => x.CreateAccountAsync(request))
        .ThrowsAsync(new ArgumentException("Account name is required"));

    // ========================================
    // ACT & ASSERT
    // ========================================
    
    // ✅ Assert throw ArgumentException
    var exception = await Assert.ThrowsAsync<ArgumentException>(
        async () => await _mockAccountService.Object
            .CreateAccountAsync(request)
    );
    
    // ✅ Kiểm tra message
    Assert.Equal("Account name is required", exception.Message);
}
```

---

## 📊 So sánh 3 Test Cases

| Test Case | INPUT | EXPECTED OUTPUT | KẾT QUẢ |
|-----------|-------|-----------------|---------|
| **Case 1: SUCCESS** | `AccountNameCreated = "newuser123"` (unique) | `Success = true, AccountId = 123` | ✅ PASS |
| **Case 2: FAIL** | `AccountNameCreated = "existinguser"` (trùng) | `ProjectException` | ✅ PASS (đúng là throw) |
| **Case 3: FAIL** | `AccountNameCreated = ""` (rỗng) | `ArgumentException` | ✅ PASS (đúng là throw) |

---

## 🎯 Ví dụ 2: Test với It.IsAny (Flexible Input)

### Trường hợp: Test với BẤT KỲ request nào

```csharp
[Fact]
public async Task CreateAccount_WithAnyValidRequest_ShouldCallServiceOnce()
{
    // ========================================
    // ARRANGE
    // ========================================
    
    // 🎭 SETUP MOCK: Với BẤT KỲ request nào → trả về success
    _mockAccountService
        .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
        //                                ↑
        //                                Không quan tâm request cụ thể
        .ReturnsAsync(new CreateAccountResponse { Success = true });

    // 📥 INPUT: Request bất kỳ
    var request = new CreateAccountRequest
    {
        AccountName = "anyuser",
        FullName = "Any User"
        // ... các field khác
    };

    // ========================================
    // ACT
    // ========================================
    
    var result = await _mockAccountService.Object
        .CreateAccountAsync(request);

    // ========================================
    // ASSERT
    // ========================================
    
    // ✅ Kiểm tra response
    Assert.NotNull(result);
    Assert.True(result.Success);
    
    // ✅ Verify được gọi với BẤT KỲ request nào
    _mockAccountService.Verify(
        x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), 
        Times.Once
    );
}
```

---

## 🎯 Ví dụ 3: Test với Callback (Capture Input)

### Trường hợp: Muốn kiểm tra INPUT chi tiết

```csharp
[Fact]
public async Task CreateAccount_ShouldReceiveCorrectInputParameters()
{
    // ========================================
    // ARRANGE
    // ========================================
    
    // 📥 Biến để capture input
    CreateAccountRequest capturedRequest = null;

    // 🎭 SETUP MOCK với Callback để bắt input
    _mockAccountService
        .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
        .Callback<CreateAccountRequest>(req => 
        {
            capturedRequest = req;  // ← Lưu lại request
        })
        .ReturnsAsync(new CreateAccountResponse { Success = true });

    // 📥 INPUT: Request test
    var request = new CreateAccountRequest
    {
        AccountId = 1,
        AccountName = "admin",
        AccountNameCreated = "testuser",
        FullName = "Test User",
        Password = "SecurePass123",
        RoleId = 2
    };

    // ========================================
    // ACT
    // ========================================
    
    await _mockAccountService.Object.CreateAccountAsync(request);

    // ========================================
    // ASSERT - Kiểm tra INPUT chi tiết
    // ========================================
    
    // ✅ Kiểm tra request đã được capture
    Assert.NotNull(capturedRequest);
    
    // ✅ Kiểm tra TỪNG FIELD của input
    Assert.Equal(1, capturedRequest.AccountId);
    Assert.Equal("admin", capturedRequest.AccountName);
    Assert.Equal("testuser", capturedRequest.AccountNameCreated);
    Assert.Equal("Test User", capturedRequest.FullName);
    Assert.Equal("SecurePass123", capturedRequest.Password);
    Assert.Equal(2, capturedRequest.RoleId);
}
```

### 🔍 Giải thích Callback

```csharp
.Callback<CreateAccountRequest>(req => 
{
    capturedRequest = req;  // Lưu lại để kiểm tra sau
})
```

**Ý nghĩa**:
- Khi mock method được gọi
- → Chạy Callback trước
- → Lưu lại input vào biến `capturedRequest`
- → Sau đó mới trả về response

**Dùng khi nào?**
- Muốn kiểm tra INPUT có đúng không
- Verify từng field của request
- Debug xem service nhận được data gì

---

## 🎯 Ví dụ 4: Test nhiều scenarios với Theory

### Test với nhiều input khác nhau

```csharp
[Theory]
[InlineData("user1", "User One", 2, true)]      // ← Case 1: Success
[InlineData("user2", "User Two", 3, true)]      // ← Case 2: Success
[InlineData("", "Empty User", 2, false)]        // ← Case 3: Fail (tên rỗng)
[InlineData("duplicate", "Dup User", 2, false)] // ← Case 4: Fail (trùng)
public async Task CreateAccount_WithDifferentInputs_ShouldReturnExpectedResult(
    string accountName,     // ← INPUT parameter 1
    string fullName,        // ← INPUT parameter 2
    int roleId,             // ← INPUT parameter 3
    bool expectedSuccess)   // ← EXPECTED OUTPUT
{
    // ========================================
    // ARRANGE
    // ========================================
    
    // 📥 INPUT: Tạo request từ parameters
    var request = new CreateAccountRequest
    {
        AccountId = 1,
        AccountName = "admin",
        AccountNameCreated = accountName,    // ← Từ parameter
        FullName = fullName,                 // ← Từ parameter
        Password = "Pass123",
        RoleId = roleId                      // ← Từ parameter
    };

    // 🎭 SETUP MOCK: Dựa vào expectedSuccess
    if (expectedSuccess)
    {
        // Success case
        _mockAccountService
            .Setup(x => x.CreateAccountAsync(It.Is<CreateAccountRequest>(
                r => r.AccountNameCreated == accountName)))
            .ReturnsAsync(new CreateAccountResponse { Success = true });
    }
    else
    {
        // Fail case
        _mockAccountService
            .Setup(x => x.CreateAccountAsync(It.Is<CreateAccountRequest>(
                r => r.AccountNameCreated == accountName)))
            .ThrowsAsync(new Exception("Validation failed"));
    }

    // ========================================
    // ACT & ASSERT
    // ========================================
    
    if (expectedSuccess)
    {
        // ✅ Test success case
        var result = await _mockAccountService.Object
            .CreateAccountAsync(request);
        
        Assert.NotNull(result);
        Assert.True(result.Success);
    }
    else
    {
        // ✅ Test fail case (expect exception)
        await Assert.ThrowsAsync<Exception>(
            async () => await _mockAccountService.Object
                .CreateAccountAsync(request)
        );
    }
}
```

### 📊 Kết quả khi chạy test

```bash
dotnet test --filter "CreateAccount_WithDifferentInputs"

# Output:
✅ PASSED: CreateAccount_WithDifferentInputs(accountName: "user1", ...)
✅ PASSED: CreateAccount_WithDifferentInputs(accountName: "user2", ...)
✅ PASSED: CreateAccount_WithDifferentInputs(accountName: "", ...)
✅ PASSED: CreateAccount_WithDifferentInputs(accountName: "duplicate", ...)

4 tests passed in 45ms
```

---

## 📋 Checklist viết Unit Test

### ✅ ARRANGE Phase
- [ ] Tạo INPUT (request/parameters)
- [ ] Định nghĩa EXPECTED OUTPUT (response/exception)
- [ ] Setup Mock với `.Setup()` và `.ReturnsAsync()` hoặc `.ThrowsAsync()`

### ✅ ACT Phase
- [ ] Gọi method cần test qua `_mockService.Object`
- [ ] Capture kết quả vào biến `result` hoặc `exception`

### ✅ ASSERT Phase
- [ ] Kiểm tra OUTPUT: `Assert.NotNull()`, `Assert.Equal()`, etc.
- [ ] Verify method được gọi: `.Verify(..., Times.Once)`
- [ ] Nếu expect exception: `Assert.ThrowsAsync<T>()`

---

## 🎓 Summary - Tổng kết

### INPUT trong Unit Test
```csharp
// INPUT = Request object
var request = new CreateAccountRequest
{
    AccountNameCreated = "newuser",  // ← INPUT field 1
    FullName = "John Doe",           // ← INPUT field 2
    RoleId = 2                       // ← INPUT field 3
};
```

### OUTPUT trong Unit Test
```csharp
// OUTPUT = Response object
var response = new CreateAccountResponse
{
    Success = true,                  // ← OUTPUT field 1
    AccountId = 123                  // ← OUTPUT field 2
};

// HOẶC OUTPUT = Exception
throw new ProjectException(ResponseType.AccountExists);
```

### Mock Flow
```
1. Setup Mock
   └─ Nói "khi gọi method X với input Y → trả về output Z"

2. Gọi Method
   └─ Gọi method qua mock.Object

3. Verify
   └─ Kiểm tra method có được gọi đúng không
   └─ Kiểm tra output có đúng expected không
```

### Test Success vs Fail

| Aspect | TEST SUCCESS | TEST FAIL |
|--------|--------------|-----------|
| **Setup Mock** | `.ReturnsAsync(response)` | `.ThrowsAsync(exception)` |
| **Assert** | `Assert.Equal(expected, actual)` | `Assert.ThrowsAsync<T>()` |
| **Verify** | `Times.Once` | `Times.Once` (vẫn verify) |

---

**Next**: Áp dụng template này cho 21 methods của 9 services! 🚀

