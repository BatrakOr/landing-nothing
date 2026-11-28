README
· MD

# Landing Nothing

Адаптивний лендінг бренду **Nothing**, зверстаний за макетом Figma без JavaScript.
Лабораторна робота №10 «CSS-методології та робочий процес верстки».

- **Варіант:** 2 — Nothing, методологія **BEM + ITCSS**
- **Макет:** https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6802-139&p=f&t=d1XnaA51BUX14HKE-0
- **Демо:** https://batrakor.github.io/landing-nothing/

## Стек

Vite · Pug · SCSS · PostCSS (Autoprefixer + Browserslist) · sharp (оптимізація зображень) · Prettier · Stylelint · husky + lint-staged · GitHub Actions + GitHub Pages.

Без JavaScript у браузері, без фреймворків і UI-бібліотек.

## Команди

| Команда           | Що робить                                                           |
| ----------------- | ------------------------------------------------------------------- |
| `npm install`     | встановлює залежності й налаштовує husky                            |
| `npm run dev`     | dev-сервер Vite з hot reload                                        |
| `npm run build`   | продакшн-збірка в `dist/`                                           |
| `npm run preview` | локальний перегляд зібраного сайту                                  |
| `npm run lint`    | Stylelint для SCSS + `prettier --check`                             |
| `npm run format`  | форматування всього проєкту Prettier                                |
| `npm run images`  | генерує AVIF / WebP / PNG із `src/raw-images` у `src/assets/images` |

Оригінали зображень лежать у `src/raw-images`. Імена файлів з суфіксом `-mobile`, `-tablet`, `-desktop` (або `-phone`) обробляються як окремі кадри для екрана, інші нарізаються на ширини 400 / 800 / 1400.

## Структура проєкту

```
src/
├── pages/index.pug        # сторінка
├── layouts/main.pug       # каркас: head, шрифти, меню
├── components/            # Pug-компоненти секцій (header, menu, hero, ...)
├── mixins/                # picture, art-picture, product-card, category-card
├── data/                  # дані сторінки (масиви об'єктів для each)
├── includes/              # SVG-іконки та логотип (інлайн через include)
├── raw-images/            # оригінали зображень
├── assets/images/         # результат npm run images
└── styles/                # SCSS за ITCSS (див. нижче)
```

## Декомпозиція на BEM-блоки

| Блок             | Призначення                                                   | Елементи / модифікатори                                                                                   |
| ---------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `c-page`         | каркас сторінки, міксовий блок для зовнішніх відступів секцій | `__body`, `__section`, `__menu`, `__banner`, `--categories`, `--after-banner`, `--contacts`               |
| `c-header`       | шапка з логотипом, телефоном і бургером                       | `__inner`, `__logo`, `__actions`, `__phone`, `__phone-text`, `__menu`                                     |
| `c-menu`         | повноекранне меню-оверлей                                     | `__header`, `__logo`, `__close`, `__nav`, `__list`, `__item`, `__link`, `__contact`, `__phone`, `__order` |
| `c-hero`         | перший екран із зображенням і заголовком                      | `__header`, `__media`, `__image`, `__container`, `__title`                                                |
| `c-section`      | заголовок секції (спільний для всіх секцій)                   | `__title`                                                                                                 |
| `c-product-card` | картка товару в «Recommended»                                 | `__image`, `__image-file`, `__title`, `__desc`, `__intro`, `__price`, `--phone`, `--ear`                  |
| `c-recommended`  | секція товарів                                                | `__grid`, `__item`                                                                                        |
| `c-category`     | рядок категорії із двох фото                                  | `__gallery`, `__media`, `__image`, `__title`, `--wide`, `--narrow`                                        |
| `c-categories`   | секція категорій                                              | `__heading`, `__list`, `__item`, `__footer`, `__button`                                                   |
| `c-button`       | кнопка (default / hover / pressed)                            | використовується з міксами                                                                                |
| `c-field`        | поле вводу й textarea                                         | `__control`, `--textarea`                                                                                 |
| `c-banner`       | повноширинний банер із текстурою                              | `__image`                                                                                                 |
| `c-about`        | блок «About us»                                               | `__title`, `__content`, `__paragraph`                                                                     |
| `c-contacts`     | форма та контакти                                             | `__grid`, `__form`, `__field`, `__submit`, `__info`, `__list`, `__block`, `__label`, `__value`            |

Однакові за виглядом елементи — це один блок: усі кнопки це `c-button`, усі поля `c-field`, усі заголовки секцій `c-section__title`. Зовнішні відступи й розташування блоку задає батьківський елемент через **мікс**, наприклад `c-category` і `c-categories__item`, `c-contacts` і `c-page__section--contacts`.

## Архітектура стилів

Іменування класів — **BEM** (`block`, `block__element`, `block--modifier`), організація файлів і каскаду — **ITCSS**. Один BEM-блок — один SCSS-partial.

```
src/styles/
├── 1-settings/    # токени: кольори, шрифти, брейкпоінти, параметри сітки, радіуси
├── 2-tools/       # міксини: mq() для брейкпоінтів, focus-ring
├── 3-generic/     # reset, box-sizing
├── 4-elements/    # стилі HTML-елементів без класів (body, img, a, ul)
├── 5-objects/     # o-container, o-grid: структура без оформлення
├── 6-components/  # c-* — BEM-блоки (по файлу на блок)
├── 7-utilities/   # u-visually-hidden (єдине місце з !important)
└── main.scss
```

### Правила іменування

- `o-` — об'єкти (структура), `c-` — компоненти, `u-` — утиліти.
- Елемент елемента (`block__a__b`) не використовується: вкладені частини називаються плоско (`c-header__phone-text`).
- Жодних `id` у селекторах і тегових селекторів усередині блоків, вкладеність не більша за 3.
- `!important` заборонений усюди, крім `7-utilities` (виняток у `.stylelintrc.json`).

### Порядок каскаду

Шари підключаються в `main.scss` строго від 1 до 7. Специфічність і «агресивність» правил зростають зверху вниз («перевернутий трикутник»): спочатку змінні та міксини (CSS не генерують), потім reset, голі елементи, структурні об'єкти, компоненти і наприкінці утиліти, які мають перевизначати все.

### Токени

Кольори, шрифти, брейкпоінти, параметри сітки та радіуси лежать в `1-settings/_tokens.scss` як SCSS map-и. Медіазапити пишуться лише через `mq(tablet)` / `mq(desktop)`, підхід mobile first.

## Модульна сітка

Сітка реалізована на **CSS Grid** як об'єкт `.o-grid` у `5-objects/_grid.scss`. Кількість колонок, gutter і margin задаються через CSS custom properties та параметри з токенів. Контейнер `.o-container` обмежує ширину та задає поля.

| Ширина     | Колонки | Gutter | Margin |
| ---------- | ------- | ------ | ------ |
| 320        | 2       | 20 px  | 20 px  |
| 744        | 6       | 24 px  | 72 px  |
| 1260 (max) | 12      | 24 px  | 120 px |

Елементи ставляться по колонках через `grid-column: span N` або `grid-column: a / b`. Наприклад, у галереї категорій широке фото займає 4 з 6 колонок на планшеті й 8 з 12 на десктопі, а вузьке 2 і 4. На мобільному кожне займає одну колонку. Hero і нижній банер виходять за межі сітки на всю ширину viewport.

Для звірки з макетом є режим налагодження: клас `.o-grid--debug` підсвічує колонки.

## Особливості реалізації

- **Меню без JavaScript:** відкриття й закриття через `:target`, іконка бургера змінюється на «закрити». Є `aria-label` та видимий `:focus-visible`.
- **Стани з макета:** hover телефону з номером, hover бургера, кнопка default / hover / `:active`, поля default / hover / `:focus-visible` / заповнене (`:not(:placeholder-shown)`) / `:user-invalid`.
- **Форма контактів:** семантичні `label` (візуально приховані), правильні `type`, `name`, `autocomplete`, `required`.
- **Зображення:** `<picture>` з AVIF / WebP / PNG, `srcset` і `sizes`, `width` та `height`, `loading="lazy"` нижче першого екрана, `fetchpriority="high"` для hero. Кадрування через `object-fit` + `object-position`, art direction через `<source media>`.
- **Іконки:** SVG, інлайн через Pug `include`, колір через `currentColor`.
- **Шрифти:** Space Grotesk, Space Mono та Inter із Google Fonts (`display=swap`, `preconnect`).

## Інструменти якості

- **Stylelint** (`stylelint-config-standard-scss`) з правилом `selector-class-pattern` під BEM, обмеженням вкладеності 3, забороною `id` та `!important`.
- **Prettier** з `@prettier/plugin-pug` форматує Pug, SCSS, JSON і Markdown.
- **husky + lint-staged**: перед комітом лінтери запускаються на змінених файлах і блокують коміт із помилками.
- **Autoprefixer + Browserslist** (`.browserslistrc`). Vite мінімізує CSS у збірці.

## Публікація

Сайт збирається і публікується на GitHub Pages через GitHub Actions. У `vite.config.js` для збірки встановлено `base: '/landing-nothing/'`.
