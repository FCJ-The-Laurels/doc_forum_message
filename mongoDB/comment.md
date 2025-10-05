Comment (Bình Luận Dưới Bài Post)

Mô tả: Bình luận trong cộng đồng.
Fields:

\_id: ObjectId.
post_id: String.
user_id: String.
content: String (text or S3 fileId).
encrypted_content: String (AES).
type: String ("text", "image", "video").
moderated: Object {status: "approved"}.
timestamp: Date.

Indexes: {post_id: 1, timestamp: 1}.
Use Case: Trao đổi dưới dạng bình luận.
