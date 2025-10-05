# Kế Hoạch Triển Khai Chức Năng Chat + Call (Cập Nhật)

## Giai Đoạn 1: Planning & Design

- [ ] Xác định scope: Chat 1:1 với text+multimedia (image/video), call 1:1 voice/video (2 options, chất lượng tiêu chuẩn).
- [ ] Thiết kế schema MongoDB với TTL cho không lưu vĩnh viễn, GridFS/S3 cho file multimedia/ghi âm.
- [ ] Vẽ diagram API và bảo mật (encryption at rest, consent user).
- [ ] Lập plan AWS services (EC2, DocumentDB, MQ, S3) với chi phí tiết kiệm.

## Giai Đoạn 2: Development - Backend Core

- [ ] Init Spring Boot project với WebFlux, Data MongoDB, Security, AMQP (RabbitMQ on AWS).
- [ ] Implement entities và repositories cho users, conversations, messages (với multimedia field), calls.
- [ ] Tích hợp moderation regex miễn phí trong service layer.
- [ ] Set up encryption at rest và consent logic.

## Giai Đoạn 3: Development - Chat Features

- [ ] Xây dựng API send/receive message, upload multimedia to S3/GridFS.
- [ ] Implement WebSocket cho real-time chat.
- [ ] Áp dụng moderation filter trước save message.
- [ ] Query lịch sử chat với TTL xóa tự động.

## Giai Đoạn 4: Development - Call Features

- [ ] Integrate WebRTC cho call voice/video (2 options: voice only hoặc video+voice).
- [ ] API start/end call, save logs to calls collection.
- [ ] Ghi âm voice cho premium coach-customer, lưu GridFS, quyền access chỉ participants.
- [ ] Đảm bảo chất lượng tiêu chuẩn (không HD cao).

## Giai Đoạn 5: Development - Frontend Integration

- [ ] Kết nối Axios với backend API từ ReactJS/NodeJS.
- [ ] Implement chat window với upload image/video.
- [ ] WebSocket client cho real-time messages.
- [ ] Call interface với WebRTC, thêm consent popup cho dữ liệu sức khỏe.

## Giai Đoạn 6: Testing & Security

- [ ] Unit test cho API và services.
- [ ] Integration test chat/call với tools như Postman.
- [ ] Security test: Kiểm tra encryption, consent, và tuân thủ luật VN.
- [ ] Load test cơ bản cho 100 users.

## Giai Đoạn 7: Deployment & Monitoring

- [ ] Deploy app to EC2, DB to DocumentDB, messaging to Amazon MQ, files to S3.
- [ ] Set up CloudWatch monitoring cho độ trễ/chi phí.
- [ ] Document API với Swagger.
- [ ] Beta test với fake users và check chi phí AWS.

## Giai Đoạn 8: Iteration & Scale

- [ ] Monitor chi phí AWS, optimize với Spot/Savings Plans.
- [ ] Plan migrate RabbitMQ sang Kafka nếu users dài hạn cao.
- [ ] Thu thập feedback và fix bugs.
- [ ] Đảm bảo bảo mật dữ liệu sức khỏe (consent, encryption).
