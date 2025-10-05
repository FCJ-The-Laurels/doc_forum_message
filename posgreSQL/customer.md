User (Người Dùng - All Roles)

Mô tả: Quản lý thông tin, role, consent.
Fields:

id: Long, primary key, auto-increment.
username: String, unique, not null.
email: String, unique, not null.
password_hash: String, not null (mã hóa).
role: String ("customer", "admin", "coach").
consent_given: Boolean, default false.
created_at: Timestamp.
updated_at: Timestamp.

Relationships: One-to-Many với Subscription, Survey, Plan, AccessLog.
Indexes: Unique username, email; index role.
Use Case: Xác thực, kiểm tra role/consent trước chat/call.
