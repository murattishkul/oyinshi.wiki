# 🔧 API Reference

## Webhook Endpoints

### POST /webhook
Обработка обновлений от Telegram Bot API

**Параметры:**
- `update` (object) - Telegram Update объект

**Пример:**
\`\`\`javascript
{
  "update_id": 123456789,
  "message": {
    "message_id": 1,
    "from": {...},
    "chat": {...},
    "text": "/start"
  }
}
\`\`\`

## Database Schema

### Admin
\`\`\`prisma
model Admin {
  id         Int      @id @default(autoincrement())
  telegramId String   @unique
  username   String?
  firstName  String?
  lastName   String?
  createdAt  DateTime @default(now())
  games      Game[]
}
\`\`\`

### Game
\`\`\`prisma
model Game {
  id           Int           @id @default(autoincrement())
  adminId      Int
  groupId      String
  date         DateTime
  playersCount Int
  location     String
  status       GameStatus    @default(ACTIVE)
  participants Participant[]
  admin        Admin         @relation(fields: [adminId], references: [id])
}
\`\`\`