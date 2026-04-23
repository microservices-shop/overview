# Интернет-магазин электроники

Микросервисное приложение с аутентификацией, каталогом товаров, корзиной и системой заказов

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.128--0.135-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16--18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-1.18-6BA81E?style=for-the-badge)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-4.2-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![FastStream](https://img.shields.io/badge/FastStream-0.6-00C7B7?style=for-the-badge)
![httpx](https://img.shields.io/badge/httpx-0.28-0096D6?style=for-the-badge)
![Pydantic](https://img.shields.io/badge/Pydantic-2.12-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![structlog](https://img.shields.io/badge/structlog-25.5-000000?style=for-the-badge)
![Pytest](https://img.shields.io/badge/Pytest-9.0-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-24-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-1.29-009639?style=for-the-badge&logo=nginx&logoColor=white)

## Архитектура системы

Проект построен на микросервисной архитектуре с единой точкой входа через Nginx и API Gateway. Каждый сервис имеет собственную базу данных PostgreSQL (Database per Service). Взаимодействие происходит синхронно через REST API и асинхронно через RabbitMQ.

**5 микросервисов:**
- **API Gateway** — централизованная аутентификация, авторизация и маршрутизация
- **Auth Service** — вход через Google OAuth 2.0, JWT токены, выход из аккаунта
- **Product Service** — каталог товаров, резервирование товаров, панель администратора
- **Cart Service** — корзины покупателей со снапшотами товаров
- **Order Service** — оформление и оплата заказов, оркестрация распределённых транзакций

**Инфраструктура:**
- **Nginx** — раздаёт React SPA и проксирует `/api/*` на API Gateway
- **RabbitMQ** — очистка корзины после оплаты, таймеры заказов, возврат товаров на склад при отмене
- **PostgreSQL** — отдельная БД для каждого сервиса (4 базы)

**Клиентская часть:**
- **Frontend** — React SPA с каталогом, корзиной, оформлением заказов и админ-панелью

## Структура проекта

```
microservices-shop/
├── api-gateway/          
├── auth-service/         
├── product-service/      
├── cart-service/         
├── order-service/        
├── frontend/      
├── nginx/                
└── docker-compose.yml
```

## Описание сервисов

### API Gateway
**Порт:** 8000  
**Репозиторий:** [microservices-shop/api-gateway](https://github.com/microservices-shop/api-gateway)

Единая точка входа для всех клиентских запросов. Проверяет JWT токены, определяет права доступа (публичный/user/admin) и маршрутизирует запросы к микросервисам. Внутренние сервисы получают уже валидированные данные пользователя через заголовки и не проверяют токены повторно. Каждому запросу присваивается уникальный Request ID для сквозной трассировки через все сервисы. При сетевых сбоях — retry с exponential backoff.

---

### Auth Service
**Порт:** 8001  
**Репозиторий:** [microservices-shop/auth-service](https://github.com/microservices-shop/auth-service)

Аутентификация через Google OAuth 2.0. Пользователь нажимает «Войти через Google», сервис получает данные профиля, создаёт аккаунт (если первый вход) и выдаёт JWT токены: access (15 мин) и refresh (30 дней). Реализован Token Rotation — при каждом обновлении старый refresh токен отзывается. Поддерживает выход из аккаунта (с текущего устройства или со всех сразу), редактирование профиля и систему ролей user/admin.

---

### Product Service
**Порт:** 8002  
**Репозиторий:** [microservices-shop/product-service](https://github.com/microservices-shop/product-service)

Каталог товаров с категориями и динамическими характеристиками (JSONB). Админ создаёт категории, определяет для них набор атрибутов (RAM, CPU, диагональ экрана и т.д.), а сервис валидирует характеристики при создании товаров. Каталог поддерживает пагинацию, фильтрацию, поиск и сортировку. При оформлении заказа атомарно уменьшает количество товара на складе через SELECT FOR UPDATE — это предотвращает продажу последнего товара двум покупателям одновременно. При изменении цены, наличия или удалении товара — уведомляет корзины через webhooks (eventual consistency).

---

### Cart Service
**Порт:** 8003  
**Репозиторий:** [microservices-shop/cart-service](https://github.com/microservices-shop/cart-service)

Корзина покупателя со Snapshot Pattern — при добавлении товара сохраняется локальная копия данных (цена, название, изображение), поэтому просмотр корзины работает без обращения к другим сервисам. Product Service уведомляет об изменениях через webhooks, корзина автоматически отображает новую цену, пометки «нет в наличии» и «товар удалён». Недоступные товары снимаются с выбора и исключаются из расчёта стоимости. После оплаты заказа купленные позиции очищаются через RabbitMQ.

---

### Order Service
**Порт:** 8004  
**Репозиторий:** [microservices-shop/order-service](https://github.com/microservices-shop/order-service)

Оркестратор оформления заказов, реализующий паттерн Orchestration Saga. Координирует Cart Service и Product Service: забирает выбранные товары из корзины, резервирует на складе, создаёт заказ со снапшотами и запускает 15-минутный таймер оплаты через RabbitMQ TTL + Dead Letter Exchange (без cron-задач). При таймауте — отменяет заказ и возвращает товары. При оплате — очищает корзину. Защита от двойных кликов через Idempotency-Key: при повторном оформлении с тем же составом корзины продлевается таймер существующего заказа вместо создания нового. Покрытие тестами 90% (pytest + testcontainers).

---

### Frontend
**Порт:** 80 (через Nginx)  
**Репозиторий:** [microservices-shop/frontend](https://github.com/microservices-shop/frontend)

React SPA (React 18 + TypeScript + Vite) с минималистичным чёрно-белым дизайном. Каталог товаров с фильтрацией, поиском и сортировкой. Корзина разделена на доступные и недоступные товары — отображает изменения цен и пометку «закончился». При оформлении заказа пользователь видит процесс резервирования, состав заказа с ценами и кнопку оплаты. История заказов с пагинацией и детальным просмотром каждого заказа. Для администраторов — панель управления товарами, категориями и определениями атрибутов с формой создания/редактирования товара.

## Запуск проекта

1. **Клонировать репозиторий overview** в директорию microservices-shop:
   ```bash
   git clone https://github.com/microservices-shop/overview.git microservices-shop
   cd microservices-shop
   ```

2. **Клонировать сервисы**:
   ```bash
   git clone https://github.com/microservices-shop/api-gateway.git
   git clone https://github.com/microservices-shop/auth-service.git
   git clone https://github.com/microservices-shop/product-service.git
   git clone https://github.com/microservices-shop/cart-service.git
   git clone https://github.com/microservices-shop/order-service.git
   git clone https://github.com/microservices-shop/frontend.git
   ```

3. **Создать Docker сеть:**
   ```bash
   docker network create shop_network
   ```

4. **Настроить переменные окружения** в каждом сервисе:
   ```bash
   # В каждой директории сервиса
   cp .env.example .env
   # Отредактировать .env файлы
   ```

5. **Настроить Google OAuth 2.0** — см. [README auth-service](https://github.com/microservices-shop/auth-service)

6. **Запустить в каждом сервисе:**
   ```bash
   docker-compose up --build -d
   ```

7. **Открыть приложение:** http://localhost
