# IBONARIUM — шрифт з андегрунду

Висококонтрастна редакційна антиква (дідона) з повною українською абеткою.
Народжена з естетики підпільного друку: волосяні горизонталі, товсті
вертикалі, пласкі засічки — і помаранчевий акцент нічних вивісок.

**Місто має пам'ять. Прямо з андегрунду.**

![Специмен Ibonarium](docs/ibonarium_overview.png)

## v5.0 — звірка зі зразком

v5 побудовано на формовій базі **Playfair Display** (SIL OFL 1.1):
прописні знак-у-знак збігаються зі зразком замовника, інстанс wght 520
з горизонтальною компресією ×0.909 підганяє ширину рядка (14.61 проти
цільових 14.63) і товщину стемів (0.151 проти 0.153). Thin/Light — з
сімейства Playfair (нова змінна версія), нормалізовані за кап-висотою.
₴ — з Playfair, підігнаний за висотою цифр.

Артефакти звірки у `docs/`:

| Файл | Що показує |
| --- | --- |
| `docs/porivnyannya_ryadky.png` | рядок зразка замовника зверху / Ibonarium v5 під ним, кап-висота вирівняна |
| `docs/porivnyannya_znaky.png` | сітка знак-у-знак: зліва зразок, справа Ibonarium |
| `docs/perevirka_playfair.png` | підбір формової бази: зразок проти чотирьох інстансів Playfair |

## Склад сімейства

8 насиченостей × 2 стилі = **16 файлів TTF** (`fonts/`):

| Вага | Файл | Призначення |
| --- | --- | --- |
| Thin 100 | `fonts/Ibonarium-Thin.ttf` | шепіт плаката |
| Light 300 | `fonts/Ibonarium-Light.ttf` | поетичні заголовки |
| Regular 400 | `fonts/Ibonarium-Regular.ttf` | основний набір |
| Medium 500 | `fonts/Ibonarium-Medium.ttf` | виділення у тексті |
| Semibold 600 | `fonts/Ibonarium-Semibold.ttf` | референсний малюнок |
| Bold 700 | `fonts/Ibonarium-Bold.ttf` | плакатні акценти |
| ExtraBold 800 | `fonts/Ibonarium-ExtraBold.ttf` | сильні акценти |
| Black 900 | `fonts/Ibonarium-Black.ttf` | брутальні форми |

+ курсивні версії кожної ваги (`*-Italic.ttf`). У кожному стилі
понад 1100 гліфів: українська абетка з Ґ, Є, І, Ї, апостроф ’,
₴, №, лапки «» „ " ", тире, ≠ ≤ ≥ × ÷ −, латиниця, цифри, пунктуація,
лігатури та малі капітелі з бази Playfair. Формат TTF, UPM 1000.

## Демо-сторінка

`index.html` у корені — повний специмен: водоспад ваг, таблиця знаків,
пісочниця. Темний фон з повільними зорями; клік у будь-якому місці
ганяє фон по RGB — одразу видно, як шрифт тримається на різних кольорах.
Без зовнішніх залежностей: усі шрифти локальні.

Можна відкрити прямо на GitHub Pages: Settings → Pages → deploy from
гілки `main`, і специмен буде доступний за адресою репозиторію.

## Встановлення

- **macOS / Windows**: подвійний клік на TTF → «Встановити».
- **CSS**: скопіюйте папку `fonts/` і додайте `@font-face` (див. `index.html`).

```css
@font-face {
  font-family: 'Ibonarium';
  src: url('fonts/Ibonarium-Regular.ttf') format('truetype');
  font-weight: 400;
}
```

## Структура репозиторію

```
ibonarium/
├── README.md            цей файл
├── LICENSE.txt          SIL Open Font License 1.1
├── index.html           демо-специмен (відкрити в браузері)
├── fonts/               16 TTF: 8 ваг × normal/italic
└── docs/                специмен і артефакти звірки зі зразком
```

## Ліцензія

Формова база: Playfair / Playfair Display — Copyright 2005 The Playfair
Project Authors ([github.com/googlefonts/Playfair](https://github.com/googlefonts/Playfair)),
SIL Open Font License 1.1. Модифікована версія поширюється на умовах
**SIL Open Font License 1.1** (текст — у `LICENSE.txt`). Вільне
використання для будь-яких цілей — комерція, друк, веб, логотипи;
шрифт не можна продавати сам по собі (умова OFL).

© 2026 Ibonarium Project Authors
