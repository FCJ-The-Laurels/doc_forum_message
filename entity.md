# Định Nghĩa Entity Hệ Thống Cai Thuốc Lá

Hệ thống hỗ trợ cai thuốc lá với 3 role: **Customer** (gồm 3 gói: Basic, Premium, VIP), **Admin** (quản trị), **Coach** (hỗ trợ VIP). Các tính năng chính:

- **Basic**: Trải nghiệm lộ trình cơ bản (customize từ khảo sát), trả lời khảo sát để hệ thống nắm tình trạng bệnh nhân.
- **Premium**: Bao gồm tính năng Basic, tham gia cộng đồng, chat (text/ảnh/video), call (voice/video+voice), gửi tin nhắn cá nhân/cộng đồng.
- **VIP**: Bao gồm tính năng Premium, thêm kế hoạch cá nhân hóa với coach bám sát tình trạng.
- **Bảo mật**: Consent cho dữ liệu sức khỏe, mã hóa AES, log truy cập (tuân thủ Luật Bảo vệ Dữ liệu Cá nhân VN).
- **Database**: Hybrid - PostgreSQL (dữ liệu cấu trúc: users, subscriptions), MongoDB (dữ liệu không cấu trúc: chat, call, lộ trình).

## PostgreSQL Entities (Dữ Liệu Cấu Trúc - Relational)

### 1. User (Người Dùng)

- **Mô tả**: Quản lý thông tin người dùng, role (customer/admin/coach), consent, và trạng thái tài khoản.
- **Fields**:
  - `id`: Long, primary key, auto-increment.
  - `username`: String, unique, not null (e.g., "user1").
  - `email`: String, unique, not null (e.g., "user1@example.com").
  - `password_hash`: String, not null (mã hóa BCrypt).
  - `role`: String/Enum ("customer", "admin", "coach").
  - `consent_given`: Boolean, default false (đồng ý chia sẻ dữ liệu sức khỏe).
  - `created_at`: Timestamp (ngày tạo).
  - `updated_at`: Timestamp (ngày cập nhật).
- **Relationships**: One-to-Many với Subscription, Survey, Plan, AccessLog.
- **Indexes**:
  - Unique: `username`, `email`.
  - Index: `role` (query nhanh admin/coach).
- **Use Case**:
  - Xác thực (login).
  - Kiểm tra role (e.g., chỉ coach hỗ trợ VIP).
  - Kiểm tra consent trước khi chat/call.

### 2. Subscription (Gói Dịch Vụ)

- **Mô tả**: Quản lý gói Basic/Premium/VIP cho customer.
- **Fields**:
  - `id`: Long, primary key, auto-increment.
  - `user_id`: Long, foreign key to User (customer).
  - `package_type`: String/Enum ("basic", "premium", "vip").
  - `start_date`: Date, not null.
  - `end_date`: Date (null nếu vĩnh viễn).
  - `status`: String/Enum ("active", "expired", "canceled").
  - `created_at`: Timestamp.
- **Relationships**: Many-to-One với User.
- **Indexes**:
  - Index: `user_id`, `package_type` (query nhanh VIP users).
- **Use Case**:
  - Kiểm tra quyền truy cập (e.g., premium mới chat cộng đồng, VIP có kế hoạch coach).

### 3. Survey (Khảo Sát Tình Trạng)

- **Mô tả**: Lưu câu trả lời khảo sát để customize lộ trình.
- **Fields**:
  - `id`: Long, primary key, auto-increment.
  - `user_id`: Long, foreign key to User (customer).
  - `questions_answers`: JSONB (e.g., {"q1": "smoke_10_years", "q2": "2_packs_day"}).
  - `completed_at`: Timestamp.
  - `score`: Integer (optional, đánh giá tình trạng).
- **Relationships**: Many-to-One với User.
- **Indexes**: `user_id`, `completed_at`.
- **Use Case**:
  - Basic: Tạo lộ trình cơ bản từ khảo sát.
  - VIP: Coach dùng dữ liệu khảo sát để cá nhân hóa kế hoạch.

### 4. Plan (Kế Hoạch Cá Nhân Hóa - VIP)

- **Mô tả**: Kế hoạch do coach tạo, bám sát tình trạng VIP customer.
- **Fields**:
  - `id`: Long, primary key, auto-increment.
  - `user_id`: Long, foreign key to User (customer VIP).
  - `coach_id`: Long, foreign key to User (coach).
  - `details`: Text/JSONB (e.g., {"steps": ["reduce_1_pack", "exercise"], "notes": "weekly check"}).
  - `status`: String/Enum ("draft", "active", "completed").
  - `start_date`: Date.
  - `end_date`: Date.
  - `created_at`: Timestamp.
  - `updated_at`: Timestamp.
- **Relationships**: Many-to-One với User (user_id, coach_id).
- **Indexes**: `user_id`, `coach_id`, `status`.
- **Use Case**:
  - Coach tạo/cập nhật kế hoạch dựa trên khảo sát.
  - VIP xem kế hoạch qua UI.

### 5. AccessLog (Nhật Ký Truy Cập)

- **Mô tả**: Log truy cập dữ liệu sức khỏe (khảo sát, chat, call) để tuân thủ luật VN.
- **Fields**:
  - `id`: Long, primary key, auto-increment.
  - `user_id`: Long, foreign key to User.
  - `resource_type`: String (e.g., "survey", "plan", "message", "call").
  - `resource_id`: String (ID của resource).
  - `action`: String (e.g., "read", "write", "delete").
  - `timestamp`: Timestamp.
- **Relationships**: Many-to-One với User.
- **Indexes**: `user_id`, `timestamp`.
- **Use Case**:
  - Audit truy cập dữ liệu nhạy cảm (e.g., ai xem ghi âm call).

## MongoDB Entities (Dữ Liệu Không Cấu Trúc - Document-Based)

### 1. Conversation (Cuộc Trò Chuyện)

- **Mô tả**: Metadata cho chat 1:1 hoặc cộng đồng (premium/VIP).
- **Fields**:
  - `_id`: ObjectId (auto-generated).
  - `participants`: Array<String> (user_ids, sorted cho 1:1).
  - `type`: String ("one_to_one", "community").
  - `last_message_at`: Date.
- **Indexes**: Compound {participants: 1}.
- **Use Case**:
  - 1:1 chat giữa customer hoặc với coach.
  - Community chat (nhóm premium/VIP).

### 2. Message (Tin Nhắn)

- **Mô tả**: Lưu tin nhắn text/ảnh/video (premium/VIP), moderated.
- **Fields**:
  - `_id`: ObjectId.
  - `conversation_id`: String (reference to Conversation).
  - `sender_id`: String (user_id).
  - `content`: String (text or S3 fileId for image/video).
  - `encrypted_content`: String (AES encrypted).
  - `type`: String ("text", "image", "video").
  - `moderated`: Object {status: "approved"/"rejected", reason: String}.
  - `timestamp`: Date.
  - `expire_at`: Date (TTL 7 ngày).
- **Indexes**:
  - Compound {conversation_id: 1, timestamp: 1}.
  - TTL {expire_at: 1}.
- **Use Case**:
  - Premium/VIP gửi tin nhắn cá nhân/cộng đồng.
  - Multimedia (ảnh/video, max 5MB/10MB) lưu S3.

### 3. Call (Cuộc Gọi)

- **Mô tả**: Log gọi voice/video+voice (premium/VIP), ghi âm premium.
- **Fields**:
  - `_id`: ObjectId.
  - `participants`: Array<String> (caller, receiver).
  - `type`: String ("voice", "video").
  - `start_time`: Date.
  - `end_time`: Date.
  - `recording_file_id`: String (S3 MP3 ID, premium/VIP only).
  - `encrypted_file_id`: String (AES encrypted).
  - `expire_at`: Date (TTL 7 ngày).
- **Indexes**:
  - Compound {participants: 1, start_time: 1}.
  - TTL {expire_at: 1}.
- **Use Case**:
  - Premium/VIP gọi 1:1 (480p video).
  - Ghi âm voice (max 10 phút) cho premium/VIP.

### 4. Route (Lộ Trình Cai Thuốc Lá)

- **Mô tả**: Lộ trình cơ bản (customize từ khảo sát) cho basic+.
- **Fields**:
  - `_id`: ObjectId.
  - `user_id`: String.
  - `details`: Object (e.g., {steps: ["reduce_smoking", "exercise"], progress: 50}).
  - `created_at`: Date.
  - `updated_at`: Date.
- **Indexes**: {user_id: 1}.
- **Use Case**:
  - Basic: Lộ trình cơ bản từ khảo sát.
  - VIP: Kế hoạch nâng cao với coach input.

## Ghi Chú

- **Bảo mật**:
  - Mã hóa AES cho `encrypted_content` (Message), `encrypted_file_id` (Call).
  - Consent (`consent_given`) kiểm tra trước chat/call.
  - Log truy cập (`AccessLog`) để audit.
- **Tối ưu**:
  - PostgreSQL: Index trên `role`, `package_type` để query nhanh.
  - MongoDB: TTL index tự xóa messages/calls sau 7 ngày.
  - AWS: S3 lưu multimedia/ghi âm, SNS cho notification.
- **Quyền truy cập**:
  - Basic: Chỉ khảo sát, lộ trình cơ bản.
  - Premium: + Chat/call (1:1, cộng đồng).
  - VIP: + Kế hoạch cá nhân hóa với coach.
  - Admin: Quản trị users, moderate nội dung.
  - Coach: Tạo kế hoạch, chat/call với VIP.
