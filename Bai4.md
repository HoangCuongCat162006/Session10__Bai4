# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## 1. Prompt thiết kế cho Antigravity

```text
Vai trò (Role):
Bạn là một Senior Solution Architect kiêm System Analyst có hơn 10 năm kinh nghiệm thiết kế kiến trúc hệ thống, tối ưu hiệu năng và xây dựng tài liệu Software Requirement Specification (SRS) theo chuẩn IEEE 830. Hệ thống Antigravity đã index toàn bộ source code của dự án Guai-api.

Mục tiêu (Objective):
Phân tích hệ thống Guai-api và xây dựng tài liệu Non-Functional Requirements (NFR) nhằm đảm bảo hệ thống đáp ứng yêu cầu về hiệu năng, khả năng mở rộng và bảo mật khi phục vụ lượng người dùng lớn trong các đợt khuyến mãi hoặc sự kiện có lưu lượng truy cập cao.

Ngữ cảnh (Context):
- Dự án: Shop AI.
- Backend: Spring Boot (Guai-api).
- Cơ sở dữ liệu: MySQL.
- Cơ chế xác thực: JWT (JSON Web Token).
- Cơ chế phân quyền: RBAC.
- Hệ thống phục vụ các chức năng:
  - Đăng nhập.
  - Tra cứu sản phẩm.
  - Quản lý giỏ hàng.
  - Thanh toán.
- Hệ thống cần đảm bảo khả năng mở rộng và hoạt động ổn định khi số lượng người dùng đồng thời tăng cao.

Ràng buộc (Constraints):
- Chỉ xây dựng các yêu cầu phi chức năng (Non-Functional Requirements).
- Mỗi yêu cầu phải có:
  - Mã định danh (NFR-01, NFR-02,...).
  - Danh mục.
  - Mô tả.
  - Chỉ tiêu kỹ thuật cụ thể.
  - Tiêu chí kiểm thử (Acceptance Criteria).
- Bắt buộc phân tích và đề xuất cho các nội dung sau:

1. Response Time
- Đề xuất thời gian phản hồi tối đa cho các endpoint tra cứu sản phẩm.
- Chỉ rõ ngưỡng phản hồi trung bình và tối đa.
- Đề xuất phương pháp kiểm thử hiệu năng.

2. Database Performance
- Đề xuất chiến lược tối ưu MySQL.
- Phân tích các trường nên tạo Index.
- Đề xuất Composite Index nếu cần.
- Hạn chế Full Table Scan.
- Đề xuất hướng tối ưu truy vấn.

3. JWT Security
- Đề xuất thời gian xử lý cấp phát JWT.
- Đề xuất thời gian xác thực JWT.
- Đề xuất thời gian hết hạn Token.
- Đề xuất giải pháp Refresh Token.
- Đề xuất các biện pháp chống giả mạo Token và Replay Attack.

Định dạng (Format):
Xuất kết quả dưới dạng bảng Markdown gồm các cột:

| ID | Category | Requirement | Technical Target | Acceptance Criteria |
```

---

## 2. Bảng Non-Functional Requirements (NFR)

```text
| ID | Category | Requirement | Technical Target | Acceptance Criteria |
|----|----------|-------------|------------------|---------------------|
| NFR-01 | Response Time | Endpoint tra cứu sản phẩm phải phản hồi nhanh đối với các truy vấn thông thường. | Thời gian phản hồi trung bình ≤ 300 ms, tối đa ≤ 500 ms cho 95% số request. | Kiểm thử tải với 1.000 người dùng đồng thời, tối thiểu 95% request đáp ứng ≤ 500 ms. |
| NFR-02 | Response Time | Hệ thống phải duy trì hiệu năng ổn định khi lưu lượng truy cập tăng cao. | Hỗ trợ tối thiểu 2.000 request/giây mà không phát sinh lỗi hệ thống. | Tỷ lệ lỗi (Error Rate) nhỏ hơn 1% trong quá trình kiểm thử hiệu năng. |
| NFR-03 | Database Performance | Tối ưu truy vấn MySQL bằng hệ thống chỉ mục (Index). | Tạo Index cho các cột thường xuyên tìm kiếm như product_id, category_id, user_id và email. | Các truy vấn chính sử dụng Index, hạn chế Full Table Scan theo kết quả EXPLAIN. |
| NFR-04 | Database Performance | Áp dụng Composite Index cho các truy vấn kết hợp nhiều điều kiện. | Đề xuất Composite Index như (category_id, status) hoặc (user_id, product_id) tùy theo nghiệp vụ. | Thời gian thực thi truy vấn giảm đáng kể so với khi không sử dụng Composite Index. |
| NFR-05 | Database Performance | Tối ưu truy vấn và hạn chế truy vấn dư thừa. | Sử dụng Pagination, tránh SELECT *, tối ưu JOIN và chỉ lấy các trường cần thiết. | Thời gian truy vấn cơ sở dữ liệu trung bình dưới 100 ms đối với các truy vấn phổ biến. |
| NFR-06 | JWT Security | Quá trình cấp phát JWT phải nhanh và an toàn. | Thời gian sinh JWT ≤ 100 ms cho mỗi yêu cầu đăng nhập hợp lệ. | 100% yêu cầu đăng nhập hợp lệ nhận được JWT trong thời gian quy định. |
| NFR-07 | JWT Security | Quá trình xác thực JWT phải có độ trễ thấp. | Thời gian xác thực JWT ≤ 50 ms cho mỗi request được bảo vệ. | 95% request xác thực JWT hoàn thành trong thời gian ≤ 50 ms. |
| NFR-08 | JWT Security | JWT phải có thời gian sống hợp lý và hỗ trợ Refresh Token. | Access Token hết hạn sau 15 phút; Refresh Token hết hạn sau 7 ngày. | Người dùng có thể gia hạn phiên làm việc bằng Refresh Token mà không cần đăng nhập lại khi còn hiệu lực. |
| NFR-09 | Security | Hệ thống phải chống giả mạo Token và Replay Attack. | JWT phải được ký bằng thuật toán mạnh (HS256 hoặc RS256), sử dụng HTTPS và kiểm tra chữ ký ở mọi request. | Không chấp nhận JWT bị chỉnh sửa hoặc Token không hợp lệ; mọi truy cập trái phép đều bị từ chối. |
| NFR-10 | Availability | Hệ thống phải đảm bảo tính sẵn sàng trong thời gian cao điểm. | Uptime tối thiểu 99.9% trong thời gian vận hành. | Hệ thống hoạt động ổn định, không gián đoạn vượt quá giới hạn SLA đã cam kết. |
```