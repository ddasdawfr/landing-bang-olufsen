# Bang & Olufsen — Адаптивний лендінг (Лабораторна робота №10)

Фінальний проєкт з верстки адаптивного лендінгу за макетом Figma без використання JavaScript та сторонніх CSS-фреймворків.

- **Варіант:** 1 (Bang & Olufsen, сторінка v2 B&O)
- **Методологія організації стилів:** BEM + SMACSS
- **Макет Figma:** [https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6817-432&t=tAUceb5DWq1YiU9g-0](https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6817-432&t=tAUceb5DWq1YiU9g-0)
- **Демо (GitHub Pages):** [https://ddasdawfr.github.io/landing-bang-olufsen/](https://ddasdawfr.github.io/landing-bang-olufsen/)

---

## Команди запуску

```bash
# Встановлення залежностей
npm install

# Запуск локального сервера розробки (Vite)
npm run dev

# Збірка проєкту для продакшену
npm run build

# Попередній перегляд зібраного проєкту
npm run preview

# Перевірка стилів та форматування (Stylelint + Prettier)
npm run lint

# Автоматичне форматування коду
npm run format

# Оптимізація зображень (генерація AVIF, WebP та ресайз із raw-images/)
npm run images
```

---

## Декомпозиція сторінки на БЕМ-блоки

### Layout-області (SMACSS `layout/`, префікс `l-`)

- `.l-container` — центрування контенту з обмеженням `max-width: 1260px` та адаптивними бічними полями (`margin` сітки).
- `.l-grid` — модульна 2/6/12-колонкова CSS Grid-сітка (з модифікатором `.l-grid--debug` для візуальної звірки з макетом).
- `.l-header` — позиціонування шапки сторінки поверх першого екрана.
- `.l-main` — основний потік секцій сторінки.
- `.l-footer` — нижня повноширинна область сторінки.

### БЕМ-блоки (SMACSS `modules/`)

- `header` — верхня панель навігації (логотип, кнопка дзвінка з появою номера при наведенні, тригер відкриття меню).
- `logo` — векторний логотип Bang & Olufsen.
- `icon-link` — інтерактивна іконка-кнопка (`--phone`, `--menu`, `--close`) зі станами `hover`, `active` та `focus-visible`.
- `menu` — повноекранне навігаційне меню-оверлей, реалізоване без JS (`#menu-toggle:checked ~ .menu`).
- `nav` — список якірних посилань навігації всередині меню.
- `hero` — перший екран із повноширинним фоновим зображенням (`<picture>` + `object-fit`) та головним заголовком `h1`.
- `section-title` — уніфікований заголовок секцій сторінки.
- `recommended` — секція «Recommended» із сіткою карток товарів.
- `product-card` — картка товару (зображення, назва, опис, ціна).
- `categories` — секція «Sound. Vision. It’s your feeling.» з асиметричною сіткою категорій (8+4 / 4+8 колонок на десктопі).
- `category-card` — картка категорії з двома зображеннями та назвою.
- `about` — секція «Timeless, for 50 years and counting» із повноширинним фото та текстовим блоком на акцентному фоні (`#FCFAEF`).
- `contacts` — секція «Contact us» (форма зворотного зв'язку та контактні дані компанії).
- `form` — форма зворотного зв'язку з HTML-валідацією.
- `field` — уніфікований блок поля вводу (`default`, `hover`, `:focus-visible`, `:not(:placeholder-shown)`, `:user-invalid`, модифікатор `field--textarea`).
- `button` — акцентна кнопка (`#F98921`) зі станами `default`, `hover`, `:active` та модифікатором `button--full-width`.
- `contact-info` — блок контактної інформації з активними посиланнями `tel:` та `mailto:`.
- `banner` — нижній повноширинний декоративний фотобанер.

### Глобальні стани (SMACSS `state/`, префікси `is-` / `has-`)

- `.is-open`, `.is-hidden`, `.is-active` — класи керування станами видимості й активності.

---

## Архітектура стилів (BEM + SMACSS)

Іменування класів виконано за методологією **BEM** (`block__element--modifier`), а файлова структура організована за категоріями **SMACSS**:

```text
src/styles/
├── abstracts/   # SCSS-змінні (дизайн-токени), мапи брейкпоінтів, функції та міксини (не генерують CSS)
├── base/        # Скидання стилів (reset), підключення шрифту Manrope (@font-face), базові тегові стилі (без класів)
├── layout/      # Великі каркасні області та сітка з префіксом .l- (.l-container, .l-grid)
├── modules/     # Ізольовані БЕМ-блоки (один блок — один SCSS-partial)
├── state/       # Глобальні класи станів із префіксами .is- / .has- (.is-open, .is-hidden)
├── theme/       # CSS Custom Properties (:root) та кольорова палітра
└── main.scss    # Єдина точка входу, що визначає порядок каскаду
```

### Порядок каскаду та правила стилізації

1. Підключення у `main.scss` іде від загального до конкретного: `theme` -> `base` -> `layout` -> `modules` -> `state`.
2. У директорії `base/` використовуються виключно селектори тегів; у `modules/` заборонені селектори за `id`, вкладені тегові селектори та `!important`.
3. БЕМ-блоки не задають власних зовнішніх відступів (`margin`) чи позиціонування — це делегується батьківському блоку через БЕМ-мікс (наприклад, `class="product-card recommended__item"`).
4. Правила Stylelint (`selector-class-pattern`) налаштовані на перевірку як класичного BEM, так і SMACSS-префіксів `l-`, `is-`, `has-`.
