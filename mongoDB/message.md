Message (Tin Nhắn - Cá Nhân/Cộng Đồng)

Mô tả: Lưu tin nhắn text/ảnh/video, giới hạn số lượng ảnh/ngày (gợi ý 10 ảnh, có thể config).
Fields:

\_id: ObjectId.
conversation_id: String.
sender_id: String.
content: String (text or S3 fileId).
encrypted_content: String (AES).
type: String ("text", "image", "video").
moderated: Object {status: "approved", reason: String} (lọc bên thứ 3 cho text/ảnh).
read_by: Array<String> (user_ids đã đọc).
typing: Boolean (đang nhập, optional).
timestamp: Date.
expire_at: Date (TTL 7 ngày).

Indexes: {conversation_id: 1, timestamp: 1}, TTL {expire_at: 1}.
