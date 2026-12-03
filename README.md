# Bang & Olufsen — Landing Page

Адаптивний лендінг преміальної аудіо- та відеотехніки **Bang & Olufsen**, розроблений у межах лабораторної роботи з верстки та архітектури фронтенду за методологіями **BEM** та **SMACSS**.

## Живе демо та макет
- **GitHub Pages (Live Demo):** https://ddasdawfr.github.io/landing-bang-olufsen/
- **Репозиторій проєкту:** https://github.com/ddasdawfr/landing-bang-olufsen

---

## Стек технологій та інженерні рішення

- **Шаблонізація (Pug):** компонентна структура сторінки (`layouts`, `pages`, `components`, `includes`, `mixins`), винесення повторюваних елементів у міксини (`+btn`, `+icon`, `+picture`) та відокремлення контенту від розмітки у шар даних (`src/data/landing.pug`).
- **Архітектура стилів (SCSS + BEM + SMACSS):**
  - `abstracts/` — дизайн-токени (кольори, шрифтові пари, змінні сітки, брейкпоінти, міксини медіа-запитів);
  - `base/` — нормалізація стилів, підключення локальних шрифтів (`Manrope` у форматі `.woff2`) та базові правила типографіки;
  - `layout/` — 12-колонкова адаптивна сітка (`CSS Grid`), контейнери та основні каркасні секції;
  - `modules/` — незалежні повторно використовувані BEM-блоки (`header`, `nav`, `hero`, `product-card`, `category-card`, `about`, `contacts`, `btn`, `form`);
  - `state/` — стани інтерактивності (`is-open`, ховери, фокуси, стани валідації полів).
- **Адаптивність (Mobile-First):** верстка реалізована для мобільних пристроїв (`320px`), планшетів (`744px`) та десктопів (`1260px`) з використанням респонсивних зображень (`<picture>`, `srcset`, сучасний формат `.webp`).
- **Інтерактивність без JavaScript:** виїзне меню навігації (`:target`), плавна прокрутка до секцій, мікровзаємодії карток і кнопок, а також нативна HTML5-валідація форми зворотного зв'язку.
- **Збірка та контроль якості:** Vite, Stylelint, Prettier, автоматичний деплой на GitHub Pages через GitHub Actions.

---

## Структура проєкту

```text
landing-bang-olufsen/
├── docs/                  # Скріншоти перевірок для звіту
├── public/                # Статичні ассети та оптимізовані зображення (.webp)
├── src/
│   ├── data/              # Дані секцій, товарів та категорій (landing.pug)
│   ├── includes/          # Допоміжні включення (SVG-спрайт)
│   ├── layouts/           # Базовий HTML-шаблон сторінки (main.pug)
│   ├── mixins/            # Pug-міксини (+btn, +icon, +picture)
│   ├── pages/             # Сторінки проєкту (index.pug)
│   └── styles/            # SCSS-архітектура за методологією SMACSS
│       ├── abstracts/
│       ├── base/
│       ├── layout/
│       ├── modules/
│       └── state/
├── index.html
├── package.json
└── vite.config.js
```
Верифікація та тестування якості
1. Відповідність макету (Pixel Perfect)
Перевірка геометричної точності сітки, відступів та типографіки проведена за допомогою розширення PerfectPixel для мобільного (320px) та десктопного (1260px) брейкпоінтів.
Мобільна версія (320px)
Десктопна версія (1260px)

2. Валідація коду (W3C Validators)
#### W3C Markup Validation Service (HTML5)
![W3C Markup Validation Service (HTML5)](./docs/w3c-html.png)

#### W3C Markup Validation Service (CSS3)
![W3C Markup Validation Service (CSS3)](./docs/w3c-css.png)

### 3. Продуктивність та доступність (Google PageSpeed Insights)

#### Десктопна версія (Desktop)
![Google PageSpeed Insights Desktop](./docs/pagespeed-desktop.png)

#### Мобільна версія (Mobile)
![Google PageSpeed Insights Mobile](./docs/pagespeed-mobile.png)
Локальний запуск проєкту

# Встановлення залежностей
npm install

# Запуск режиму розробки
npm run dev

# Збірка продакшн-версії
npm run build

# Попередній перегляд зібраного проєкту
npm run preview
