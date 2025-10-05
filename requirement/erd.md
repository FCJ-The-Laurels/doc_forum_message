# Entity Relationship Diagram

## Các Entity chính

### User
- id (PK)
- username
- email
- password_hash
- full_name
- avatar_url
- role (BASIC/PREMIUM/VIP/COACH/ADMIN)
- status
- created_at
- updated_at

### Profile
- id (PK)
- user_id (FK)
- bio
- location
- phone_number
- settings_json

### Post
- id (PK)
- author_id (FK)
- content
- media_urls
- privacy_level
- is_pinned
- created_at
- updated_at

### Comment
- id (PK)
- post_id (FK)
- user_id (FK)
- parent_comment_id (FK, null for top-level)
- content
- media_url
- created_at

### Reaction
- id (PK)
- user_id (FK)
- post_id (FK)
- reaction_type (LIKE/CARE/HAHA/SAD...)
- created_at

### ChatRoom
- id (PK)
- coach_id (FK)
- vip_id (FK)
- created_at
- updated_at

### Message
- id (PK)
- chat_room_id (FK)
- sender_id (FK)
- message_type (TEXT/IMAGE/VIDEO/VOICE/FILE)
- content
- media_url
- is_read
- created_at

### Call
- id (PK)
- chat_room_id (FK)
- initiator_id (FK)
- receiver_id (FK)
- call_type (VOICE/VIDEO)
- start_time
- end_time
- status

## Relationships

```mermaid
erDiagram
    User ||--o{ Profile : has
    User ||--o{ Post : creates
    User ||--o{ Comment : writes
    User ||--o{ Reaction : makes
    Post ||--o{ Comment : has
    Post ||--o{ Reaction : receives
    Comment ||--o{ Comment : has_replies
    User ||--o{ ChatRoom : participates
    ChatRoom ||--o{ Message : contains
    ChatRoom ||--o{ Call : contains
```
