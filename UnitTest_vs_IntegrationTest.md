# Unit Test vs Integration Test - Giải thích chi tiết

## Câu hỏi: "Làm sao kiểm tra hàm chạy đúng hay không? Hay do nó auto đúng?"

### TL;DR: 
- **Unit Test với Mock**: Hàm LUÔN ĐÚNG vì bạn đã setup sẵn kết quả → Chỉ test xem có GỌI đúng không
- **Integration Test**: Hàm chạy THẬT → Test logic có đúng không

---

## 1. Unit Test với Mock (File: AccountServiceTest.cs)

### ✅ Mục đích:
- Test xem method có được **GỌI ĐÚNG** không
- Test xem **THAM SỐ** truyền vào có đúng không
- Test xem có gọi **ĐÚNG SỐ LẦN** không
- **KHÔNG test logic bên trong service**

### ❌ Hạn chế:
```csharp
// Setup mock - Bạn đã nói "luôn trả về thành công"
_mockAccountService
    .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
    .ReturnsAsync(new CreateAccountResponse());

// Khi gọi → LUÔN THÀNH CÔNG
var result = await _mockAccountService.Object.CreateAccountAsync(request);
// result luôn != null vì bạn đã setup sẵn

// ❌ Test này KHÔNG kiểm tra:
// - AccountName có bị trùng không?
// - Password có được mã hóa không?
// - Database có lưu thành công không?
// - Transaction có rollback khi lỗi không?
```

### ✅ Test được gì:
```csharp
[Fact]
public async Task CreateAccount_ShouldVerifyRequestParameters()
{
    CreateAccountRequest capturedRequest = null;
    
    _mockAccountService
        .Setup(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()))
        .Callback<CreateAccountRequest>(req => capturedRequest = req) // Bắt request
        .ReturnsAsync(new CreateAccountResponse());

    var request = new CreateAccountRequest
    {
        AccountId = 1,
        AccountName = "admin",
        FullName = "Test User"
    };

    await _mockAccountService.Object.CreateAccountAsync(request);

    // ✅ Test được: Tham số có truyền đúng không
    Assert.Equal("admin", capturedRequest.AccountName);
    Assert.Equal("Test User", capturedRequest.FullName);
    
    // ✅ Test được: Method có được gọi đúng 1 lần không
    _mockAccountService.Verify(x => x.CreateAccountAsync(It.IsAny<CreateAccountRequest>()), Times.Once);
}
```

---

## 2. Integration Test (File: AccountServiceIntegrationTest.cs)

### ✅ Mục đích:
- Test **LOGIC THẬT** bên trong service
- Test với **DATABASE THẬT** (hoặc in-memory database)
- Test toàn bộ flow: Controller → Service → Repository → Database

### ✅ Test được gì:
```csharp
[Fact]
public async Task CreateAccount_WithValidData_ShouldCreateInDatabase()
{
    // Arrange
    var request = new CreateAccountRequest
    {
        AccountId = 1,
        AccountName = "admin",
        AccountNameCreated = "testuser_unique",
        FullName = "Test User",
        Password = "password123",
        RoleId = 2
    };

    // Act - Gọi service THẬT (không mock)
    var result = await _accountService.CreateAccountAsync(request);

    // Assert - Kiểm tra DATABASE THẬT
    var accountRepo = _unitOfWork.Repository<Account>();
    var createdAccount = await accountRepo.GetFirstAsync(new GenericConditionQuery<Account>
    {
        Filter = a => a.AccountName == "testuser_unique"
    });

    // ✅ Test được: Account có thật sự được tạo trong DB không
    Assert.NotNull(createdAccount);
    Assert.Equal("Test User", createdAccount.FullName);
    Assert.Equal("password123", createdAccount.Password);
    Assert.Equal(AccountStatus.Active, createdAccount.Status);
}

[Fact]
public async Task CreateAccount_WithDuplicateAccountName_ShouldThrowException()
{
    // Tạo account lần 1
    var request1 = new CreateAccountRequest
    {
        AccountNameCreated = "duplicate_user"
        // ...
    };
    await _accountService.CreateAccountAsync(request1);

    // Tạo account trùng tên
    var request2 = new CreateAccountRequest
    {
        AccountNameCreated = "duplicate_user" // ❌ Trùng
        // ...
    };

    // ✅ Test được: Logic kiểm tra trùng có hoạt động không
    await Assert.ThrowsAsync<ProjectException>(
        async () => await _accountService.CreateAccountAsync(request2)
    );
}
```

---

## 3. So sánh cụ thể

| Tiêu chí | Unit Test (Mock) | Integration Test |
|----------|------------------|------------------|
| **Tốc độ** | ⚡ Rất nhanh (ms) | 🐌 Chậm hơn (giây) |
| **Setup** | Đơn giản, không cần DB | Phức tạp, cần DB thật |
| **Test logic** | ❌ KHÔNG test logic thật | ✅ Test logic thật |
| **Test database** | ❌ KHÔNG test DB | ✅ Test DB operations |
| **Test validation** | ❌ KHÔNG test (vì mock) | ✅ Test validation rules |
| **Test transaction** | ❌ KHÔNG test | ✅ Test commit/rollback |
| **Độ tin cậy** | ⚠️ Thấp (chỉ test interface) | ✅ Cao (test thật) |
| **Mục đích** | Test contract, API calls | Test business logic |

---

## 4. Khi nào dùng gì?

### Unit Test (Mock) - Dùng khi:
- ✅ Test Controller có gọi đúng Service không
- ✅ Test tham số truyền vào có đúng không
- ✅ Test số lần gọi method
- ✅ Chạy test nhanh trong CI/CD
- ✅ Test nhiều scenarios mà không cần setup DB

### Integration Test - Dùng khi:
- ✅ Test logic nghiệp vụ phức tạp
- ✅ Test validation rules
- ✅ Test database constraints (unique, foreign key)
- ✅ Test transaction handling
- ✅ Test toàn bộ flow end-to-end
- ✅ Đảm bảo code THẬT SỰ hoạt động

---

## 5. Ví dụ thực tế trong project của bạn

### CreateAccountAsync - Logic cần test:

```csharp
public async Task<CreateAccountResponse> CreateAccountAsync(CreateAccountRequest request)
{
    // ✅ Cần test: Kiểm tra account đã tồn tại chưa
    var account = await accountRepository.GetFirstAsync(...);
    if (account != null)
    {
        throw new ProjectException(ResponseType.AccountExists);
    }

    // ✅ Cần test: Tạo account với đúng thông tin
    account = new Account
    {
        AccountName = request.AccountNameCreated,
        FullName = request.FullName,
        Password = request.Password, // ⚠️ Có mã hóa không?
        RoleId = request.RoleId,
        CreatedDate = DateTime.Now,
        Status = AccountStatus.Active,
    };

    // ✅ Cần test: Transaction có commit đúng không
    await unitOfWork.BeginTransactionAsync();
    await accountRepository.CreateAsync(account);
    await unitOfWork.SaveAsync();
    await unitOfWork.CommitTransactionAsync();

    // ✅ Cần test: Exception có rollback không
    catch (Exception ex)
    {
        await unitOfWork.RollbackTransactionAsync();
        throw;
    }
}
```

### Unit Test chỉ test được:
```csharp
// ✅ Test gọi method
_mockAccountService.Verify(x => x.CreateAccountAsync(...), Times.Once);

// ✅ Test tham số
Assert.Equal("testuser", capturedRequest.AccountNameCreated);
```

### Integration Test test được:
```csharp
// ✅ Test account có tồn tại trong DB sau khi tạo
var createdAccount = await accountRepo.GetFirstAsync(...);
Assert.NotNull(createdAccount);

// ✅ Test validation trùng tên
await Assert.ThrowsAsync<ProjectException>(...);

// ✅ Test transaction rollback khi lỗi
// ✅ Test password có được mã hóa đúng không
// ✅ Test CreatedDate có được set không
```

---

## 6. Kết luận

### ❓ "Làm sao kiểm tra hàm chạy đúng hay không?"

**Trả lời:**
- **Unit Test với Mock**: KHÔNG kiểm tra hàm chạy đúng → Chỉ test interface
- **Integration Test**: Kiểm tra hàm THẬT SỰ chạy đúng → Test logic thật

### ❓ "Hay do nó auto đúng?"

**Trả lời:**
- Unit Test với Mock: **Đúng, nó "auto đúng"** vì bạn đã setup sẵn kết quả
- Integration Test: **KHÔNG auto đúng** - Nếu logic sai, test sẽ FAIL

### 🎯 Khuyến nghị cho project:

1. **Unit Test (70%)**:
   - Test nhanh, chạy mỗi lần commit
   - Test contract, API calls
   - File: `AccountServiceTest.cs` ✅ Đã có

2. **Integration Test (30%)**:
   - Test logic quan trọng
   - Test các case phức tạp
   - File: `AccountServiceIntegrationTest.cs` ✅ Đã tạo (cần setup DB)

3. **Cả hai loại đều quan trọng**:
   - Unit Test: Phát hiện lỗi interface, contract
   - Integration Test: Phát hiện lỗi logic, business rules

---

## 7. Next Steps

Để chạy Integration Test, bạn cần:

1. Setup In-Memory Database hoặc Test Database
2. Configure ServiceCollection trong constructor
3. Bỏ `[Fact(Skip = "...")]` và chạy test thật

```bash
# Chạy chỉ Unit Test (nhanh)
dotnet test --filter "FullyQualifiedName~AccountServiceTest&FullyQualifiedName!~Integration"

# Chạy chỉ Integration Test (chậm, cần DB)
dotnet test --filter "FullyQualifiedName~AccountServiceIntegrationTest"
```

