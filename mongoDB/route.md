Route (Lộ Trình - Basic+)

Mô tả: Lộ trình format sẵn, customize theo ý user.
Fields:

\_id: ObjectId.
user_id: String.
details: Object (JSON: {steps: Array, customize_notes: String}).
created_at: Date.
updated_at: Date.

Indexes: {user_id: 1}.
Use Case: Lộ trình cơ bản cho basic, nâng cao cho VIP.
