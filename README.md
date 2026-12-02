# Krest Cord — MVP

Русскоязычный прототип приложения для сообществ и общения. Включает React-клиент, Express API, PostgreSQL/Prisma, Socket.IO и серверный адаптер Krest AI.

## Что реализовано
- Регистрация/вход, JWT в HttpOnly cookie, bcrypt-хеширование паролей.
- Профиль пользователя.
- Создание серверов и текстовых каналов.
- Отправка и получение сообщений; Socket.IO обновления в реальном времени.
- Личные диалоги через API и интерфейс.
- Krest AI: отдельный чат через OpenAI-compatible API (ключ только на сервере).
- Настройки темы и персонализация с предпросмотром и явным подтверждением.
- Базовые проверки доступа к серверам/каналам.

## Пока не реализовано
Звонки WebRTC, демонстрация экрана, мобильные сборки, загрузка файлов, реакции, роли/права, полноценная модерация, поиск и push-уведомления. В интерфейсе они не представлены как работающие функции. Это честный MVP, не production-ready сервис.

## Требования
Node.js 20+, npm 10+, Docker Desktop (или локальный PostgreSQL).

## Запуск
1. Скопируйте `.env.example` в `server/.env` и задайте `JWT_SECRET` (длинная случайная строка). Для AI задайте `AI_API_KEY`; без него чат Krest AI вернёт понятную ошибку.
2. Запустите PostgreSQL:
   ```bash
   docker compose up -d db
   ```
3. Установите зависимости:
   ```bash
   npm install
   ```
4. Создайте таблицы:
   ```bash
   npm run db:push
   ```
5. Запустите клиент и API:
   ```bash
   npm run dev
   ```
   Клиент: http://localhost:5173  
   API: http://localhost:4000/health

## AI-провайдер
В `server/.env`:
```env
AI_BASE_URL=https://api.openai.com/v1
AI_MODEL=gpt-4o-mini
AI_API_KEY=your_server_side_key
```
Сервер вызывает `POST {AI_BASE_URL}/chat/completions`. Не помещайте ключ в переменные `VITE_*` и не коммитьте `.env`.

## Структура
- `client/` — React + TypeScript + Tailwind.
- `server/` — Express, Socket.IO, Prisma.
- `server/prisma/schema.prisma` — схема PostgreSQL.

## Перед публичным запуском
Нужны HTTPS, надёжное хранение секретов, rate limiting, email verification/password reset, аудит безопасности, миграции, резервные копии, сканирование файлов, политики хранения данных, CSP/CSRF-защита и полноценные тесты. Для production cookie `secure` включается при `NODE_ENV=production`.

## PWA / установка на Android
Клиент содержит `manifest.webmanifest`, SVG-иконку и service worker. После публикации по HTTPS откройте сайт в Chrome на Android → меню ⋮ → «Установить приложение» или «Добавить на главный экран» (название пункта зависит от версии Chrome). Для полноценного офлайн-режима нужен дополнительный кеш данных; сейчас service worker кеширует оболочку и доступные GET-ресурсы, а API требует сеть.
