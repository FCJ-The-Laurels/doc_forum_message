Subscription (Gói Dịch Vụ - Customer Only)

Mô tả: Quản lý gói, status.
Fields:

id: Long, primary key.
user_id: Long, foreign key to User (customer).
package_type: String ("basic", "premium", "vip").
start_date: Date, not null.
end_date: Date.
status: String ("active", "expired").
created_at: Timestamp.

Relationships: Many-to-One với User.
Indexes: user_id, package_type.
Use Case: Kiểm tra quyền (premium chat/call, VIP coach plan).
