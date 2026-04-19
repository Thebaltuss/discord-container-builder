# Discord Container Builder

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)

A powerful visual builder for creating interactive Discord containers in real-time.

## 🔗 Live Demo
[Try the demo](https://discord-container-builder.owleo.org)

## ✨ Features

- 🛠 **Визуальный конструктор (Drag-and-Drop):** Добавляйте, удаляйте и меняйте местами блоки контента и кнопки.
- 🔄 **Двусторонняя синхронизация:** Редактируйте визуально или через YAML — изменения применяются мгновенно.
- 🗨 **Live Preview:** Полноценный предпросмотр сообщения в стиле Discord.
- 🏗 **Поддержка компонентов:** Кнопки (Styles: Primary, Secondary, Success, Danger), Action Rows, Секции, Изображения и Сепараторы.
- 📝 **Markdown:** Полная поддержка Discord Markdown в текстовых блоках.
- 💾 **Автосохранение:** Ваш прогресс сохраняется в LocalStorage.

## 🚀 Быстрый старт

### Требования
- Node.js (версия 18 или выше)
- npm / yarn / pnpm

### Установка

1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/thebaltusss/wolfguard-builder.git
   cd wolfguard-builder
   ```

2. Установите зависимости:
   ```bash
   npm install
   ```

3. Запустите сервер для разработки:
   ```bash
   npm run dev
   ```

4. Откройте `http://localhost:3000` в браузере.

## 📦 Сборка и Деплой (Cloudflare Pages)

Для деплоя на Cloudflare Pages выполните сборку:
```bash
npm run build
```
Загрузите содержимое папки `dist` в Cloudflare Pages.

## 🛠 Технологии

- **Frontend:** React + TypeScript
- **Стилизация:** Tailwind CSS
- **Анимации:** Framer Motion (motion/react)
- **Иконки:** Lucide React
- **Парсинг:** JS-YAML, React-Markdown
