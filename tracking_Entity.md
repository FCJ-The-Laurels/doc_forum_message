# Định Nghĩa Entity Hệ Thống Cai Thuốc Lá

Hệ thống cai thuốc lá hỗ trợ 3 role: **Customer** (gói Basic/Premium/VIP), **Admin** (quản trị, dùng bên thứ 3 lọc nội dung), **Coach** (hỗ trợ VIP). Tính năng:

- **Basic**: Khảo sát (10 câu cố định, lưu lịch sử), lộ trình cơ bản (format sẵn, customize theo user).
- **Premium**: + Cộng đồng (post/bình luận như group Facebook), chat 1:1 (text/ảnh/video, giới hạn 10 ảnh/ngày), "đã đọc"/"đang nhập".
- **VIP**: + Kế hoạch cá nhân hóa với coach, chat/call riêng (voice/video 720p, 30 phút, ghi âm 10 phút), notification khi kế hoạch cập nhật.
- **Bảo mật**: Consent, AES encryption, export CSV/PDF (khảo sát/plan), log truy cập (3 tháng tiến trình, 1 tháng AccessLog).
- **Database**: Hybrid - PostgreSQL (users, subscriptions, khảo sát), MongoDB (chat, call, post/bình luận).

## PostgreSQL Entities (Dữ Liệu Cấu Trúc)

### 1. User (Người Dùng)

- **Mô tả**: Quản lý thông tin, role, consent.
- **Fields**:
  - `id`: Long, primary key, auto-increment.
  - `username`: String, unique, not null.
  - `email`: String, unique, not null.
  - `password_hash`: String, not null (BCrypt).
  - `role`: String ("customer", "admin", "coach").
  - `consent_given`: Boolean, default false.
  - `created_at`: Timestamp.
  - `updated_at`: Timestamp.
- **Relationships**: One-to-Many với Subscription, Survey, Plan, AccessLog.
- **Indexes**: Unique `username`, `email`; index `role`.
- **Use Case**: Xác thực, kiểm tra role/consent.

### 2. Subscription (Gói Dịch Vụ)

- **Mô tả**: Quản lý gói Basic/Premium/VIP.
- **Fields**:
  - `id`: Long, primary key.
  - `user_id`: Long, foreign key to User (customer).
  - `package_type`: String ("basic", "premium", "vip").
  - `start_date`: Date, not null.
  - `end_date`: Date.
  - `status`: String ("active", "expired").
  - `created_at`: Timestamp.
- **Relationships**: Many-to-One với User.
- **Indexes**: `user_id`, `package_type`.
- **Use Case**: Kiểm tra quyền (premium chat, VIP call).

### 3. Survey (Khảo Sát)

- **Mô tả**: Lưu lịch sử khảo sát (10 câu cố định) vào hồ sơ.
- **Fields**:
  - `id`: Long, primary key.
  - `user_id`: Long, foreign key to User.
  - `questions_answers`: JSONB (e.g., {"q1": "10 years smoking", "q2": "2 packs/day"}).
  - `completed_at`: Timestamp.
  - `score`: Integer (optional, đánh giá tình trạng).
- **Relationships**: Many-to-One với User.
- **Indexes**: `user_id`, `completed_at`.
- **Use Case**: Customize lộ trình, coach xem khảo sát VIP.

### 4. Plan (Kế Hoạch Cá Nhân Hóa - VIP)

- **Mô tả**: Kế hoạch coach-VIP, lưu lịch sử chỉnh sửa.
- **Fields**:
  - `id`: Long, primary key.
  - `user_id`: Long, foreign key to User (VIP).
  - `coach_id`: Long, foreign key to User (coach).
  - `details`: JSONB (e.g., {"steps": ["reduce smoking", "exercise"], "notes": "weekly"}).
  - `history`: JSONB (e.g., [{version: 1, changes: "initial plan"}]).
  - `status`: String ("draft", "active").
  - `start_date`: Date.
  - `end_date`: Date.
  - `created_at`: Timestamp.
  - `updated_at`: Timestamp.
- **Relationships**: Many-to-One với User (user_id, coach_id).
- **Indexes**: `user_id`, `coach_id`, `status`.
- **Use Case**: Coach tạo/chỉnh sửa, notification khi cập nhật.

### 5. AccessLog (Nhật Ký Truy Cập)

- **Mô tả**: Log truy cập dữ liệu (3 tháng tiến trình, 1 tháng audit).
- **Fields**:
  - `id`: Long, primary key.
  - `user_id`: Long, foreign key to User.
  - `resource_type`: String (e.g., "survey", "plan", "message").
  - `resource_id`: String.
  - `action`: String ("read", "write").
  - `timestamp`: Timestamp.
- **Relationships**: Many-to-One với User.
- **Indexes**: `user_id`, `timestamp`.
- **Use Case**: Audit (tuân thủ luật VN).

## MongoDB Entities (Dữ Liệu Không Cấu Trúc)

### 1. Conversation (Cuộc Trò Chuyện)

- **Mô tả**: Metadata cho chat 1:1 (coach-VIP) hoặc cộng đồng.
- **Fields**:
  - `_id`: ObjectId.
  - `participants`: Array<String> (sorted user_ids).
  - `type`: String ("one_to_one", "community").
  - `last_message_at`: Date.
- **Indexes**: {participants: 1}.
- **Use Case**: Chat 1:1 (VIP-coach), cộng đồng (premium/VIP).

### 2. Message (Tin Nhắn)

- **Mô tả**: Tin nhắn 1:1 hoặc bình luận, giới hạn 10 ảnh/ngày.
- **Fields**:
  - `_id`: ObjectId.
  - `conversation_id`: String.
  - `sender_id`: String.
  - `content`: String (text or S3 fileId).
  - `encrypted_content`: String (AES).
  - `type`: String ("text", "image", "video").
  - `moderated`: Object {status: "approved", reason: String} (third-party API).
  - `read_by`: Array<String> (users đã đọc).
  - `typing`: Boolean (đang nhập).
  - `timestamp`: Date.
  - `expire_at`: Date (TTL 7 ngày).
- **Indexes**: {conversation_id: 1, timestamp: 1}, TTL {expire_at: 1}.
- **Use Case**: Chat 1:1, bình luận cộng đồng, “đã đọc”/“đang nhập”.

### 3. Call (Cuộc Gọi)

- **Mô tả**: Call coach-VIP (voice/video 720p, 30 phút, ghi âm 10 phút).
- **Fields**:
  - `_id`: ObjectId.
  - `participants`: Array<String> (coach, VIP).
  - `type`: String ("voice", "video").
  - `start_time`: Date.
  - `end_time`: Date.
  - `duration`: Integer (max 30 phút).
  - `recording_file_id`: String (S3 MP3, coach/VIP access).
  - `encrypted_file_id`: String (AES).
  - `expire_at`: Date (TTL 7 ngày).
- **Indexes**: {participants: 1, start_time: 1}, TTL {expire_at: 1}.
- **Use Case**: Call riêng, mute mic/turn off camera.

### 4. Post (Bài Đăng Cộng Đồng)

- **Mô tả**: Bài post trong cộng đồng (premium/VIP).
- **Fields**:
  - `_id`: ObjectId.
  - `user_id`: String.
  - `content`: String (text or S3 fileId).
  - `encrypted_content`: String (AES).
  - `type`: String ("text", "image", "video").
  - `moderated`: Object {status: "approved"} (third-party).
  - `timestamp`: Date.
- **Indexes**: {user_id: 1, timestamp: 1}.
- **Use Case**: Post bài như group Facebook.

### 5. Comment (Bình Luận)

- **Mô tả**: Bình luận dưới post (premium/VIP).
- **Fields**:
  - `_id`: ObjectId.
  - `post_id`: String.
  - `user_id`: String.
  - `content`: String (text or S3 fileId).
  - `encrypted_content`: String (AES).
  - `type`: String ("text", "image", "video").
  - `moderated`: Object {status: "approved"}.
  - `timestamp`: Date.
- **Indexes**: {post_id: 1, timestamp: 1}.
- **Use Case**: Trao đổi cộng đồng.

### 6. Route (Lộ Trình)

- **Mô tả**: Lộ trình format sẵn, customize theo user.
- **Fields**:
  - `_id`: ObjectId.
  - `user_id`: String.
  - `details`: Object (e.g., {steps: ["reduce smoking"], notes: "user choice"}).
  - `created_at`: Date.
  - `updated_at`: Date.
- **Indexes**: {user_id: 1}.
- **Use Case**: Lộ trình basic/VIP.

## Ghi Chú

- **Bảo mật**: AES cho `encrypted_content`/`file_id`, consent trước chat/call/post. Export CSV/PDF (khảo sát/plan). Log 3 tháng (Plan/Route), 1 tháng (AccessLog).
- **Tối ưu**: PostgreSQL index `role`, `package_type`. MongoDB TTL cho Message/Call/Post.
- **Quyền**: Basic: Khảo sát/lộ trình. Premium: + Cộng đồng. VIP: + Coach chat/call/plan.
- **Moderation**: Third-party API lọc text/ảnh (e.g., AWS Rekognition, Google Cloud NLP).

## Template Track Tiến Độ

```markdown
# Track Tiến Độ Triển Khai Entity

## PostgreSQL

- [ ] User: Fields, indexes, relationships.
- [ ] Subscription: Fields, indexes.
- [ ] Survey: Fields, indexes, JSONB.
- [ ] Plan: Fields, history, indexes.
- [ ] AccessLog: Fields, indexes.

## MongoDB

- [ ] Conversation: Fields, indexes.
- [ ] Message: Fields, TTL, read/typing.
- [ ] Call: Fields, TTL, duration limit.
- [ ] Post: Fields, indexes, moderation.
- [ ] Comment: Fields, indexes.
- [ ] Route: Fields, indexes.

## Tasks Chung

- [ ] Config hybrid DB (Spring Boot).
- [ ] Tích hợp third-party moderation API.
- [ ] Export CSV/PDF (khảo sát/plan).
- [ ] Test save/read entities.
```
