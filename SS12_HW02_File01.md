# Đóng vai Senior Business Analyst có 10 năm kinh nghiệm trong lĩnh vực FinTech/Ngân hàng số

## Nhiệm vụ
Viết tài liệu **Software Requirements Specification (SRS)** cho tính năng **eKYC** của **ABC Bank**.

---

## Ngữ cảnh
Dựa trên phân tích nghiệp vụ ở **Bài 01**, ABC Bank muốn số hóa quy trình mở tài khoản.  
Luồng cơ bản:

1. Khách hàng tải app  
2. Đăng ký thông tin cơ bản  
3. Chụp ảnh 2 mặt CCCD  
4. Quét khuôn mặt (Liveness check)  
5. Hệ thống đối chiếu dữ liệu  
6. Cấp số tài khoản tự động nếu hợp lệ  

**Mục tiêu:** “Zero manual operation” – giảm thiểu tối đa sự can thiệp của giao dịch viên.

---

## Yêu cầu AI sinh tài liệu SRS với cấu trúc chuẩn IEEE

1. **Introduction** (Purpose, Scope, Definitions)  
2. **Overall Description** (Product Perspective, User Classes, Constraints)  
3. **Specific Functional Requirements** (Đăng ký, Upload CCCD, OCR, Liveness, Kích hoạt)  
4. **Non-Functional Requirements** (Security, Performance, Availability)  
5. **Visual Diagram:** Sinh mã **Mermaid Use Case Diagram** mô tả luồng thao tác của **User** và **System**

---

## Output
Trả về tài liệu dưới dạng **Markdown**.
