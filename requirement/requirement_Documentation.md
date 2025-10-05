# Tài liệu Đặc tả Yêu cầu Phần mềm

## Nền tảng Cộng đồng Cai thuốc lá

### 1. Tổng quan Dự án

#### 1.1 Mô tả Dự án

Nền tảng Cộng đồng Cai thuốc lá là ứng dụng web được thiết kế để hỗ trợ người dùng cai thuốc lá thông qua hỗ trợ cộng đồng, tư vấn chuyên gia và kế hoạch cai thuốc cá nhân hóa. Nền tảng kết hợp tính năng mạng xã hội với dịch vụ hỗ trợ chuyên nghiệp.

#### 1.2 Đối tượng Người dùng

- Người muốn cai thuốc lá
- Chuyên gia
- Quản trị viên
- Điều hành viên cộng đồng

### 2. Yêu cầu Chức năng

#### 2.1 Hệ thống Quản lý Người dùng

##### 2.1.1 Phân quyền Người dùng

- **Người dùng Cơ bản (Basic)**:
  - Xem bài đăng công khai
  - Đọc bình luận và tương tác
  - Không thể tham gia thảo luận
  
- **Người dùng Premium**:
  - Tạo bài đăng trong cộng đồng
  - Bình luận và tương tác với bài đăng
  - Tham gia các nhóm thảo luận
  - Chia sẻ câu chuyện thành công
  - Tạo album hình ảnh tiến trình
  
- **Người dùng VIP**:
  - Tất cả tính năng của Premium
  - Chat 1-1 với coach (text, voice, video)
  - Gọi điện thoại/video với coach
  - Nhận tư vấn trực tiếp
  - Chia sẻ tài liệu với coach
  
- **Coach**:
  - Quản lý danh sách VIP được phân công
  - Chat và gọi điện với VIP
  - Tạo nội dung chia sẻ trong cộng đồng
  - Điều hành các buổi thảo luận nhóm

#### 2.2 Tính năng Cộng đồng

##### 2.2.1 Bài đăng và Tương tác

- Bài đăng
  - Tạo bài với text, hình ảnh, video
  - Gắn hashtag và mention người dùng
  - Tùy chọn quyền riêng tư (công khai/nhóm)
  - Ghim bài đăng quan trọng

- Tương tác
  - Bình luận văn bản và hình ảnh
  - Reply thread bình luận
  - Reaction (like, care, haha, sad...)
  - Chia sẻ bài đăng
  - Tag người dùng trong bình luận

##### 2.2.2 Hệ thống Chat và Gọi điện (VIP-Coach)

- Chat
  - Nhắn tin văn bản realtime
  - Gửi hình ảnh/video
  - Gửi voice message
  - Chia sẻ file (PDF, DOC)
  - Hiển thị trạng thái online/typing
  - Đánh dấu tin nhắn đã đọc
  - Tìm kiếm trong đoạn chat
  
- Gọi điện
  - Gọi voice call 1-1
  - Gọi video call HD
  - Bật/tắt camera, micro
  - Chia sẻ màn hình
  - Ghi lại cuộc gọi (có xin phép)

- Thông báo
  - Push notification tin nhắn mới
  - Thông báo cuộc gọi nhỡ
  - Badge số tin nhắn chưa đọc

### 3. Yêu cầu Phi chức năng

#### 3.1 Hiệu suất

- Chat realtime delay < 500ms
- Video call độ phân giải tối thiểu 720p
- Tải hình ảnh/video nhanh
- Hỗ trợ 1000+ chat session đồng thời

#### 3.2 Bảo mật

- Mã hóa đầu cuối cho các cuộc gọi
- Truyền dữ liệu an toàn (HTTPS)
- Tuân thủ GDPR
- Kiểm toán bảo mật định kỳ
- Lưu trữ tệp an toàn

#### 3.3 Công nghệ

##### 3.3.1 Frontend

- ReactJS
- NodeJS
- Axios cho các cuộc gọi API
- WebSocket/STOMP cho các tính năng thời gian thực

##### 3.3.2 Backend

- Java Spring Boot
- Kiến trúc Microservices
- PostgreSQL cho dữ liệu người dùng và mối quan hệ
- MongoDB cho trò chuyện và nội dung động
- WebSocket cho giao tiếp thời gian thực

#### 3.4 Khả năng mở rộng

- Khả năng mở rộng theo chiều ngang
- Triển khai độc lập các microservices
- Cân bằng tải
- Chiến lược bộ nhớ đệm
- CDN cho nội dung tĩnh

#### 3.5 Quản lý Dữ liệu

- Sao lưu định kỳ
- Chính sách lưu trữ dữ liệu
- Ghi nhật ký kiểm toán
- Chiến lược di chuyển dữ liệu
- Phân tích và báo cáo

### 4. Kiến trúc Hệ thống

- Chat Service (WebSocket + MongoDB)
- Media Service (xử lý upload/streaming)
- Notification Service
- Community Service
- Chiến lược bộ nhớ đệm
- CDN cho nội dung tĩnh

#### 3.5 Quản lý Dữ liệu

- Sao lưu định kỳ
- Chính sách lưu trữ dữ liệu
- Ghi nhật ký kiểm toán
- Chiến lược di chuyển dữ liệu
- Phân tích và báo cáo

### 4. Kiến trúc Hệ thống

- Kiến trúc dựa trên Microservices
- API Gateway
- Phát hiện dịch vụ
- Cân bằng tải
- Xếp hàng tin nhắn
- Lớp bộ nhớ đệm
- Tích hợp CDN

### 5. Yêu cầu Tích hợp

- Tích hợp cổng thanh toán
- Dịch vụ thông báo đẩy
- Tích hợp dịch vụ gọi video
- Tích hợp lưu trữ đám mây
- Tích hợp phân tích
