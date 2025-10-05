Conversation (Cuộc Trò Chuyện - 1:1 hoặc Cộng Đồng)

Mô tả: Metadata cho chat 1:1 (cá nhân) hoặc cộng đồng (premium/VIP).
Fields:

\_id: ObjectId.
participants: Array<String> (user_ids, sorted cho 1:1).
type: String ("one_to_one", "community").
last_message_at: Date.

Indexes: {participants: 1}.
Use Case: Chat cá nhân (1:1), cộng đồng (group-like, post/bình luận).
