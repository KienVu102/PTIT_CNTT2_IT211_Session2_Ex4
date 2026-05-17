# BÀI TẬP 4: BÁO CÁO PHÂN TÍCH KIẾN TRÚC TÍCH HỢP - SOAP VS REST

## Phần 1 - Phân tích logic và Đề xuất Kiến trúc

### 1. Bảng so sánh đặc tính kỹ thuật cốt lõi

| Đặc tính kỹ thuật | SOAP (Simple Object Access Protocol) | REST (Representational State Transfer) |
| :--- | :--- | :--- |
| **Định dạng dữ liệu** | Chỉ hỗ trợ duy nhất **XML** (Cấu trúc chặt chẽ với Envelope, Header, Body). | Hỗ trợ đa dạng: **JSON**, XML, Plain Text, HTML (Thường dùng JSON). |
| **Giao thức truyền tải** | Độc lập: Chạy trên HTTP, HTTPS, SMTP, FTP, JMS,... | Phụ thuộc hoàn toàn vào **HTTP/HTTPS**. |
| **Tính trạng thái** | Mặc định là **Stateful** (Hoặc Stateless tùy cấu hình). | Hoàn toàn **Stateless** (Không lưu trạng thái phiên làm việc). |
| **Tiêu chuẩn Bảo mật** | **WS-Security** (Bảo mật cấp độ thông điệp, mã hóa từng phần XML). | **Transport Layer Security (TLS/HTTPS)** kết hợp Token-based (JWT, OAuth2). |
| **Tính toàn vẹn giao dịch**| Hỗ trợ **ACID** qua tiêu chuẩn **WS-AtomicTransaction** (Giao dịch phân tán). | Không hỗ trợ sẵn ACID phân tán. Phải tự triển khai (Saga Pattern, 2PC). |
| **Hợp đồng ràng buộc** | Bắt buộc phải có file **WSDL** để định nghĩa cấu trúc hàm và dữ liệu. | Không bắt buộc (Có thể dùng OpenAPI/Swagger để làm tài liệu). |

---

### 2. Đề xuất kiến trúc cho từng mảng hệ thống

#### A. Hệ thống Core Banking cũ (Legacy System) $\rightarrow$ Đề xuất sử dụng: **SOAP**
* **Lý do về Bảo mật:** Core Banking yêu cầu tính bảo mật ở cấp độ cao nhất. SOAP hỗ trợ **WS-Security**, cho phép mã hóa và ký số trực tiếp trên từng phần tử của thông điệp XML (Message-level security). Điều này đảm bảo dữ liệu tài chính không bị ghi đè hay rò rỉ ngay cả khi đi qua các cổng trung gian (Proxy/Gateway) trước khi tới đích.
* **Lý do về Tính toàn vẹn dữ liệu (ACID):** Các giao dịch ngân hàng phân tán (ví dụ: Chuyển tiền giữa hai tài khoản thuộc hai chi nhánh khác nhau) đòi hỏi tính toàn vẹn tuyệt đối – hoặc thành công hết hoặc hủy bỏ hết. SOAP tích hợp sẵn chuẩn **WS-AtomicTransaction**, hỗ trợ cơ chế Single/Two-Phase Commit giúp bảo đảm tính nhất quán dữ liệu ở mức hệ thống cốt lõi mà REST không thể tự động xử lý.
* **Lý do về Tính chặt chẽ:** Việc bắt buộc sử dụng hợp đồng **WSDL** giúp quy định nghiêm ngặt cấu trúc dữ liệu đầu vào/đầu ra, giảm thiểu tối đa sai sót do các hệ thống tích hợp truyền sai kiểu dữ liệu.

#### B. Hệ thống Microservices mới (Mobile/Web Apps) $\rightarrow$ Đề xuất sử dụng: **REST**
* **Lý do về Hiệu suất và Tốc độ:** REST sử dụng chủ yếu định dạng **JSON** với dung lượng payload cực kỳ nhẹ so với cấu trúc XML cồng kềnh (đầy đủ Envelope/Header) của SOAP. Điều này giúp tối ưu hóa băng thông mạng, tăng tốc độ phản hồi cho ứng dụng di động và giảm tải tài nguyên phần cứng (CPU/RAM) khi phải xử lý hàng triệu request đồng thời.
* **Lý do về Khả năng mở rộng (Scalability):** Nhờ tính chất **Stateless**, mỗi request gửi lên REST API độc lập hoàn toàn và chứa đầy đủ thông tin để Server xử lý. Hệ thống có thể dễ dàng nhân bản thêm các service mới đằng sau Load Balancer để mở rộng quy mô mà không lo vướng mắc về đồng bộ trạng thái phiên (Session State).
* **Lý do về Khả năng phát triển nhanh:** REST cực kỳ dễ tiếp cận, dễ viết mã nguồn và được hỗ trợ bởi hệ sinh thái công cụ hiện đại (Swagger, Postman). Các đội ngũ Frontend/Mobile có thể dễ dàng parse dữ liệu JSON trực tiếp bằng JavaScript/Dart/Swift mà không cần các bộ biên dịch WSDL phức tạp như SOAP.

---

## Phần 2 - Thực thi: Báo cáo khuyến nghị và Glossary

### Khuyến nghị Kiến trúc Tổng thể cho Công ty Tài chính
Để thực hiện chuyển đổi số thành công mà không gây rủi ro sập hệ thống hoặc thất thoát dữ liệu, công ty nên áp dụng mô hình kiến trúc **Hybrid (Lai)**:
1. **Trục lõi nội bộ (Core Integration):** Giữ nguyên và tối ưu hóa các kết nối bằng **SOAP** giữa các hệ thống Legacy, Core Banking doanh nghiệp để đảm bảo tính an toàn giao dịch tối đa.
2. **Trục tương tác người dùng (Edge API Gateway):** Triển khai một tầng **API Gateway** đóng vai trò là bộ chuyển đổi (Adapter). Tầng này sẽ bọc (wrap) các dịch vụ SOAP bên trong thành các **RESTful API** sử dụng dữ liệu JSON.
3. **Ứng dụng Web/Mobile:** Toàn bộ ứng dụng hiện đại và các Microservices mới sẽ chỉ giao tiếp với API Gateway qua giao thức **REST/JSON** để đạt hiệu suất cao nhất, phát triển tính năng cực nhanh và mở rộng linh hoạt theo lượng người dùng.

---

### Bảng thuật ngữ cốt lõi (Glossary) - Lesson 02

* **SOAP (Simple Object Access Protocol):** Giao thức dựa trên kiến trúc hướng hành động (RPC), sử dụng XML để truyền tải thông điệp giữa các hệ thống máy tính một cách độc lập với hệ điều hành và ngôn ngữ lập trình.
* **WSDL (Web Services Description Language):** File ngôn ngữ dựa trên định dạng XML dùng để mô tả chi tiết cách thức giao tiếp với một Web Service SOAP, bao gồm các hàm có sẵn, tham số đầu vào và kiểu dữ liệu trả về.
* **WS-Security (Web Services Security):** Một chuẩn mở rộng của SOAP cung cấp các cơ chế bảo mật nâng cao bao gồm mã hóa thông điệp (Encryption), ký số chứng thực (Digital Signature) và đính kèm token bảo mật cấp độ Message.
* **ACID (Atomicity, Consistency, Isolation, Durability):** Tập hợp bốn đặc tính bắt buộc của một giao dịch cơ sở dữ liệu (Tính nguyên tử, Tính nhất quán, Tính cô lập, Tính bền vững) nhằm đảm bảo dữ liệu tài chính luôn hợp lệ và chính xác.
* **REST (Representational State Transfer):** Kiểu kiến trúc ràng buộc dựa trên tài nguyên (Resources), tận dụng trực tiếp các phương thức vốn có của giao thức HTTP (`GET`, `POST`, `PUT`, `DELETE`) để quản lý và thao tác dữ liệu.
* **Stateless (Không lưu trạng thái):** Tính chất kiến trúc quy định rằng Server không lưu giữ bất kỳ thông tin nào về ngữ cảnh hay phiên làm việc của Client. Mỗi một request gửi lên đều là độc lập và phải tự chứa đủ thông tin để xử lý.
* **Content Negotiation (Thương lượng nội dung):** Cơ chế của HTTP cho phép Client và Server tự thỏa thuận định dạng dữ liệu (JSON, XML, HTML) thông qua các header của request (như `Accept`, `Content-Type`).
* **Idempotent (Tính đồng đẳng):** Tính chất của một số HTTP Method (như `GET`, `PUT`, `DELETE`) đảm bảo rằng việc gửi một yêu cầu giống nhau nhiều lần lên Server sẽ luôn mang lại cùng một kết quả kết quả và trạng thái hệ thống không đổi.