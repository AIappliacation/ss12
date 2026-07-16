# BÀI TẬP 04: Sinh Test Case và dữ liệu kiểm thử tự động (Mock Data)

## File 01: Prompt sử dụng

```text
Bạn hãy đóng vai Senior QA Engineer kiêm Java Test Automation Engineer có hơn 10 năm kinh nghiệm kiểm thử hệ thống Ngân hàng số.

## Mục tiêu
Dựa trên chức năng "Đăng ký mở tài khoản" của hệ thống eKYC (Spring Boot), hãy tự động tạo tài liệu kiểm thử, dữ liệu kiểm thử và mã nguồn Unit Test.

## Thông tin đầu vào

API đăng ký tài khoản nhận Request gồm:

- fullName
- phone
- email
- citizenId

Các ràng buộc:

- fullName: Không được để trống.
- phone: Đúng định dạng số điện thoại Việt Nam.
- email: Đúng định dạng Email.
- citizenId: Gồm đúng 12 chữ số và không được trùng.

Response:

- accountId
- accountNumber
- status

## Yêu cầu

### Phần 1

Sinh Test Case theo bảng gồm:

- Test ID
- Test Type
- Input
- Expected Result

Bao gồm:

- Positive Test Case
- Negative Test Case
- Boundary Test Case

### Phần 2

Sinh 50 dòng Mock Data định dạng CSV.

Yêu cầu:

- Họ tên Việt Nam.
- Email hợp lệ.
- Đầu số điện thoại Việt Nam.
- CCCD gồm đúng 12 chữ số.
- Không trùng dữ liệu.

### Phần 3

Sinh mã nguồn:

- Java 17
- JUnit 5
- Mockito

Viết Unit Test cho:

- Service
- Controller

Kiểm thử:

- Đăng ký thành công.
- Thiếu dữ liệu.
- Email sai định dạng.
- CCCD sai định dạng.
- CCCD trùng.
- Exception.

## Định dạng đầu ra

1. Bảng Test Case.
2. File CSV.
3. Java Unit Test.

Không giải thích ngoài các nội dung trên.
```

---

# File 02: Bảng Test Case

| Test ID | Test Type | Input | Expected Result |
|----------|-----------|-------|-----------------|
| TC01 | Positive | Dữ liệu hợp lệ | Đăng ký thành công (PENDING) |
| TC02 | Positive | Email hợp lệ, CCCD hợp lệ | Thành công |
| TC03 | Negative | fullName rỗng | Báo lỗi @NotBlank |
| TC04 | Negative | Email sai định dạng | Báo lỗi @Email |
| TC05 | Negative | Phone sai định dạng | Báo lỗi Validation |
| TC06 | Negative | CCCD ít hơn 12 số | Báo lỗi Validation |
| TC07 | Negative | CCCD nhiều hơn 12 số | Báo lỗi Validation |
| TC08 | Negative | CCCD chứa ký tự | Báo lỗi Validation |
| TC09 | Negative | CCCD trùng | Không cho đăng ký |
| TC10 | Boundary | fullName = 1 ký tự | Kiểm tra hợp lệ theo yêu cầu |
| TC11 | Boundary | fullName = 255 ký tự | Xử lý đúng giới hạn |
| TC12 | Boundary | phone = 10 số | Hợp lệ |
| TC13 | Boundary | phone = 9 số | Không hợp lệ |
| TC14 | Boundary | citizenId = 12 số | Hợp lệ |
| TC15 | Boundary | citizenId = 13 số | Không hợp lệ |

---

# File 03: mock_customers.csv (Mẫu)

```csv
fullName,phone,email,citizenId
Nguyen Van An,0912345678,an01@gmail.com,001234567890
Tran Thi Bich,0987654321,bich02@gmail.com,001234567891
Le Van Cuong,0901234567,cuong03@gmail.com,001234567892
Pham Thi Dao,0934567890,dao04@gmail.com,001234567893
Hoang Minh Duc,0971234567,duc05@gmail.com,001234567894
...
(Tiếp tục đến đủ 50 dòng dữ liệu)
```

> **Lưu ý:** Trong bài nộp thực tế, tạo đầy đủ **50 dòng dữ liệu** và lưu thành file **`mock_customers.csv`**.

---

# File 04: Mã nguồn JUnit Test

```java
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository repository;

    @InjectMocks
    private AccountServiceImpl service;

    @Test
    void shouldRegisterSuccessfully() {

        RegisterAccountRequest request =
                new RegisterAccountRequest();

        request.setFullName("Nguyen Van A");
        request.setPhone("0912345678");
        request.setEmail("a@gmail.com");
        request.setCitizenId("001234567890");

        RegisterAccountResponse response =
                service.register(request);

        assertNotNull(response);
        assertEquals("PENDING", response.getStatus());
    }

    @Test
    void shouldRejectInvalidCitizenId() {

        RegisterAccountRequest request =
                new RegisterAccountRequest();

        request.setCitizenId("123");

        assertThrows(Exception.class,
                () -> service.register(request));
    }

}
```

### Controller Test (MockMvc)

```java
@WebMvcTest(AccountController.class)
class AccountControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private AccountService accountService;

    @Test
    void shouldReturn200WhenRequestValid() throws Exception {

        mockMvc.perform(post("/api/accounts")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                {
                  "fullName":"Nguyen Van A",
                  "phone":"0912345678",
                  "email":"a@gmail.com",
                  "citizenId":"001234567890"
                }
                """))
                .andExpect(status().isOk());
    }

}
```

---

# Kết luận

Prompt trên áp dụng đầy đủ **5 thành phần của Prompt**:

- **Vai trò (Role):** Senior QA Engineer kiêm Java Test Automation Engineer.
- **Mục tiêu (Task):** Sinh Test Case, Mock Data và Unit Test.
- **Ngữ cảnh (Context):** API đăng ký tài khoản của hệ thống eKYC.
- **Ràng buộc (Constraints):** Java 17, JUnit 5, Mockito, dữ liệu chuẩn Việt Nam, kiểm thử đầy đủ các trường hợp.
- **Định dạng đầu ra (Output Format):** Bảng Test Case, file CSV và mã nguồn Java.

> **Lưu ý khi nộp bài:**
> - **File 01:** Prompt (`prompt.txt`)
> - **File 02:** Bảng Test Case (`TestCase.md` hoặc `.xlsx`)
> - **File 03:** File dữ liệu `mock_customers.csv` (50 dòng)
> - **File 04:** Mã nguồn JUnit Test (`AccountServiceTest.java`, `AccountControllerTest.java`)