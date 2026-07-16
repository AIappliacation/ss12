# BÀI TẬP 01: Phân tích yêu cầu nghiệp vụ mở tài khoản ngân hàng trực tuyến (eKYC) bằng Prompt

## File 01: Prompt sử dụng

```text
Bạn hãy đóng vai một Senior Business Analyst (BA) có hơn 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số.

## Mục tiêu

Phân tích yêu cầu nghiệp vụ của hệ thống mở tài khoản ngân hàng trực tuyến (eKYC) và tạo ra đầy đủ các tài liệu phục vụ giai đoạn phân tích hệ thống.

## Bối cảnh dự án

Ngân hàng số ABC Bank muốn số hóa hoàn toàn quy trình mở tài khoản. Khách hàng không cần đến quầy giao dịch mà có thể mở tài khoản trực tuyến thông qua ứng dụng di động.

Luồng nghiệp vụ:

1. Khách hàng tải ứng dụng.
2. Đăng ký thông tin cá nhân.
3. Chụp ảnh mặt trước CCCD.
4. Chụp ảnh mặt sau CCCD.
5. Thực hiện quét khuôn mặt (Liveness Check).
6. Hệ thống OCR đọc thông tin trên CCCD.
7. Hệ thống đối chiếu khuôn mặt với ảnh CCCD.
8. Kiểm tra dữ liệu khách hàng.
9. Nếu hợp lệ thì tự động cấp số tài khoản.
10. Thông báo kết quả cho khách hàng.

Mục tiêu của ngân hàng:

Zero Manual Operation.

Giảm tối đa sự can thiệp của giao dịch viên.

## Yêu cầu phân tích

Hãy phân tích hệ thống và trình bày theo các mục sau:

1. Actors
2. Business Flow
3. Functional Requirements
4. Non-Functional Requirements
5. Assumptions
6. Business Rules

Sau đó tiếp tục sinh:

7. User Stories theo mẫu:

As a ...
I want ...
So that ...

8. Danh sách Use Case.

## Ràng buộc

- Trình bày theo Markdown.
- Nội dung chuyên nghiệp theo chuẩn Business Analyst.
- Phân tích rõ ràng.
- Không bỏ sót yêu cầu.
- Có đánh số thứ tự.
- Sử dụng bảng khi phù hợp.
```

---

# File 02: Kết quả phân tích nghiệp vụ

# 1. Actors

| Actor | Vai trò |
|---------|----------|
| Khách hàng | Đăng ký mở tài khoản |
| Hệ thống Mobile App | Thu thập thông tin |
| Hệ thống OCR | Đọc dữ liệu từ CCCD |
| Hệ thống Face Recognition | Đối chiếu khuôn mặt |
| Core Banking | Cấp số tài khoản |
| SMS/Email Service | Gửi thông báo |
| Admin | Quản trị hệ thống |

---

# 2. Business Flow

1. Khách hàng tải ứng dụng.
2. Đăng ký tài khoản.
3. Nhập thông tin cá nhân.
4. Chụp mặt trước CCCD.
5. Chụp mặt sau CCCD.
6. OCR đọc dữ liệu.
7. Quét khuôn mặt (Liveness Check).
8. So khớp khuôn mặt.
9. Kiểm tra trùng lặp khách hàng.
10. Kiểm tra blacklist.
11. Tạo CIF.
12. Sinh số tài khoản.
13. Gửi thông báo thành công.
14. Kích hoạt tài khoản.

---

# 3. Functional Requirements

## FR01

Khách hàng đăng ký tài khoản.

## FR02

Nhập thông tin cá nhân.

## FR03

Tải ảnh CCCD.

## FR04

OCR nhận diện thông tin.

## FR05

Liveness Detection.

## FR06

Face Matching.

## FR07

Kiểm tra dữ liệu.

## FR08

Kiểm tra khách hàng đã tồn tại.

## FR09

Sinh số tài khoản.

## FR10

Thông báo kết quả.

---

# 4. Non-Functional Requirements

## Bảo mật

- Mã hóa dữ liệu AES-256.
- Giao tiếp HTTPS/TLS.
- JWT Authentication.
- MFA cho Admin.

## Hiệu năng

- Thời gian OCR dưới 3 giây.
- Thời gian xác thực dưới 5 giây.
- Hỗ trợ tối thiểu 10.000 người dùng đồng thời.

## Tính sẵn sàng

- Uptime ≥ 99.9%.

## Khả năng mở rộng

- Hỗ trợ Microservices.
- Horizontal Scaling.

## Ghi log

- Audit Log đầy đủ.
- Theo dõi lịch sử thao tác.

---

# 5. Assumptions

- Khách hàng có CCCD hợp lệ.
- Thiết bị có camera.
- Có kết nối Internet.
- OCR hoạt động ổn định.
- Face Recognition đạt độ chính xác cao.

---

# 6. Business Rules

- Khách hàng phải từ 18 tuổi.
- CCCD còn hiệu lực.
- Face Matching ≥ 95%.
- Liveness Check phải thành công.
- Không nằm trong Blacklist.
- Một CCCD chỉ được mở một tài khoản.
- Nếu xác thực thành công thì hệ thống tự động cấp số tài khoản.

---

# 7. User Stories

### US01

As a customer

I want to register online

So that I can open a bank account without visiting a branch.

---

### US02

As a customer

I want to upload my ID card

So that the system can verify my identity.

---

### US03

As a customer

I want to perform facial verification

So that my identity can be authenticated securely.

---

### US04

As an administrator

I want to monitor eKYC requests

So that I can manage system operations effectively.

---

### US05

As a banking system

I want to generate account numbers automatically

So that manual processing is eliminated.

---

# 8. Use Cases

| ID | Use Case |
|-----|-----------|
| UC01 | Đăng ký tài khoản |
| UC02 | Nhập thông tin cá nhân |
| UC03 | Chụp CCCD |
| UC04 | OCR thông tin CCCD |
| UC05 | Quét khuôn mặt |
| UC06 | Face Matching |
| UC07 | Kiểm tra dữ liệu |
| UC08 | Kiểm tra Blacklist |
| UC09 | Sinh số tài khoản |
| UC10 | Gửi thông báo kết quả |
| UC11 | Đăng nhập |
| UC12 | Quản lý người dùng |

---

# Kết luận

Prompt trên áp dụng đầy đủ **5 thành phần của Prompt**:

- **Vai trò (Role):** Senior Business Analyst.
- **Mục tiêu (Task):** Phân tích hệ thống eKYC.
- **Ngữ cảnh (Context):** Dự án ngân hàng số ABC Bank.
- **Ràng buộc (Constraints):** Phân tích đầy đủ Actors, Business Flow, FR, NFR, Business Rules, User Stories và Use Cases.
- **Định dạng đầu ra (Output Format):** Markdown có bảng và đánh số rõ ràng.

---

# File 03: Screenshot

> **Lưu ý:** File này cần tự thực hiện bằng cách chạy Prompt trên Antigravity, sau đó chụp màn hình (Screenshot) cuộc hội thoại và nộp kèm theo bài làm theo yêu cầu của giảng viên.