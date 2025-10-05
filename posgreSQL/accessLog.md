AccessLog (Nhật Ký Truy Cập - Tuân Thủ Bảo Mật)

Mô tả: Log truy cập dữ liệu sức khỏe (chat/call/survey) cho compliance.
Fields:

id: Primary key (Long).
user_id: Foreign key to User.
resource_type: String (e.g., "survey", "plan", "message", "call").
resource_id: String (ID của resource).
action: String (e.g., "read", "write", "delete").
timestamp: Timestamp.

Relationships: Many-to-One với User.
Indexes: On user_id, timestamp.
Use Case: Audit (kiểm tra) để tuân thủ luật VN, e.g., ai truy cập ghi âm call.
