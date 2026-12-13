<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-tailwind

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-tailwind)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-tailwind)
![License](https://img.shields.io/github/license/Trapar-waves/react-tailwind)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-tailwind)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-tailwind/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[English](../README.md) | [中文](./README-CN.md) | [日本語](./README-JP.md)

> Минимальный стартер React 19 + Tailwind CSS 4 на Rsbuild, TypeScript и Iconify.

![React Tailwind](../assets/readme/hero.svg)

![React Tailwind превью](../assets/readme/preview.jpeg)

## 🚀 Демо

[trapar-waves.github.io/react-tailwind](https://trapar-waves.github.io/react-tailwind/)

![Features](../assets/readme/headers/features.svg)

- **Современный UI фреймворк:** Построен на React (v19) для компонентно-ориентированного декларативного интерфейса.
- **Утилитарный подход к стилям:** Использует Tailwind CSS v4 (`tailwindcss`) вместе с `@tailwindcss/postcss`, обеспечивая гибкую и быструю разработку стилей с сохранением一致性.
- **Быстрый рабочий процесс разработки:** Использует Rsbuild (`@rsbuild/core` и `@rsbuild/plugin-react`) для оптимизированных сборок и эффективной работы сервера разработки.
- **Поддержка иконок:** Включает `@iconify/json` и `@iconify/tailwind4` для масштабируемых и настраиваемых иконок.
- **Типобезопасность:** Использует TypeScript (v5.9.x) для повышения надежности кода и обеспечения строгой проверки типов во время разработки.
- **Фокус на качестве кода:** Включает ESLint с `@antfu/eslint-config` для линтинга и применения лучших практик.
- **Git Hooks:** Интегрированы `husky` и `lint-staged` для проверок перед коммитом.

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **Фреймворк/библиотека:** React (v19)
- **Стилизация:** Tailwind CSS (`tailwindcss`)
- **Инструмент сборки:** Rsbuild (`@rsbuild/core`)
- **Язык:** TypeScript (v5.9.x)
- **Обработка CSS:** PostCSS и `@tailwindcss/postcss`
- **Линтинг:** ESLint и `@antfu/eslint-config`
- **Иконки:** Iconify (`@iconify/json`, `@iconify/tailwind4`)

Полный список зависимостей смотрите в [package.json](../package.json).

![Getting Started](../assets/readme/headers/getting-started.svg)

### Предварительные требования

- Node.js >= 24
- pnpm, npm или bun

### Установка

```bash
pnpm create trapar-waves
```

Другие пакетные менеджеры:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Затем выберите шаблон `react-tailwind`, установите зависимости командой `pnpm install` и запустите `pnpm dev`.

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/           # Статические ресурсы
├── src/              # Исходный код
│   ├── App.css       # Глобальные стили и импорты Tailwind
│   ├── App.tsx       # Основной компонент приложения
│   └── index.tsx     # Точка входа
├── rsbuild.config.ts # Конфигурация Rsbuild
├── tsconfig.json     # Конфигурация TypeScript
├── eslint.config.js  # Конфигурация ESLint
└── package.json      # Зависимости и скрипты проекта
```

## 🧹 Чек-лист

- [ ] Измените `name` и `description` в `package.json`
- [ ] Замените заголовок страницы и favicon
- [ ] Укажите своего правообладателя в `LICENSE`
- [ ] Удалите `release.yml` (он публикует пакет в npm) и ненужный `pages.yml`
- [ ] Задайте `BASE_PATH`, если сайт разворачивается по подпути
- [ ] Удалите демонстрационные данные

## 🧭 Какой шаблон выбрать

| Шаблон | Когда выбирать |
|---|---|
| React Tailwind | нужен минимальный каркас React + Tailwind |
| React Mantine Tailwind | нужны готовые компоненты Mantine вместе с утилитами Tailwind |
| React TanStack | нужны типобезопасный роутинг и кэш серверного состояния |
| React Ant Design Pro | нужен корпоративный каркас админки или дашборда |
| React Three MapLibre | нужны 3D-карты на MapLibre |
| React VisGL MapLibre | нужна масштабная геовизуализация на Deck.gl |
| Vue Tailwind | нужен минимальный каркас Vue 3 |
| CLI Template | нужен CLI на Node с бандлингом и цветными логами |
| LLM Template | нужно типизированное AI-приложение с тестами |

![Contributing](../assets/readme/headers/contributing.svg)

Участие приветствуется и высоко ценится! Пожалуйста, следуйте этим шагам для вклада:

1. Fork репозиторий
2. Создайте ветку для новой функции (`git checkout -b feature/amazing-feature`)
3. Зафиксируйте изменения (`git commit -m 'Add some amazing feature'`)
4. Отправьте изменения в ветку (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Автор

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **Профиль GitHub:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Ссылки

- **Репозиторий:** https://github.com/Trapar-waves/react-tailwind
- **Issues:** https://github.com/Trapar-waves/react-tailwind/issues
- **Сайт:** https://trapar-waves.github.io/website/
- **Документация:** https://trapar-waves.github.io/website/docs/

---

Название вдохновлено волнами трапар из «Эврики 7» — мы просто делаем шаблоны, которые на них катаются.
