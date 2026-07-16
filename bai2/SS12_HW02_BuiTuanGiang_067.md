# BÀI TẬP 02: Xây dựng tài liệu Đặc tả phần mềm (SRS) cho tính năng eKYC

## File 01: Prompt tạo tài liệu SRS

```text
Bạn hãy đóng vai Senior Business Analyst (BA) có hơn 10 năm kinh nghiệm trong lĩnh vực FinTech và Ngân hàng số.

## Mục tiêu
Dựa trên kết quả phân tích nghiệp vụ của hệ thống eKYC (ABC Bank), hãy xây dựng tài liệu Software Requirements Specification (SRS) theo chuẩn IEEE để bàn giao cho đội Development và QA.

## Bối cảnh
ABC Bank triển khai hệ thống mở tài khoản trực tuyến (eKYC) với mục tiêu "Zero Manual Operation". Quy trình gồm:
1. Khách hàng tải ứng dụng.
2. Đăng ký thông tin cá nhân.
3. Chụp ảnh mặt trước và mặt sau CCCD.
4. OCR đọc dữ liệu từ CCCD.
5. Thực hiện Liveness Check.
6. Đối chiếu khuôn mặt với CCCD.
7. Kiểm tra thông tin khách hàng.
8. Tự động cấp số tài khoản nếu hợp lệ.
9. Gửi thông báo kết quả.

## Yêu cầu
Hãy tạo tài liệu SRS với cấu trúc:

1. Introduction
   - Purpose
   - Scope
   - Definitions & Acronyms

2. Overall Description
   - Product Perspective
   - User Classes and Characteristics
   - Constraints

3. Specific Functional Requirements
   - Đăng ký tài khoản
   - Upload & OCR CCCD
   - Xác thực khuôn mặt
   - Kích hoạt tài khoản

4. Non-Functional Requirements
   - Security
   - Performance
   - Availability

5. Visual Diagram
   - Sinh mã Mermaid Use Case Diagram.

## Ràng buộc
- Viết theo chuẩn IEEE SRS.
- Trình bày bằng Markdown.
- Sử dụng bảng khi phù hợp.
- Mermaid phải chạy được.
- Nội dung chuyên nghiệp.
```

---

# File 02: Tài liệu SRS

# Software Requirements Specification (SRS)

## Hệ thống mở tài khoản trực tuyến eKYC – ABC Bank

---

# 1. Introduction

## 1.1 Purpose

Tài liệu này mô tả các yêu cầu chức năng và phi chức năng của hệ thống eKYC nhằm hỗ trợ đội Development và QA trong quá trình thiết kế, phát triển và kiểm thử.

---

## 1.2 Scope

Hệ thống cho phép khách hàng mở tài khoản ngân hàng trực tuyến mà không cần đến quầy giao dịch.

Các chức năng chính:

- Đăng ký tài khoản.
- Chụp CCCD.
- OCR nhận diện thông tin.
- Xác thực khuôn mặt.
- Cấp số tài khoản tự động.
- Gửi thông báo kết quả.

---

## 1.3 Definitions & Acronyms

| Thuật ngữ | Ý nghĩa |
|------------|----------|
| eKYC | Electronic Know Your Customer |
| OCR | Optical Character Recognition |
| Liveness Check | Kiểm tra khuôn mặt thật |
| CCCD | Căn cước công dân |
| API | Application Programming Interface |
| JWT | JSON Web Token |

---

# 2. Overall Description

## 2.1 Product Perspective

Hệ thống eKYC là một thành phần của nền tảng Ngân hàng số ABC Bank, tích hợp với Mobile App, OCR Service, Face Recognition Service và Core Banking để tự động hóa quy trình mở tài khoản.

---

## 2.2 User Classes and Characteristics

| Người dùng | Đặc điểm |
|-------------|-----------|
| Khách hàng | Đăng ký mở tài khoản trực tuyến |
| Quản trị viên | Theo dõi và quản lý hệ thống |
| Core Banking | Sinh số tài khoản |
| OCR Service | Nhận diện thông tin CCCD |
| Face Recognition | Đối chiếu khuôn mặt |

---

## 2.3 Constraints

- Tuân thủ quy định pháp luật về eKYC.
- CCCD phải còn hiệu lực.
- Hệ thống sử dụng HTTPS/TLS.
- Dữ liệu được mã hóa AES-256.
- Face Matching tối thiểu 95%.

---

# 3. Specific Functional Requirements

## FR01 – Đăng ký tài khoản

- Nhập thông tin cá nhân.
- Kiểm tra dữ liệu bắt buộc.
- Gửi yêu cầu xác thực.

---

## FR02 – Upload & OCR CCCD

- Chụp mặt trước CCCD.
- Chụp mặt sau CCCD.
- OCR đọc thông tin.
- Hiển thị kết quả để xác nhận.

---

## FR03 – Xác thực khuôn mặt

- Thực hiện Liveness Check.
- So khớp khuôn mặt với ảnh trên CCCD.
- Trả kết quả xác thực.

---

## FR04 – Kích hoạt tài khoản

- Kiểm tra toàn bộ điều kiện.
- Sinh số tài khoản.
- Kích hoạt tài khoản.
- Gửi thông báo thành công.

---

# 4. Non-Functional Requirements

## Security

- Mã hóa dữ liệu AES-256.
- HTTPS/TLS cho mọi kết nối.
- JWT Authentication.
- Audit Log.
- Không lưu ảnh gốc sau khi hoàn tất xác thực.

---

## Performance

- OCR ≤ 3 giây.
- Face Verification ≤ 5 giây.
- API Response ≤ 2 giây (trong điều kiện bình thường).
- Hỗ trợ tối thiểu 10.000 người dùng đồng thời.

---

## Availability

- Uptime ≥ 99.9%.
- Tự động giám sát và khôi phục dịch vụ.
- Hỗ trợ sao lưu và phục hồi dữ liệu.

---

# 5. Visual Diagram

## Mermaid Use Case Diagram

```mermaid
flowchart LR

Customer((Customer))

App[Mobile App]
OCR[OCR Service]
Face[Face Recognition]
Core[Core Banking]

Customer --> App

App --> Register[Đăng ký tài khoản]

Register --> Upload[Upload CCCD]

Upload --> OCR

OCR --> Face

Face --> Verify[Xác thực thông tin]

Verify --> Core

Core --> Account[Tạo số tài khoản]

Account --> Notify[Thông báo kết quả]

Notify --> Customer
```

---

# Kết luận

Tài liệu SRS trên được xây dựng theo cấu trúc chuẩn IEEE, bao gồm:

- Introduction
- Overall Description
- Specific Functional Requirements
- Non-Functional Requirements
- Visual Diagram (Mermaid)

Đây là cơ sở để đội Development và QA triển khai hệ thống eKYC của ABC Bank.

---

# File 03: Screenshot

> **Lưu ý:** Theo yêu cầu bài tập, cần chạy Prompt trên Antigravity, sau đó chụp màn hình (Screenshot) quá trình làm việc và nộp kèm cùng tài liệu SRS (PDF/DOCX có sơ đồ Mermaid đã render thành ảnh).