# 🐰 RabbitMQ Docker для Mac

Простой и удобный запуск RabbitMQ в Docker на Mac с доступом из XAMPP и других приложений. Идеальное решение для локальной разработки с очередями сообщений.

![Docker](https://img.shields.io/badge/Docker-✓-blue)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.13-green)
![Mac](https://img.shields.io/badge/Platform-macOS-lightgrey)
![PHP](https://img.shields.io/badge/PHP-Compatible-orange)

## 🚀 Быстрый старт

### 1. Клонирование и запуск
```bash
git clone <your-repo>
cd rabbitmq-docker
docker-compose up -d
```

### 2. Проверка работы
```bash
# Проверка статуса
docker-compose ps

# Проверка логов
docker-compose logs --tail=20

# Проверка веб-интерфейса
open http://localhost:15762
```

### 3. Доступ к интерфейсам
| Сервис | URL | Параметры доступа |
|--------|-----|-------------------|
| 🖥️ **Веб-интерфейс** | http://localhost:15762 | `guest` / `guest` |
| 🔌 **AMQP порт** | `localhost:5672` | `guest` / `guest` |
| 📊 **Prometheus метрики** | http://localhost:15692 | - |

## 📋 Функциональность

✅ **Полностью настроенный RabbitMQ в Docker**  
✅ **Веб-интерфейс управления на порту 15762**  
✅ **Поддержка XAMPP и локальных приложений**  
✅ **Преднастроенные пользователи и права**  
✅ **Сохраняемые данные (томы Docker)**  
✅ **Автоматический перезапуск**  

## 🛠 Технические детали

### Архитектура проекта
```
rabbitmq-docker/
├── docker-compose.yml      # Конфигурация Docker
├── config/
│   ├── rabbitmq.conf       # Настройки RabbitMQ
│   └── definitions.json    # Пользователи и права
├── data/                   # Сохраняемые данные
└── logs/                   # Логи (опционально)
```

### Конфигурация Docker
```yaml
# Основные параметры
image: rabbitmq:3.13-management-alpine
ports:
  - "5672:5672"     # AMQP протокол
  - "15762:15672"   # Веб-интерфейс
environment:
  RABBITMQ_DEFAULT_USER: guest
  RABBITMQ_DEFAULT_PASS: guest
```

## 💻 Подключение из приложений

### PHP (XAMPP)
```php
<?php
// Простое подключение
$connection = new AMQPConnection([
    'host' => 'localhost',
    'port' => 5672,
    'vhost' => '/',
    'login' => 'guest',
    'password' => 'guest'
]);

$connection->connect();
echo "✅ Успешное подключение к RabbitMQ!";
?>
```

### Node.js
```javascript
const amqp = require('amqplib');

async function connect() {
    const connection = await amqp.connect('amqp://guest:guest@localhost:5672');
    console.log('✅ Подключено к RabbitMQ');
}
```

### Python
```python
import pika

connection = pika.BlockingConnection(
    pika.ConnectionParameters(
        host='localhost',
        port=5672,
        credentials=pika.PlainCredentials('guest', 'guest')
    )
)
print('✅ Подключено к RabbitMQ')
```

### Java
```java
ConnectionFactory factory = new ConnectionFactory();
factory.setHost("localhost");
factory.setPort(5672);
factory.setUsername("guest");
factory.setPassword("guest");
Connection connection = factory.newConnection();
```

## 🔧 Установка расширения AMQP для PHP

### Для XAMPP на Mac:
```bash
# 1. Установите rabbitmq-c
brew install rabbitmq-c

# 2. Установите расширение AMQP
sudo pecl install amqp

# 3. Добавьте в php.ini XAMPP
echo "extension=amqp.so" >> /Applications/XAMPP/xamppfiles/etc/php.ini

# 4. Перезапустите Apache
sudo /Applications/XAMPP/xamppfiles/xampp restart
```

### Проверка установки:
```php
<?php
if (extension_loaded('amqp')) {
    echo '✅ Расширение AMQP установлено';
} else {
    echo '❌ Расширение AMQP не установлено';
}
?>
```

## 📊 Управление контейнером

### Основные команды
```bash
# Запуск в фоновом режиме
docker-compose up -d

# Остановка
docker-compose down

# Перезапуск
docker-compose restart

# Просмотр логов в реальном времени
docker-compose logs -f

# Проверка статуса
docker-compose ps

# Вход в контейнер
docker exec -it rabbitmq-mac bash

# Проверка состояния RabbitMQ
docker exec rabbitmq-mac rabbitmqctl status
```

### Очистка и пересоздание
```bash
# Полная очистка (удаляет данные!)
docker-compose down -v

# Пересоздание с нуля
docker-compose up -d --force-recreate
```

## 🎯 Пример использования

### Отправка и получение сообщений (PHP)
```php
<?php
$connection = new AMQPConnection([
    'host' => 'localhost',
    'port' => 5672,
    'login' => 'guest',
    'password' => 'guest'
]);
$connection->connect();

// Создание канала
$channel = new AMQPChannel($connection);

// Создание обменника
$exchange = new AMQPExchange($channel);
$exchange->setName('test_exchange');
$exchange->setType(AMQP_EX_TYPE_DIRECT);
$exchange->declareExchange();

// Создание очереди
$queue = new AMQPQueue($channel);
$queue->setName('test_queue');
$queue->declareQueue();
$queue->bind('test_exchange', 'test_key');

// Отправка сообщения
$exchange->publish('Привет, RabbitMQ!', 'test_key');
echo "✅ Сообщение отправлено\n";

// Получение сообщения
$message = $queue->get();
if ($message) {
    echo "✅ Получено: " . $message->getBody() . "\n";
    $queue->ack($message->getDeliveryTag());
}
?>
```

## 🔍 Мониторинг и диагностика

### Проверка здоровья
```bash
# Скрипт проверки
./check_rabbitmq.sh
```

Содержимое `check_rabbitmq.sh`:
```bash
#!/bin/bash
echo "🔍 Проверка RabbitMQ..."
echo "1. Статус контейнера: $(docker-compose ps --format '{{.Status}}')"
echo "2. Веб-интерфейс: $(curl -s -o /dev/null -w "%{http_code}" http://localhost:15762)"
echo "3. AMQP порт: $(nc -z localhost 5672 && echo '✅ Открыт' || echo '❌ Закрыт')"
echo "4. Пользователи:"
docker exec rabbitmq-mac rabbitmqctl list_users
```

### Полезные команды RabbitMQ
```bash
# Список очередей
docker exec rabbitmq-mac rabbitmqctl list_queues

# Список обменников
docker exec rabbitmq-mac rabbitmqctl list_exchanges

# Статистика
docker exec rabbitmq-mac rabbitmqctl list_connections
docker exec rabbitmq-mac rabbitmqctl list_channels
```

## 🐛 Устранение неполадок

### Проблема: "Connection refused"
**Решение:**
```bash
# Проверьте, запущен ли контейнер
docker-compose ps

# Проверьте логи
docker-compose logs rabbitmq

# Проверьте порты
docker-compose port rabbitmq 15672
```

### Проблема: Не устанавливается расширение AMQP
**Решение:**
```bash
# Обновите PECL
sudo pecl channel-update pecl.php.net

# Установите заново
sudo pecl uninstall amqp
sudo pecl install amqp
```

### Проблема: RabbitMQ не запускается
**Решение:**
```bash
# Полная очистка
docker-compose down -v
docker system prune -f

# Запуск с логами
docker-compose up  # без -d
```

## 📈 Производительность

### Настройки для оптимизации
```conf
# В config/rabbitmq.conf
consumer_timeout = 7200000
channel_max = 2047
heartbeat = 60
default_vhost = /
```

### Мониторинг ресурсов
```bash
# Использование памяти
docker stats rabbitmq-mac

# Логи в реальном времени
docker-compose logs -f --tail=50
```

## 🤝 Вклад в проект

1. Форкните репозиторий
2. Создайте ветку для новой функции (`git checkout -b feature/amazing`)
3. Зафиксируйте изменения (`git commit -m 'Add amazing feature'`)
4. Отправьте в ветку (`git push origin feature/amazing`)
5. Откройте Pull Request

## 👨‍💻 Автор

**Иван Потоворов**
- GitHub: [@ivanpotvorov](https://github.com/Ivan2000-web)
- Проект: RabbitMQ Docker для Mac

---

⭐ **Если этот проект был полезен, поставьте звезду на GitHub!** ⭐

---

## 🎉 Поздравляем!

Теперь у вас есть полностью функциональный RabbitMQ для локальной разработки! 🚀

**Дальнейшие шаги:**
1. Настройте виртуальные хосты для разных проектов
2. Создайте отдельных пользователей для разных приложений
3. Настройте политики очередей
4. Изучите продвинутые паттерны RabbitMQ

**Полезные ссылки:**
- [Документация RabbitMQ](https://www.rabbitmq.com/documentation.html)
- [AMQP расширение для PHP](https://github.com/php-amqp/php-amqp)
- [Docker документация](https://docs.docker.com/)

---
*Последнее обновление: 2026-02-08*