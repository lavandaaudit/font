# IBONARIUM — шрифт з андеграунду

Висококонтрастна редакційна антиква (дідона) з повною українською абеткою.
Народжена з естетики підпільного друку: волосяні горизонталі, товсті
вертикалі, пласкі засічки — і помаранчевий акцент нічних вивісок.

**Місто має пам'ять. Прямо з андеграунду.**

## Склад сімейства

7 насиченостей × 2 стилі = **14 файлів TTF**:

| Вага | Файл | Призначення |
| --- | --- | --- |
| Light 300 | `fonts/Ibonarium-Light.ttf` | поетичні заголовки |
| Regular 400 | `fonts/Ibonarium-Regular.ttf` | основний набір |
| Medium 500 | `fonts/Ibonarium-Medium.ttf` | виділення у тексті |
| Semibold 600 | `fonts/Ibonarium-Semibold.ttf` | підзаголовки |
| Bold 700 | `fonts/Ibonarium-Bold.ttf` | плакатні акценти |
| ExtraBold 800 | `fonts/Ibonarium-ExtraBold.ttf` | сильні акценти |
| Black 900 | `fonts/Ibonarium-Black.ttf` | брутальні форми |

+ курсивні версії кожної ваги (`*-Italic.ttf`). У кожному стилі 1 110 знаків:
українська абетка з Ґ, Є, І, Ї, апостроф ’, ₴, №, лапки «» „ “ ”, тире,
латиниця, цифри, пунктуація. Формат TTF, UPM 1240.

## Демо-сторінка

`index.html` у корені — повний специмен: водоспад ваг, таблиця знаків,
пісочниця для живого набору. Темний фон з повільними зорями; клік у
будь-якому місці ганяє фон по RGB — одразу видно, як шрифт тримається
на різних кольорах. У правому нижньому куті HUD із поточним кольором
і кнопкою скидання.

### Як показати сторінку світу (GitHub Pages)

1. Залийте вміст цієї папки у свій репозиторій (`git push` або Upload files).
2. Settings → Pages → Source: `Deploy from a branch` → гілка `main`, папка `/ (root)` → Save.
3. Через хвилину сторінка буде за адресою `https://<ваш-логін>.github.io/<назва-репо>/`.

Все працює без збірки: чистий HTML + CSS + JS, шрифти підключаються
відносними шляхами. Можна навіть просто відкрити `index.html` вдома
подвійним кліком.

## Встановлення шрифтів

- **Windows**: подвійний клік по .ttf → «Встановити» (або ПКМ → «Встановити для всіх»).
- **macOS**: подвійний клік → «Книга шрифтів» → «Встановити».
- **Linux**: `cp fonts/*.ttf ~/.local/share/fonts/ && fc-cache -f`.

## Використання у CSS

```css
@font-face {
  font-family: 'Ibonarium';
  src: url('fonts/Ibonarium-Regular.ttf') format('truetype');
  font-weight: 400;
}
@font-face {
  font-family: 'Ibonarium';
  src: url('fonts/Ibonarium-Black.ttf') format('truetype');
  font-weight: 900;
}
h1 { font-family: 'Ibonarium', serif; font-weight: 900; }
```

Порада: для великих заголовків і постерів — Semibold…Black,
для наборів кеглем до 20 pt — Light/Medium. Вага 400 універсальна.

## Структура репозиторію

```
ibonarium/
├── index.html                    специмен-сторінка (GitHub Pages)
├── fonts/                        14 × Ibonarium-*.ttf
├── downloads/
│   └── Ibonarium_Font_v1.zip     повне сімейство одним архівом
├── README.md
└── LICENSE.txt                   SIL Open Font License 1.1
```

## Ліцензія

Сімейство IBONARIUM поширюється за **SIL Open Font License 1.1**:
безкоштовно для особистого і комерційного використання, дозволені
модифікації та вбудовування. Повний текст — у `LICENSE.txt`.

Атрибуція бази: сімейство побудоване на основі відкритого шрифту
Playfair (Copyright 2005 The Playfair Project Authors,
https://github.com/googlefonts/Playfair), інстансованого та
адаптованого у складі проєкту IBONARIUM (2026).

---
IBONARIUM · TYPEFACE SYSTEM · 2026 · v1.0
