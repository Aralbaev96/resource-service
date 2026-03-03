# StackoverKata - Profile-Service
## Настройка и запуск проекта
### Предварительные требования
- Java 17 или выше
- PostgreSQL (локально или удаленно)
- IntelliJ IDEA

### Структура конфигурации
- `application.yml` - общие настройки для всех профилей
- `application-local.yml` - настройки для локального профиля
- `application-dev.yml` - настройки для dev профиля

### Настройка базы данных
#### Для локального профиля
Убедитесь, что PostgreSQL запущен и база данных доступна:
- URL: jdbc:postgresql://localhost:<номер порта, например, 5432>/stackover_resource_service
- Пользователь: укажите пользователя для вашей локальной базы данных (например, postgres)
- Пароль: укажите пароль для вашей локальной базы данных (например, postgres)

База данных создается автоматически через Liquibase.

#### Для dev профиля
Настройте доступ к dev базе данных согласно вашей инфраструктуре.

### Для профиля LOCAL:
- `Run` → `Edit Configurations`
- Нажмите `+` → `Application`

#### Настройте:
* `Name:` ResourceServiceApplication - Local
* `Main class:` stackover.resource.service.ResourceServiceApplication
* `VM options:` -Dspring.profiles.active=local
* `Environment variables:` LOCAL_DB_PROTOCOL=jdbc;LOCAL_DB=postgresql;LOCAL_DB_HOST=localhost;LOCAL_DB_PORT=5432;LOCAL_DB_NAME=stackover_resource_service;LOCAL_DB_USER=postgres;LOCAL_DB_PASS=postgresql;LOCAL_DB_SSL=false;LOCAL_DB_ENCODING=UTF-8;LOCAL_DB_TIMEZONE=UTC;LOCAL_DB_PUBLIC_KEY=true

### Для профиля DEV:
Создайте еще одну конфигурацию
* `Name:` ResourceServiceApplication - Dev
* `Main class:` stackover.resource.service.ResourceServiceApplication
* `VM options:` -Dspring.profiles.active=dev
* `Environment variables:` DEV_DB_PROTOCOL=jdbc;DEV_DB=postgresql;DEV_DB_HOST=dev-server;DEV_DB_PORT=5432;DEV_DB_NAME=stackover_resource_service;DEV_DB_USER=dev_username;DEV_DB_PASS=dev_password;DEV_DB_SSL=true;DEV_DB_ENCODING=UTF-8;DEV_DB_TIMEZONE=Europe/Moscow;DEV_DB_PUBLIC_KEY=true