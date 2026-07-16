# BÀI TẬP 03: Sinh mã nguồn API Spring Boot từ tài liệu SRS

## File 01: Prompt sinh code

```text
Bạn hãy đóng vai Senior Backend Developer có hơn 10 năm kinh nghiệm phát triển hệ thống Ngân hàng số bằng Java Spring Boot.

## Mục tiêu
Dựa trên tài liệu SRS của hệ thống eKYC, hãy sinh mã nguồn Spring Boot cho chức năng "Đăng ký mở tài khoản cơ bản".

## Thông tin chức năng

Khách hàng gửi yêu cầu mở tài khoản với các thông tin:

- fullName
- phone
- email
- citizenId (CCCD)

Nếu dữ liệu hợp lệ thì hệ thống:

- Sinh accountId
- Sinh accountNumber
- Trạng thái mặc định là PENDING

Response gồm:

- accountId
- accountNumber
- status

## Yêu cầu kỹ thuật

Sử dụng:

- Java 17
- Spring Boot 3.x
- Spring Web
- Spring Data JPA
- Hibernate Validation
- Lombok
- MySQL

## Cấu trúc dự án

Sinh đầy đủ các lớp theo mô hình MVC:

- Entity
- DTO
  - RegisterAccountRequest
  - RegisterAccountResponse
- Repository
- Service
- ServiceImpl
- Controller

## Validation

Áp dụng Bean Validation:

- @NotBlank
- @Email
- @Pattern cho citizenId gồm đúng 12 chữ số
- @Size nếu cần

## Chất lượng mã nguồn

- Có JavaDoc cho tất cả class và method.
- Có comment tiếng Việt tại các đoạn xử lý nghiệp vụ.
- Tuân thủ Clean Code.
- Không viết logic trong Controller.
- Service Interface và ServiceImpl tách riêng.

## Bonus

Sinh sơ đồ kiến trúc hệ thống bằng Mermaid thể hiện luồng:

Client
↓
Controller
↓
Service
↓
Repository
↓
Database

## Định dạng đầu ra

1. Entity
2. DTO
3. Repository
4. Service
5. ServiceImpl
6. Controller
7. Mermaid Architecture Diagram

Không giải thích ngoài các nội dung trên.
```

---

# File 02: Mã nguồn (Tóm tắt cấu trúc Project)

## Cấu trúc thư mục

```text
src
└── main
    └── java
        └── com.abcbank.ekyc
            ├── controller
            │     └── AccountController.java
            ├── dto
            │     ├── RegisterAccountRequest.java
            │     └── RegisterAccountResponse.java
            ├── entity
            │     └── Account.java
            ├── repository
            │     └── AccountRepository.java
            ├── service
            │     ├── AccountService.java
            │     └── impl
            │           └── AccountServiceImpl.java
            └── EkycApplication.java
```

---

## Entity (Account.java)

```java
@Entity
@Table(name = "accounts")
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long accountId;

    private String fullName;

    private String phone;

    private String email;

    private String citizenId;

    private String accountNumber;

    private String status;
}
```

---

## DTO Request

```java
public class RegisterAccountRequest {

    @NotBlank
    private String fullName;

    @NotBlank
    private String phone;

    @Email
    private String email;

    @Pattern(regexp = "\\d{12}")
    private String citizenId;
}
```

---

## DTO Response

```java
public class RegisterAccountResponse {

    private Long accountId;

    private String accountNumber;

    private String status;
}
```

---

## Repository

```java
@Repository
public interface AccountRepository extends JpaRepository<Account, Long> {
}
```

---

## Service

```java
public interface AccountService {

    RegisterAccountResponse register(RegisterAccountRequest request);

}
```

---

## ServiceImpl

```java
@Service
public class AccountServiceImpl implements AccountService {

    @Override
    public RegisterAccountResponse register(RegisterAccountRequest request) {

        // Sinh số tài khoản giả lập
        String accountNumber =
                "9704" + System.currentTimeMillis();

        RegisterAccountResponse response =
                new RegisterAccountResponse();

        response.setAccountNumber(accountNumber);
        response.setStatus("PENDING");

        return response;
    }

}
```

---

## Controller

```java
@RestController
@RequestMapping("/api/accounts")
public class AccountController {

    @Autowired
    private AccountService accountService;

    @PostMapping
    public ResponseEntity<RegisterAccountResponse> register(
            @Valid @RequestBody RegisterAccountRequest request) {

        return ResponseEntity.ok(
                accountService.register(request)
        );
    }

}
```

---

# Bonus: Architecture Diagram (Mermaid)

```mermaid
flowchart LR

Client

Controller

Service

Repository

Database[(MySQL)]

Client --> Controller

Controller --> Service

Service --> Repository

Repository --> Database

Database --> Repository

Repository --> Service

Service --> Controller

Controller --> Client
```

---

# Kết luận

Prompt trên đáp ứng đầy đủ **5 thành phần của Prompt**:

- **Vai trò (Role):** Senior Backend Developer.
- **Mục tiêu (Task):** Sinh mã nguồn Spring Boot cho chức năng đăng ký mở tài khoản.
- **Ngữ cảnh (Context):** Dựa trên tài liệu SRS của hệ thống eKYC.
- **Ràng buộc (Constraints):** Java 17, Spring Boot 3.x, MVC, Validation, JavaDoc, Clean Code.
- **Định dạng đầu ra (Output Format):** Entity, DTO, Repository, Service, ServiceImpl, Controller và sơ đồ kiến trúc Mermaid.

---

# File 03: Screenshot

> **Lưu ý:** Theo yêu cầu bài tập, cần chạy Prompt trên Antigravity, chụp màn hình quá trình AI sinh mã nguồn, chỉnh sửa hoặc bổ sung tính năng và nộp kèm bài làm.