# ⚙️ Установка и настройка

## Системные требования
- Node.js 18.0+
- PostgreSQL 13+
- Git

## Установка для разработчиков

### 1. Клонирование
\`\`\`bash
git clone https://github.com/murattishkul/oyinshi.git
cd oyinshi
\`\`\`

### 2. Установка зависимостей
\`\`\`bash
npm install
\`\`\`

### 3. Настройка окружения
Создайте файл `.env`:
\`\`\`env
TELEGRAM_BOT_TOKEN=your_token_here
DATABASE_URL="postgresql://user:pass@localhost:5432/oyinshi"
PORT=3000
\`\`\`

### 4. Инициализация БД
\`\`\`bash
npx prisma migrate dev
npx prisma generate
\`\`\`

### 5. Запуск
\`\`\`bash
npm start
\`\`\`