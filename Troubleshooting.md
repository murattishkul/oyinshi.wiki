# 🐛 Решение проблем

## Частые ошибки

### "Error handling message"
**Причина:** Ошибка в обработке сообщения
**Решение:**
1. Проверьте логи: `pm2 logs oyinshi`
2. Перезапустите бота: `pm2 restart oyinshi`

### "Database connection error"
**Причина:** Проблемы с подключением к БД
**Решение:**
1. Проверьте DATABASE_URL в .env
2. Убедитесь, что PostgreSQL запущен
3. Проверьте права доступа к БД

### "Webhook failed"
**Причина:** Проблемы с HTTPS или сертификатом
**Решение:**
1. Используйте polling для разработки
2. Настройте SSL сертификат для продакшена
3. Проверьте доступность webhook URL

## Отладка

### Включение детального логирования
```javascript
// В начале app.js
console.log = (...args) => {
  const timestamp = new Date().toISOString();
  originalLog(`[${timestamp}]`, ...args);
};
```

### Тестирование webhook
```bash
curl -X POST https://your-domain.com/webhook \
  -H "Content-Type: application/json" \
  -d '{"test": true}'
```

## Мониторинг

### Healthcheck endpoint
```javascript
app.get('/health', (req, res) => {
  res.json({ status: 'OK', timestamp: new Date().toISOString() });
});
```

### Alerts настройка
- Настройте уведомления при падении PM2 процесса
- Мониторинг использования памяти и CPU
- Проверка доступности БД