Post (Bài Đăng Cộng Đồng - Premium/VIP)

Mô tả: Bài post trong cộng đồng (group-like).
Fields:

\_id: ObjectId.
user_id: String.
content: String (text or S3 fileId).
encrypted_content: String (AES).
type: String ("text", "image", "video").
moderated: Object {status: "approved"} (lọc bên thứ 3).
timestamp: Date.

Indexes: {user_id: 1, timestamp: 1}.
Use Case: Post bài cộng đồng, bình luận trao đổi.
