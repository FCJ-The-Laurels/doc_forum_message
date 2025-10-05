Call (Cuộc Gọi - Giới Hạn Thời Gian)

Mô tả: Log call voice/video+voice (giới hạn thời gian tiêu chuẩn, gợi ý 30 phút/call).
Fields:

\_id: ObjectId.
participants: Array<String> (coach, VIP).
type: String ("voice", "video").
start_time: Date.
end_time: Date.
duration: Integer (phút, giới hạn 30).
recording_file_id: String (S3 MP3, giới hạn 10 phút).
encrypted_file_id: String (AES).
expire_at: Date (TTL 7 ngày).

Indexes: {participants: 1, start_time: 1}, TTL {expire_at: 1}.
Use Case: Call riêng coach-VIP, mute mic/turn off camera.
