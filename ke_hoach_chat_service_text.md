# Kế Hoạch Phát Triển Chat Service

## Tổng Quan Các Giai Đoạn

### 1. Planning & Design

**Thời gian:** 2-4 giờ  
**Công nghệ:** Draw.io, MongoDB Compass  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- Xác định scope: Chat 1:1 text + multimedia
- Call 1:1 voice/video (2 options)
- Thiết kế schema MongoDB với TTL, GridFS cho file
- Vẽ diagram API
- Lập plan bảo mật (encryption, consent)

### 2. Development - Backend Core

**Thời gian:** 6-8 giờ  
**Công nghệ:** Spring WebFlux, Data MongoDB, Security, AMQP  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- Set up Spring Boot project với dependencies
- Implement entities/repositories cho users/conversations/messages/calls
- Tích hợp RabbitMQ on AWS
- Implement moderation regex trong service
- Set up encryption at rest với Spring Security

### 3. Development - Chat Features

**Thời gian:** 4-6 giờ  
**Công nghệ:** WebSocketHandler, MongoTemplate  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- API send/receive message (text + image/video upload to S3/GridFS)
- WebSocket cho real-time
- Moderation filter trước save
- Query lịch sử (TTL xóa sau 7 ngày)

### 4. Development - Call Features

**Thời gian:** 4-6 giờ  
**Công nghệ:** Spring WebFlux signaling, GridFsTemplate  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- Integrate WebRTC self-host cho voice/video
- API start/end call, save logs
- Ghi âm voice cho premium users
- Lưu trữ recordings vào GridFS (participants only)

### 5. Development - Frontend Integration

**Thời gian:** 4-6 giờ  
**Công nghệ:** ReactJS, NodeJS, Axios, Socket.io-client  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- Kết nối Axios với backend API
- Implement chat window (React)
- WebSocket client cho real-time
- Call interface với WebRTC
- Thêm consent popup cho dữ liệu sức khỏe

### 6. Testing & Security

**Thời gian:** 3-4 giờ  
**Công nghệ:** JUnit, Spring Test, EmbeddedMongo  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- Unit test API/services
- Integration test chat/call với Postman
- Security test: Encryption check, consent validation
- Load test cơ bản 100 users

### 7. Deployment & Monitoring

**Thời gian:** 2-3 giờ  
**Công nghệ:** Docker, AWS CLI, Actuator  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- Deploy to AWS (EC2, DocumentDB, MQ, S3)
- Set up monitoring CloudWatch
- Document API Swagger
- Beta test với fake users

### 8. Iteration & Scale

**Thời gian:** Liên tục  
**Công nghệ:** Logging SLF4J, AWS Console  
**Người thực hiện:** Dev

**Chi tiết công việc:**

- Check chi phí AWS, optimize (Spot instances)
- Plan migrate to Kafka nếu users >10k
- Thu thập feedback
