Plan (Kế Hoạch Cá Nhân Hóa - Cho VIP)

Mô tả: Kế hoạch bám sát tình trạng, trao đổi giữa coach và customer VIP.
Fields:

id: Primary key (Long).
user_id: Foreign key to User (customer VIP).
coach_id: Foreign key to User (coach).
details: Text/JSONB (e.g., lộ trình chi tiết, lịch theo dõi).
status: Enum ("draft", "active", "completed").
start_date: Date.
end_date: Date.
created_at: Timestamp.
updated_at: Timestamp.

Relationships: Many-to-One với User (user_id, coach_id).
Indexes: On user_id, coach_id, status.
Use Case: Coach tạo/ cập nhật kế hoạch dựa trên khảo sát, trao đổi qua chat/call.
