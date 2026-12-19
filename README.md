# Контур

Мессенджер и документы для компаний. Всё шифруется прямо на устройстве, сервер хранит только зашифрованные данные и прочитать их не может. Есть веб и приложение для iPhone, сообщения и документы синхронизируются между ними. Пока это MVP с демо данными.

## На чём сделано

- Веб: React, Vite, Zustand
- Телефон: React Native, Expo
- Бэкенд: NestJS, Socket.IO
- Хранение: PostgreSQL, Redis, MinIO
- Шифрование: Argon2id, XChaCha20-Poly1305
- Запуск: Docker

## Как запустить

Нужны Node.js 22 и Docker.

```bash
npm install
npm run env:init
npm run build
npm run infra:up
npm run dev:web
```

Открыть http://localhost:5173 и ввести фразу `demo-2026`.

Для телефона нужен Expo Go и та же Wi-Fi сеть:

```bash
cd apps/mobile
npm install
npm start
```
