# ☕ Омбре (Ombre Coffee) — Сайт и система бронирования

> Уютный лендинг кофейни с бронированием, защищённым бэкендом на Cloudflare Workers и собственной CRM-админкой. Telegram Mini App работает на локальной копии SDK.

**Live Demo:** https://alphastatex.github.io/ombre-coffee/  
**Админ-панель:** https://alphastatex.github.io/ombre-coffee/admin/
[![CI Tests](https://github.com/alphastatex/ombre-coffee/actions/workflows/ci.yml/badge.svg)](https://github.com/alphastatex/ombre-coffee/actions/workflows/ci.yml)

---

## 📸 Скриншоты

|          Главный экран          |    Меню и атмосфера    |
| :-----------------------------: | :--------------------: |
| ![Главный экран](docs/hero.png) | ![Меню](docs/menu.png) |

|    CRM-админка (Заявки)    |      Mini App в Telegram       |
| :------------------------: | :----------------------------: |
| ![Админка](docs/admin.png) | ![Mini App](docs/telegram.png) |

---

## 🏗 Архитектура и Безопасность

Проект использует гибридную архитектуру для обхода блокировок и защиты данных клиентов.

### 🛡️ Zero Trust (Нулевое доверие)

Ранее проект использовал открытый прокси и хранил пароль в коде. Теперь архитектура полностью безопасна:

1. **Защита от спама (Cloudflare Turnstile):** Форма бронирования защищена от ботов. Токен генерируется на клиенте и строго валидируется на сервере (через секретный ключ) перед сохранением заявки.
2. **Валидация `initData`:** Cloudflare Worker проверяет криптографическую подпись (HMAC-SHA256) от Telegram. Заявки из браузера проходят с пометкой, а поддельные данные блокируются.
3. **Секреты Cloudflare:** Токен бота, ID чата, пароль от админки и секретный ключ Turnstile хранятся в зашифрованных секретах (`wrangler secret`), а не в коде.
4. **XSS-защита:** Все входящие данные (имя, комментарий) экранируются на сервере перед отправкой в Telegram.
5. **Асинхронная отправка:** Благодаря `ctx.waitUntil()` форма отвечает клиенту моментально, а сообщение в Telegram улетает в фоне (защита от таймаутов).

### 🗄️ База данных

Используется **Cloudflare KV** для хранения заявок и их статусов (`Новая`, `В работе`, `Обработано`).

---

## ✨ Функционал

### Для клиентов (Сайт + Mini App)

- Бронирование столика (выбор даты, времени, количества гостей).
- **Защита от спама:** Невидимая проверка Cloudflare Turnstile (Managed Challenge) перед отправкой.
- Автоматическая маска для телефона.
- Валидация полей перед отправкой.
- **Telegram Mini App:** локальная копия `telegram-web-apps.js` (обход блокировок `telegram.org`), автоподстановка имени, нативная кнопка `MainButton`, адаптация под тему; `initData` валидируется воркером.
- **UI-полировка:** мобильный бургер с блокировкой скролла, SVG-логотип-зерно, параллакс зёрен вместо бегущей строки, blur-up hero и индикатор скролла.

### Для администратора (CRM-панель)

- Защищенный вход по паролю (через `Authorization: Bearer`).
- Удобная таблица заявок с сортировкой от новых к старым.
- Смена статуса заявки в один клик.
- Удаление заявок.
- **Экспорт в CSV** (с BOM для корректного открытия в Excel).

---

## 🛠 Стек технологий

| Категория        | Технологии                                    |
| :--------------- | :-------------------------------------------- |
| **Frontend**     | HTML5, CSS3, Vanilla JavaScript (ES-модули)   |
| **Типизация**    | TypeScript через JSDoc (`@ts-check`)          |
| **Бэкенд**       | Cloudflare Workers, Cloudflare KV             |
| **Безопасность** | Cloudflare Turnstile (Anti-spam), Bearer Auth |
| **Тесты**        | Vitest (юнит) + Playwright (E2E)              |
| **Линтинг**      | Biome                                         |
| **Деплой**       | GitHub Pages (статика), Wrangler (воркер)     |

---

## 📂 Структура проекта

```text
ombre-coffee/
├── index.html              # Разметка сайта
├── admin/
│   └── index.html          # CRM-админка (live: /admin/)
├── main.js                 # Логика фронтенда (бывший app.js)
├── telegram-web-apps.js    # Локальная копия SDK Telegram (обход блокировок)
├── styles.css              # Стили
├── utils.js                # Чистые функции (маска телефона)
├── utils.test.js           # Юнит-тесты Vitest
├── libs/                   # Локальные gsap.min.js и ScrollTrigger.min.js
├── tests/
│   └── smoke.spec.js       # 6 E2E-тестов Playwright
├── docs/                   # Скриншоты для README
└── tg-ombre-proxy/         # Бэкенд (Cloudflare Worker)
    ├── src/index.js        # API + Telegram + Turnstile + KV
    ├── admin.html          # Исходная версия админки (legacy)
    ├── .gitignore          # Игнорируем node_modules
    └── wrangler.toml       # Конфиг (KV биндинг)
```

---

## 🧪 Тесты

- `npm test` — 7 юнит-тестов (`utils.test.js`, Vitest).
- `npm run e2e` — 6 E2E-сценариев (`tests/smoke.spec.js`, Playwright).
- CI: `.github/workflows/ci.yml`.

---

## 🚀 Быстрый старт (Локально)

### 1. Фронтенд

```bash
# Клонировать репозиторий
git clone https://github.com/alphastatex/ombre-coffee.git
cd ombre-coffee

# Установить зависимости
npm install

# Запустить локально
npx serve .
```

### 2. Бэкенд (Cloudflare Worker)

```bash
cd tg-ombre-proxy

# Авторизация в Cloudflare
npx wrangler login

# Добавление секретов (Zero Trust)
npx wrangler secret put BOT_TOKEN
npx wrangler secret put CHAT_ID
npx wrangler secret put ADMIN_PASSWORD
npx wrangler secret put TURNSTILE_SECRET

# Деплой воркера
npx wrangler deploy
```

---

MIT © 2026 alphastatex
