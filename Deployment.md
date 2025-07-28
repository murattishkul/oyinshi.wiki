# 🚀 Развертывание

## Production на VPS

### 1. Подготовка сервера
```bash
# Обновление системы
sudo apt update && sudo apt upgrade -y

# Установка Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Установка PostgreSQL
sudo apt install postgresql postgresql-contrib
```

### 2. Настройка БД
```bash
sudo -u postgres psql
CREATE DATABASE oyinshi;
CREATE USER oyinshi_user WITH PASSWORD 'secure_password';
GRANT ALL PRIVILEGES ON DATABASE oyinshi TO oyinshi_user;
```
### 3. Клонирование и запуск
```bash
git clone https://github.com/murattishkul/oyinshi.git
cd oyinshi
npm install
npm run build
```
### 4. PM2 Setup
```bash
npm install -g pm2
pm2 start app.js --name oyinshi
pm2 startup
pm2 save
```
## Docker

### Dockerfile
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

### Docker Compose
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/oyinshi
    depends_on:
      - db
  
  db:
    image: postgres:13
    environment:
      POSTGRES_DB: oyinshi
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
```