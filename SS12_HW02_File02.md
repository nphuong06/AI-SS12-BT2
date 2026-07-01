# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
## ONLINE ACCOUNT OPENING VIA eKYC SYSTEM - ABC BANK

**Document Standard:** IEEE Std 830-1998  
**Author:** Senior Business Analyst (FinTech / Digital Banking Division)  
**Version:** 1.0  
**Date:** July 1, 2026  
**Status:** Draft for Review  

---

## 1. Introduction

### 1.1. Purpose
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này mô tả chi tiết các yêu cầu chức năng, phi chức năng và kiến trúc tích hợp hệ thống cho tính năng **Mở tài khoản trực tuyến ứng dụng công nghệ eKYC** trên ứng dụng Mobile Banking của ABC Bank. 

Tài liệu này đóng vai trò là cơ sở kỹ thuật và nghiệp vụ chính thống để:
* Đội ngũ phát triển phần mềm (Developers) thiết kế kiến trúc hệ thống và lập trình.
* Đội ngũ kiểm thử (QA/QC) xây dựng kịch bản kiểm thử (Test Cases) và kiểm tra chất lượng phần mềm.
* Đội ngũ vận hành (Operations/Compliance) và các đối tác bên thứ ba thống nhất phương thức tích hợp.

### 1.2. Scope
Dự án eKYC hướng tới mục tiêu tự động hóa hoàn toàn luồng nghiệp vụ mở tài khoản trực tuyến (Straight-Through Processing - STP) với nguyên tắc **"Zero Manual Operation"** (giảm thiểu tối đa sự can thiệp của giao dịch viên).

**Phạm vi hệ thống bao gồm:**
* **Mobile Frontend:** Phát triển luồng giao diện người dùng (UI/UX) trên ứng dụng di động ABC Bank (iOS và Android) bao gồm: nhập thông tin cơ bản, chụp ảnh căn cước công dân (CCCD), quét sinh trắc học khuôn mặt (Liveness Check) và hiển thị kết quả.
* **eKYC Middleware Gateway:** Hệ thống trung gian chịu trách nhiệm điều phối các API dịch vụ, tích hợp các công nghệ:
  * **OCR Engine:** Nhận diện ký tự và trích xuất dữ liệu từ ảnh chụp CCCD.
  * **Liveness Detection & Face Matching Engine:** Kiểm tra thực thể sống và so khớp khuôn mặt.
* **Tích hợp Backend:** Tích hợp với hệ thống Core Banking (tạo CIF và số tài khoản), hệ thống AML/PEP (sàng lọc danh sách đen), hệ thống SMS Gateway (gửi OTP) và hệ thống xác thực C06 (đọc chip NFC qua điện thoại).

**Phạm vi ngoài hệ thống (Out of Scope):**
* Quy trình phát hành và giao nhận thẻ vật lý tận nhà (đây là quy trình hậu cần riêng).
* Quy trình phê duyệt cấp hạn mức tín dụng trực tuyến (Digital Lending).

### 1.3. Definitions, Acronyms, and Abbreviations

| Thuật ngữ / Viết tắt | Ý nghĩa |
| :--- | :--- |
| **eKYC** | electronic Know Your Customer - Định danh khách hàng điện tử. |
| **CCCD** | Căn cước công dân (bao gồm loại CCCD mã vạch và CCCD gắn chíp). |
| **OCR** | Optical Character Recognition - Công nghệ nhận diện và bóc tách ký tự quang học. |
| **Liveness Check** | Công nghệ kiểm tra để đảm bảo khuôn mặt quét là thực thể sống (người thật), chống giả mạo. |
| **Face Matching** | Thuật toán so khớp sinh trắc học khuôn mặt để tính tỷ lệ tương đồng giữa hai hình ảnh. |
| **STP** | Straight-Through Processing - Quy trình xử lý tự động xuyên suốt không cần can thiệp thủ công. |
| **CIF** | Customer Information File - Tệp thông tin khách hàng trên hệ thống Core Banking. |
| **AML** | Anti-Money Laundering - Phòng chống rửa tiền. |
| **PEP** | Politically Exposed Person - Cá nhân có ảnh hưởng chính trị. |
| **NFC** | Near-Field Communication - Công nghệ giao tiếp trường gần dùng để đọc dữ liệu chíp trên CCCD. |
| **SBV** | State Bank of Vietnam - Ngân hàng Nhà nước Việt Nam. |
| **SLA** | Service Level Agreement - Cam kết chất lượng dịch vụ. |

---

## 2. Overall Description

### 2.1. Product Perspective
Hệ thống eKYC là một phân hệ dịch vụ mới được tích hợp vào kiến trúc Microservices hiện tại của ABC Bank. Hệ thống tương tác với nhiều thành phần nội bộ và ngoại vi để hoàn thành chu trình mở tài khoản khép kín:

```mermaid
graph TD
    subgraph Mobile Client
        App[ABC Mobile App - iOS/Android]
    end
    subgraph eKYC Gateway System
        Gateway[eKYC Middleware Gateway]
        OCR[OCR Service]
        Bio[Biometric/Liveness Service]
    end
    subgraph Internal Systems
        Core[Core Banking System]
        AML[AML/PEP System]
        SMS[SMS/Email Gateway]
    end
    subgraph External Systems
        C06[C06 National Database Gateway]
    end

    App -->|1. Requests| Gateway
    Gateway -->|2. Extract OCR| OCR
    Gateway -->|3. Verify Biometrics| Bio
    Gateway -->|4. Check Blacklist| AML
    Gateway -->|5. Verify Chip data| C06
    Gateway -->|6. Open Account| Core
    Gateway -->|7. Send Credentials| SMS
```

### 2.2. Product Functions
Các chức năng cốt lõi của sản phẩm bao gồm:
1. **Xác thực kênh đăng ký:** Gửi và xác thực mã OTP điện thoại để xác định danh tính chủ sở hữu thiết bị.
2. **Thu thập dữ liệu định danh:** Chụp ảnh CCCD 2 mặt, phát hiện lỗi chụp ảnh, kiểm tra tính toàn vẹn của giấy tờ.
3. **Trích xuất thông tin tự động:** OCR bóc tách thông tin cá nhân và cho khách hàng xác nhận lại thông tin.
4. **Xác thực sinh trắc học khuôn mặt:** Chạy thuật toán Liveness Check 3D chống giả mạo và so khớp ảnh selfie với ảnh CCCD gốc.
5. **Đọc dữ liệu chíp CCCD:** Sử dụng NFC của điện thoại để đọc và giải mã thông tin được lưu trong chíp CCCD gốc bảo mật bởi chữ ký số của Bộ Công An.
6. **Kiểm tra rủi ro tuân thủ:** Quét danh sách AML/PEP/Blacklist tự động.
7. **Khởi tạo dịch vụ tự động (STP Engine):** Tự động tạo CIF, mở tài khoản thanh toán và cấp quyền đăng nhập E-Banking.
8. **Hàng đợi Phê duyệt Ngoại lệ (Manual Fallback Queue):** Cung cấp giao diện web cho Giao dịch viên xử lý các ca cảnh báo rủi ro cận biên.

### 2.3. User Classes and Characteristics
* **Khách hàng mới (Prospect Customer):**
  * Tần suất sử dụng: Thường chỉ sử dụng 1 lần duy nhất để mở tài khoản thành công.
  * Yêu cầu: Giao diện cực kỳ trực quan, dễ hiểu, các bước quét camera nhanh chóng, thông báo lỗi rõ ràng dễ khắc phục.
* **Giao dịch viên / Kiểm soát viên (Operations/Compliance Officer):**
  * Tần suất sử dụng: Hàng ngày thông qua hệ thống Portal Back-office.
  * Trình độ chuyên môn: Đã được đào tạo về nghiệp vụ rà soát hồ sơ định danh, nhận biết dấu hiệu gian lận trực quan.
  * Yêu cầu: Giao diện hiển thị song song đầy đủ dữ liệu eKYC, hình ảnh, video liveness và lý do cảnh báo để duyệt nhanh.
* **Quản trị viên Hệ thống (System Administrator):**
  * Tần suất sử dụng: Giám sát liên tục chất lượng hệ thống.
  * Yêu cầu: Dashboard thống kê tỷ lệ STP, tỷ lệ lỗi chụp ảnh OCR, lỗi Face match, hiệu năng API và quản lý cấu hình các ngưỡng điểm (Thresholds).

### 2.4. Constraints
* **Quy định pháp lý (Regulatory Constraints):** Tuân thủ Thông tư 16/2020/TT-NHNN của Ngân hàng Nhà nước. Giới hạn giao dịch 100 triệu VND/tháng đối với tài khoản eKYC thông thường và miễn hạn mức khi được xác thực thông qua dữ liệu gốc từ chíp CCCD kết nối Bộ Công An.
* **Ràng buộc phần cứng (Hardware Constraints):** Thiết bị di động của khách hàng phải có camera tối thiểu 5 Megapixels. Tính năng đọc chíp yêu cầu thiết bị hỗ trợ kết nối NFC (iOS: iPhone 7 trở lên; Android: Thiết bị có cấu hình NFC trong phần cài đặt).
* **Ràng buộc hệ điều hành (OS Constraints):** Hỗ trợ iOS từ phiên bản 13.0 trở lên và Android từ phiên bản 8.0 trở lên.
* **Ràng buộc kết nối mạng (Network Constraints):** Do truyền tải hình ảnh chất lượng cao và luồng video liveness, băng thông mạng khuyến nghị tối thiểu là 3G/4G ổn định hoặc Wifi $\ge 2$ Mbps.

### 2.5. Assumptions and Dependencies
* **Giả định (Assumptions):** Khách hàng sử dụng CCCD thật và còn thời hạn sử dụng theo quy định của pháp luật. Khách hàng thực hiện eKYC trong điều kiện ánh sáng tự nhiên đầy đủ, không che mặt hoặc trang điểm quá đậm làm thay đổi cấu trúc khuôn mặt.
* **Phụ thuộc (Dependencies):** Sự ổn định của cổng kết nối dữ liệu quốc gia C06 và các nhà mạng viễn thông cung cấp dịch vụ SMS OTP. Nếu các dịch vụ này gặp sự cố, hệ thống không thể hoàn tất luồng đăng ký trực tuyến.

---

## 3. Specific Functional Requirements

### 3.1. Module Đăng ký thông tin ban đầu & OTP (Registration & OTP)

#### **F-REQ-REG-01: Nhập và kiểm tra Số điện thoại**
* **Mô tả:** Hệ thống cho phép người dùng nhập Số điện thoại. Hệ thống kiểm tra định dạng số điện thoại Việt Nam (10 chữ số, bắt đầu bằng các đầu số quy định) và gọi API kiểm tra chéo trên Core Banking.
* **Đầu vào (Input):** Số điện thoại người dùng nhập.
* **Xử lý (Process):**
  1. Validate định dạng số điện thoại.
  2. Truy vấn Database Core Banking xem số điện thoại đã đăng ký tài khoản nào chưa.
* **Đầu ra (Output):** 
  * Nếu hợp lệ và chưa tồn tại: Cho phép đi tiếp sang bước gửi OTP.
  * Nếu định dạng sai hoặc số điện thoại đã tồn tại: Hiển thị thông báo lỗi trên UI app.

#### **F-REQ-REG-02: Tạo và Xác thực mã OTP**
* **Mô tả:** Hệ thống sinh mã xác thực OTP ngẫu nhiên gồm 6 chữ số và gửi qua SMS. Xác minh tính hợp lệ khi người dùng nhập vào.
* **Đầu vào:** Mã OTP do người dùng nhập từ bàn phím.
* **Xử lý:**
  1. Sinh mã OTP ngẫu nhiên và đặt thời gian sống (TTL) là 120 giây.
  2. Gửi mã OTP qua SMS Gateway tới số điện thoại khách hàng đăng ký.
  3. So sánh mã khách hàng nhập với mã gốc được lưu trong bộ nhớ đệm (Redis cache).
  4. Đếm số lần nhập sai. Nếu quá 3 lần, khóa gửi OTP mới cho SĐT đó trong vòng 15 phút.
* **Đầu ra:** Cho phép chuyển sang bước chụp CCCD nếu OTP trùng khớp và còn hiệu lực.

---

### 3.2. Module Chụp ảnh & Kiểm soát chất lượng ảnh CCCD (CCCD Upload & Quality Control)

#### **F-REQ-IMG-01: Chụp ảnh CCCD 2 mặt**
* **Mô tả:** Kích hoạt camera của điện thoại và hiển thị khung hướng dẫn (Overlay) định vị để chụp mặt trước và mặt sau CCCD.
* **Đầu vào:** Ảnh chụp camera thời gian thực của người dùng.
* **Xử lý:**
  1. Hướng dẫn người dùng đưa thẻ CCCD vào đúng khung hình quy định trên màn hình app.
  2. Sử dụng thuật toán nhận diện biên của thẻ để tự động chụp khi phát hiện ảnh đã hội tụ đủ độ nét và căn chỉnh thẳng thớm.
* **Đầu ra:** File hình ảnh chất lượng cao định dạng JPEG/PNG.

#### **F-REQ-IMG-02: Kiểm soát chất lượng ảnh chụp (Image Quality Check)**
* **Mô tả:** Kiểm tra độ phân giải, độ sáng, góc chụp và tính toàn vẹn của thẻ CCCD ngay trên thiết bị trước khi tải lên máy chủ.
* **Đầu vào:** Ảnh chụp thẻ CCCD vừa được chụp.
* **Xử lý:**
  1. Kiểm tra độ sắc nét (Blur detection): Đánh giá độ nhòe ảnh bằng giải thuật Laplace.
  2. Kiểm tra lóa sáng (Glare detection): Phát hiện các vùng phản sáng mạnh làm mất thông tin chữ.
  3. Kiểm tra tính toàn vẹn: Phát hiện xem thẻ có bị cắt góc, bị che khuất một phần hay không.
* **Đầu ra:** Trả về kết quả "Hợp lệ" để tiếp tục, hoặc đưa ra cảnh báo lỗi cụ thể (ví dụ: "Ảnh bị nhòe, xin hãy giữ chắc tay và chụp lại") và yêu cầu chụp lại.

---

### 3.3. Module Nhận diện ký tự quang học (OCR Engine)

#### **F-REQ-OCR-01: Trích xuất thông tin tự động**
* **Mô tả:** Trích xuất các trường thông tin trên ảnh chụp CCCD và điền tự động vào form đăng ký.
* **Đầu vào:** 2 ảnh mặt trước và mặt sau CCCD đã đạt tiêu chuẩn chất lượng.
* **Xử lý:**
  1. Sử dụng công nghệ Deep Learning OCR để bóc tách các trường: Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Nơi thường trú, Ngày cấp, Nơi cấp, Ngày hết hạn.
  2. Xác minh định dạng các thông tin trích xuất (ví dụ: Số CCCD phải đúng 12 chữ số hợp lệ theo mã tỉnh thành).
* **Đầu ra:** Dữ liệu dạng JSON chứa thông tin chi tiết và hiển thị lên màn hình App để người dùng kiểm tra chéo, xác nhận.

#### **F-REQ-OCR-02: Phát hiện dấu hiệu giấy tờ giả mạo (Document Verification)**
* **Mô tả:** Phân tích các dấu hiệu bảo an trên thẻ CCCD để phát hiện ảnh chụp từ photocopy, chụp qua màn hình điện thoại/máy tính hoặc giấy tờ giả.
* **Đầu vào:** Ảnh gốc 2 mặt CCCD.
* **Xử lý:**
  1. Kiểm tra các hoa văn bảo an, con dấu, chữ ký trên CCCD.
  2. Phân tích vân hoa bề mặt để phát hiện hiện tượng moiré (vân lưới xuất hiện khi chụp lại qua màn hình kỹ thuật số).
* **Đầu ra:** Điểm rủi ro giấy tờ (Document Risk Score). Nếu điểm rủi ro vượt ngưỡng an toàn, hệ thống tự động đánh dấu cảnh báo hồ sơ.

---

### 3.4. Module Xác thực Sinh trắc học (Liveness Check & Face Matching)

#### **F-REQ-BIO-01: Liveness Check 3D**
* **Mô tả:** Yêu cầu người dùng quét khuôn mặt thời gian thực bằng camera trước để chứng minh là thực thể sống.
* **Đầu vào:** Luồng dữ liệu video selfie của khách hàng từ camera trước.
* **Xử lý:**
  1. Yêu cầu khách hàng di chuyển khuôn mặt theo các hướng ngẫu nhiên được định hướng bởi hệ thống (Ví dụ: Nhìn thẳng -> Quay trái $\rightarrow$ Nhìn thẳng $\rightarrow$ Chớp mắt).
  2. Thuật toán AI phân tích độ sâu của khuôn mặt, phản xạ ánh sáng trên da, chuyển động của các cơ quan để đảm bảo không phải là ảnh tĩnh, mặt nạ hoặc video giả mạo.
* **Đầu ra:** Kết quả Liveness: PASS hoặc FAIL.

#### **F-REQ-BIO-02: So khớp sinh trắc học khuôn mặt (Face Matching)**
* **Mô tả:** So so sánh đặc trưng khuôn mặt của ảnh Liveness với ảnh chân dung trích xuất từ thẻ CCCD.
* **Đầu vào:** Ảnh khuôn mặt Liveness thành công và Ảnh chân dung trích xuất từ CCCD.
* **Xử lý:**
  1. Trích xuất vectơ đặc trưng (embeddings) của hai khuôn mặt.
  2. Tính toán độ tương đồng giữa hai vectơ (Cosine Similarity).
  3. Trả về tỷ lệ trùng khớp (Similarity Score).
* **Đầu ra:** Kết quả phân loại dựa trên Business Rules:
  * **Score >= 85%:** Auto-pass (Đủ điều kiện STP).
  * **70% <= Score < 85%:** Manual Review Warning.
  * **Score < 70%:** Reject.

---

### 3.5. Module Xác thực nâng cao qua NFC (NFC Chip Verification - Tùy chọn nâng cao)

#### **F-REQ-NFC-01: Đọc dữ liệu chíp CCCD**
* **Mô tả:** Cho phép người dùng áp thẻ CCCD gắn chíp vào vùng anten NFC của điện thoại để đọc thông tin gốc đã được ký số mã hóa trong chíp.
* **Đầu vào:** Kết nối NFC và thông tin khóa bảo mật (MRZ - Machine Readable Zone được quét qua camera mặt sau CCCD).
* **Xử lý:**
  1. Hướng dẫn người dùng vị trí đặt thẻ để kích hoạt kết nối NFC.
  2. Đọc dữ liệu cá nhân lưu trong chíp (gồm ảnh chân dung chất lượng cao và thông tin chữ).
  3. Xác thực tính hợp lệ của chữ ký số (CA Signature) được ký bởi Bộ Công An để chứng minh thông tin trong chíp không bị chỉnh sửa.
* **Đầu ra:** Thông tin định danh gốc có độ tin cậy tuyệt đối và ảnh thẻ chất lượng cao (không bị vỡ/nhiễu chữ).

---

### 3.6. Module Tích hợp tạo CIF và Tài khoản (Core Banking & Activation)

#### **F-REQ-STP-01: Đánh giá STP và Tự động cấp CIF/Số tài khoản**
* **Mô tả:** Tổng hợp dữ liệu từ các bước định danh, nếu tất cả điều kiện đều đạt chuẩn phê duyệt tự động (STP) thì tiến hành tạo tài khoản ngay lập tức.
* **Đầu vào:** Dữ liệu khách hàng OCR, ảnh khuôn mặt, điểm Face Match, kết quả AML check "Clean".
* **Xử lý:**
  1. Thực hiện kiểm tra trùng lặp (Double check): Đảm bảo số định danh CCCD chưa từng đăng ký CIF tại ABC Bank.
  2. Chạy API tạo mã CIF trên hệ thống Core Banking.
  3. Gọi API sinh số tài khoản thanh toán tự động theo quy tắc định trước của ngân hàng.
  4. Gán hạn mức tài khoản dựa trên phương thức xác thực:
     * eKYC thông thường: Hạn mức giao dịch tối đa 100 triệu VND/tháng.
     * eKYC qua xác thực NFC chíp thành công: Không giới hạn hạn mức giao dịch trực tuyến (theo chính sách hạn mức chuẩn).
* **Đầu ra:** Số tài khoản thanh toán mới được kích hoạt trên hệ thống Core Banking.

#### **F-REQ-STP-02: Kích hoạt E-banking & Gửi thông báo**
* **Mô tả:** Tự động kích hoạt dịch vụ Ngân hàng điện tử trên điện thoại và gửi thông tin tài khoản cho khách hàng.
* **Xử lý:**
  1. Kích hoạt trạng thái hoạt động của tài khoản Mobile Banking mới trên hệ thống.
  2. Gửi SMS thông báo số tài khoản và Email chứa thông tin hướng dẫn đăng nhập kèm mật khẩu khởi tạo lần đầu cho khách hàng.
* **Đầu ra:** Giao diện app hiển thị màn hình mở tài khoản thành công kèm số tài khoản mới. Khách hàng nhận được tin nhắn SMS mật khẩu.

---

### 3.7. Module Xử lý ngoại lệ thủ công (Manual Fallback Queue Portal)

#### **F-REQ-MAN-01: Đẩy hồ sơ nghi vấn vào Hàng đợi rà soát**
* **Mô tả:** Đối với các hồ sơ không đạt chuẩn STP nhưng nằm trong phạm vi cho phép phê duyệt thủ công, hệ thống tự động đẩy thông tin vào màn hình duyệt của Giao dịch viên.
* **Xử lý:**
  1. Lưu trữ toàn bộ hồ sơ eKYC (ảnh CCCD, ảnh selfie, video liveness, các chỉ số đánh giá của hệ thống) vào CSDL tạm thời.
  2. Đổi trạng thái hồ sơ thành `PENDING_MANUAL_REVIEW`.
  3. Đẩy hồ sơ vào hàng đợi (Queue) phân bổ theo thuật toán Round-Robin hoặc FIFO cho các Giao dịch viên đang hoạt động trên hệ thống Portal.

#### **F-REQ-MAN-02: Phê duyệt / Từ chối hồ sơ trên Portal**
* **Mô tả:** Cho phép Giao dịch viên xem chi tiết hồ sơ nghi vấn, đối chiếu trực quan bằng mắt thường và đưa ra quyết định Duyệt hoặc Từ chối.
* **Đầu vào:** Thao tác "Approve" hoặc "Reject" kèm lý do của Giao dịch viên trên Portal.
* **Xử lý:**
  * **Nếu Approve:** Gọi các API Core Banking để tạo CIF và số tài khoản tự động (Tương tự F-REQ-STP-01 và F-REQ-STP-02).
  * **Nếu Reject:** Cập nhật trạng thái hồ sơ thành `REJECTED`, khóa đăng ký của SĐT/CCCD này trong phiên hiện tại, tự động gửi SMS thông báo từ chối kèm lý do được chọn đến khách hàng.

---

## 4. Non-Functional Requirements

### 4.1. Security Requirements
* **N-REQ-SEC-01 (Mã hóa đường truyền):** Tất cả dữ liệu truyền qua mạng giữa Mobile App và API Gateway phải được bảo vệ bằng giao thức HTTPS với chuẩn mã hóa TLS 1.3 và cơ chế **SSL Pinning** trên App di động để chống tấn công nghe lén (Man-in-the-middle).
* **N-REQ-SEC-02 (Mã hóa lưu trữ):** Dữ liệu nhạy cảm của khách hàng (Sinh trắc học khuôn mặt, số CCCD, ảnh chụp chân dung và giấy tờ) lưu trữ trong cơ sở dữ liệu phải được mã hóa bằng thuật toán đối xứng AES-256. Khóa mã hóa phải được lưu trữ riêng biệt trong mô-đun bảo mật phần cứng (HSM).
* **N-REQ-SEC-03 (Bảo vệ dữ liệu cá nhân - Decree 13/2023/NĐ-CP):** 
  * Ứng dụng di động không được phép lưu trữ hình ảnh CCCD hoặc video liveness trong thư viện ảnh của điện thoại hoặc bộ nhớ tạm (Cache/Local Storage) sau khi phiên đăng ký kết thúc.
  * Hệ thống phải tự động ẩn (masking) các thông tin nhạy cảm của khách hàng trên giao diện quản trị Portal (ví dụ: chỉ hiển thị 4 số cuối của CCCD dạng `xxxxxx1234`), ngoại trừ khi có quyền truy cập đặc biệt phục vụ thanh tra.
* **N-REQ-SEC-04 (Tokenization):** Toàn bộ các API giao tiếp nội bộ giữa API Gateway, eKYC Engine và Core Banking phải được xác thực thông qua cơ chế JWT (JSON Web Token) có thời hạn sống ngắn (tối đa 5 phút) và được ký số bằng chữ ký số nội bộ.

### 4.2. Performance Requirements
* **N-REQ-PER-01 (Thời gian phản hồi API):**
  * Thời gian phản hồi của API xử lý và trích xuất dữ liệu OCR: **$\le$ 2.0 giây**.
  * Thời gian phản hồi của API Liveness Check và Face Matching: **$\le$ 3.0 giây**.
  * Thời gian hoàn thành trọn vẹn luồng STP (từ lúc nhấn nút xác nhận đến khi nhận thông báo mở tài khoản): **$\le$ 10.0 giây**.
* **N-REQ-PER-02 (Khả năng chịu tải - Throughput):**
  * Hệ thống phải đáp ứng khả năng chịu tải liên tục tối thiểu **200 TPS** (Transactions Per Second).
  * Hệ thống phải có khả năng tự động mở rộng tài nguyên (Auto-scaling) trên hạ tầng Cloud/Kubernetes để đáp ứng tải đỉnh lên tới **1000 TPS** mà không làm gián đoạn dịch vụ hoặc tăng tỷ lệ lỗi quá 1%.

### 4.3. Availability & Reliability Requirements
* **N-REQ-AVA-01 (Uptime):** Hệ thống eKYC phải đảm bảo hoạt động liên tục 24/7 với độ sẵn sàng tối thiểu **99.95%** mỗi tháng (tương đương tổng thời gian dừng hệ thống không mong muốn không quá 22 phút/tháng).
* **N-REQ-AVA-02 (Sao lưu dữ liệu - Backup & Recovery):**
  * Hệ thống áp dụng mô hình kiến trúc đa vùng hoạt động (Active-Active) trên hai trung tâm dữ liệu độc lập (DC và DR).
  * Dữ liệu hồ sơ khách hàng phải được đồng bộ hóa thời gian thực (Real-time replication). Thời gian khôi phục dịch vụ tối đa khi có sự cố thảm họa (RTO) là **30 phút** và mức độ mất dữ liệu tối đa chấp nhận được (RPO) là **0 giây** cho các dữ liệu đã hoàn thành lưu giữ.

### 4.4. Usability & Compatibility Requirements
* **N-REQ-USA-01 (Khả năng tương thích thiết bị):** 
  * Ứng dụng eKYC phải hoạt động mượt mà trên 98% các dòng máy điện thoại thông minh phổ biến tại Việt Nam.
  * Tương thích hoàn toàn với hệ điều hành iOS từ phiên bản 13.0 trở lên và Android từ phiên bản 8.0 trở lên.
* **N-REQ-USA-02 (Độ bao phủ mạng di động):** Giải thuật nén hình ảnh tự động phải được tích hợp trên SDK Mobile App để giảm kích thước ảnh xuống dưới 300KB trước khi tải lên máy chủ, nhằm đảm bảo hệ thống eKYC vẫn hoạt động tốt trong điều kiện kết nối mạng yếu (3G chỉ có 2 vạch sóng).

---

## 5. Visual Diagram (Sơ đồ Use Case Hệ thống)

Dưới đây là sơ đồ Use Case mô tả luồng tương tác giữa Khách hàng mới (Prospect Customer), Giao dịch viên (Operations Officer) và các phân hệ hệ thống eKYC, Core Banking, AML, C06:

```mermaid
usecaseDiagram
    actor Customer as "Khách hàng mới"
    actor Officer as "Giao dịch viên (Ops)"
    
    rectangle "eKYC System Boundary - ABC Bank" {
        usecase UC1 as "Đăng ký SĐT & Xác thực OTP"
        usecase UC2 as "Chụp ảnh CCCD & OCR"
        usecase UC3 as "Quét khuôn mặt (Liveness)"
        usecase UC4 as "Xác thực NFC chip CCCD"
        usecase UC5 as "Tự động cấp CIF & Tài khoản (STP)"
        usecase UC6 as "Rà soát & Phê duyệt thủ công"
        usecase UC7 as "Xem danh sách hồ sơ nghi vấn"
    }
    
    actor eKYC_Engine as "Hệ thống eKYC Engine"
    actor Core_Bank as "Hệ thống Core Banking"
    actor AML_Sys as "Hệ thống AML/Blacklist"
    actor C06_Sys as "Cổng Quốc gia C06/NFC"

    %% Tương tác của Khách hàng
    Customer --> UC1
    Customer --> UC2
    Customer --> UC3
    Customer --> UC4
    
    %% Mở rộng và quan hệ giữa các Use case
    UC2 .> UC3 : <<precedes>>
    UC3 .> UC5 : <<includes>>
    UC4 .> UC5 : <<includes>>
    UC3 ..> UC6 : <<extend (Nếu match score cận biên)>>
    
    %% Tương tác của Giao dịch viên
    Officer --> UC7
    Officer --> UC6
    
    %% Liên kết với các Hệ thống hỗ trợ
    UC2 --> eKYC_Engine : "Bóc tách ký tự OCR"
    UC3 --> eKYC_Engine : "So khớp & Liveness"
    UC4 --> C06_Sys : "Đối chiếu dữ liệu chíp"
    UC5 --> Core_Bank : "Tạo CIF/Tài khoản"
    UC5 --> AML_Sys : "Kiểm tra danh sách đen"
    UC6 --> Core_Bank : "Kích hoạt CIF thủ công"
```
