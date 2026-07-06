# Цветовая палитра NotHotdog.com

Полное описание цветов, градиентов и полупрозрачных значений фронтенда (стиль «портал ~2009»).

Все цвета заданы напрямую в `src/index.css` и в нескольких inline-стилях в `src/App.jsx`. CSS-переменных нет.

---

## 1. Базовый фон и типографика

| Цвет | Где используется |
|------|------------------|
| `#dbe4ee` | Фон `html/body` + заливка SVG-текстуры |
| `#cdd9e6` | Диагональные линии в SVG-паттерне фона |
| `#222222` | Основной цвет текста `body` |
| `#333` / `#333333` | Текст в login box, описания строк |
| `#ffffff` | Фон `.nh-page`, панелей, инпутов, активных табов |

---

## 2. Ссылки (синий → красный при hover)

| Цвет | Где используется |
|------|------------------|
| `#1a4fa0` | Все ссылки `a`, заголовки строк, названия каналов, фич, login links |
| `#d0311d` | Цвет ссылки при `:hover` |

---

## 3. Тёмно-синяя «корпоративная» гамма

| Цвет | Где используется |
|------|------------------|
| `#0f2438` | Utility bar (верхняя полоска), активный таб `.nh-tabbar a.active` |
| `#16283e` | Нижняя граница баннера, border login box |
| `#17293f` | Border модального окна |
| `#14283f` | Нижняя граница nav tabs, разделители табов |
| `#1e3a58` | Заголовки панелей, табы, жирный текст в metabar |
| `#1c3f61` | Nav tabs gradient (низ), channel logo gradient (низ) |
| `#223650` | Banner gradient (низ) |
| `#274a6d` | Quickbar label, жирный текст metabar |
| `#2e5d8a` | Nav tabs gradient (верх) |
| `#3d5876` | Banner gradient (середина), channel logo gradient (верх) |
| `#6d8bab` | Banner gradient (верх) |

---

## 4. Светло-серые / «портальные» поверхности

| Цвет | Где используется |
|------|------------------|
| `#eef3f8` | Login box, quickbar (верх), metabar, footer, dialog body |
| `#d3e0ec` | Quickbar gradient (низ) |
| `#d7e3f0` | Tagline под логотипом |
| `#b9c8da` | Текст utility bar |
| `#cfe0f2` | Ссылки в utility bar |
| `#a9b7c6` | Границы панелей, quickbar, metabar, list, footer, dialog rule |
| `#8fa4bd` | Граница `.nh-page`, channel logo |
| `#93a6bb` | Границы инпутов, thumb, fake input |
| `#8296ac` | Нижняя граница заголовка панели |
| `#7f93a9` | Границы content tabbar |
| `#98acc2` | Tabbar gradient (низ) |
| `#b9c8d8` | Tabbar gradient (верх) |
| `#c7d5e3` | Panel head gradient (верх) |
| `#a9bccf` | Panel head gradient (низ) |
| `#ccd6e0` | Пунктирные разделители списков, channelbox, featureitem, topic |
| `#e2e8ee` | Разделитель строк `.nh-row` |
| `#fbfdff` | Фон live-строки детектора `.nh-row-live` |

---

## 5. Вторичный / приглушённый текст

| Цвет | Где используется |
|------|------------------|
| `#556579` | Metabar, counter wrap, dialog sub |
| `#667488` | Описания каналов, фич, footer |
| `#8896a6` | Placeholder fake input, meta строк, topic meta, breadcrumb (inline в `App.jsx`) |
| `#7f8ba0` | Placeholder иконка камеры в thumb |

---

## 6. Жёлтый акцент (бренд)

| Цвет | Где используется |
|------|------------------|
| `#ffd23f` | Слово «Hotdog» в логотипе, channel logo монограммы, монограммы в testimonials (inline), спиннер загрузки |
| `#ffe9c7` | Текст бегущей строки ticker |
| `#ffe488` | Ссылки внутри ticker |

---

## 7. Красная гамма (ticker, NOT HOTDOG)

| Цвет | Где используется |
|------|------------------|
| `#7a1414` | Ticker gradient (верх) |
| `#4a0b0b` | Ticker gradient (низ) |
| `#2a0505` | Нижняя граница ticker |
| `#a83232` | Badge «нет» на превью, dialog title gradient (середина) |
| `#a3271a` | Заголовок строки `.not`, verdict в диалоге |
| `#8a2626` | Dialog title gradient, иконка `.not` |
| `#6e1c1c` | Dialog title gradient (низ) |
| `#d9635a` | Dialog title gradient (верх) для NOT HOTDOG |

---

## 8. Зелёная гамма (HOTDOG, success)

| Цвет | Где используется |
|------|------------------|
| `#4c8a20` | Badge «да» на превью, dialog title gradient, зелёные кнопки (середина) |
| `#2e6f16` | Заголовок строки `.hot`, verdict в диалоге |
| `#3d7017` | Dialog icon `.hot`, dialog title gradient (низ), зелёные кнопки (низ) |
| `#2d5c1c` | Border `.nh-btn-green` |
| `#2e5610` | Dialog title gradient (самый низ) для HOTDOG |
| `#7fc24a` | Dialog title gradient (верх) для HOTDOG |
| `#8bcf4e` → `#5c9e2c` → `#4c8a20` → `#3d7017` | Градиент `.nh-btn-green` |
| `#99d762` → `#6bab3a` → `#57972b` → `#497c20` | Hover `.nh-btn-green` |

---

## 9. Синие кнопки (основной CTA)

| Цвет | Где используется |
|------|------------------|
| `#1c4a78` | Border `.nh-btn` |
| `#5b9bdb` → `#2f6db0` → `#235a94` → `#1d4c80` | Градиент `.nh-btn` (gloss) |
| `#6ea8e2` → `#3a78bd` → `#2c6499` → `#24568b` | Hover `.nh-btn` |
| `#1d4c80` → `#235a94` | Active `.nh-btn` |
| `#9fb0c2` → `#7c8fa5` | Disabled `.nh-btn` |
| `#6d7f93` | Border disabled кнопки |

---

## 10. Тёмные кнопки (sidebar upload)

| Цвет | Где используется |
|------|------------------|
| `#1a1a1a` | Border `.nh-btn-dark` |
| `#5c6672` → `#383f47` → `#2a2f36` → `#1c2025` | Градиент `.nh-btn-dark` |
| `#6c7784` → `#454d57` → `#343a42` → `#24282d` | Hover `.nh-btn-dark` |

---

## 11. Thumb / превью / загрузка

| Цвет | Где используется |
|------|------------------|
| `#10131a` | Фон thumb (база) |
| `#171b24` / `#1d2230` | Диагональный `repeating-linear-gradient` 45° (шахматная текстура) |
| `rgba(10, 14, 20, 0.72)` | Оверлей загрузки `.nh-thumb-loading` |

---

## 12. Hit counter (LCD-стиль)

| Цвет | Где используется |
|------|------------------|
| `#0b0e07` | Фон счётчика |
| `#333` | Border счётчика |
| `#6dff5c` | Цифры + `text-shadow` (неоново-зелёный) |

---

## 13. Модальное окно вердикта

| Цвет | Где используется |
|------|------------------|
| `rgba(5, 10, 18, 0.72)` | Backdrop `.nh-modal-backdrop` |
| `#eef3f8` | Фон `.nh-dialog` |
| `rgba(0, 0, 0, 0.6)` | Тень диалога |
| `rgba(255, 255, 255, 0.6)` | Border кнопки закрытия `.x` |
| `rgba(255, 255, 255, 0.25)` | Hover кнопки закрытия |

---

## 14. Все градиенты (сводка)

| Градиент | Элемент |
|----------|---------|
| `to bottom: #6d8bab → #3d5876 45% → #223650` | `.nh-banner` |
| `120deg: rgba(255,255,255,0.22) → 0.05 → 0` | Блик поверх баннера `::after` |
| `to bottom: #7a1414 → #4a0b0b` | `.nh-ticker` |
| `to bottom: #2e5d8a → #1c3f61` | `.nh-navtabs` |
| `to bottom: #eef3f8 → #d3e0ec` | `.nh-quickbar` |
| `to bottom: #5b9bdb → #2f6db0 48% → #235a94 50% → #1d4c80` | `.nh-btn` |
| `to bottom: #8bcf4e → #5c9e2c 48% → #4c8a20 50% → #3d7017` | `.nh-btn-green` |
| `to bottom: #5c6672 → #383f47 48% → #2a2f36 50% → #1c2025` | `.nh-btn-dark` |
| `to bottom: #c7d5e3 → #a9bccf` | `.nh-panel-head` |
| `135deg: #3d5876 → #1c3f61` | `.nh-channel-logo` |
| `to bottom: #b9c8d8 → #98acc2` | `.nh-tabbar` |
| `45deg repeating: #171b24 / #1d2230` | `.nh-thumb` placeholder |
| `to bottom: #7fc24a → #4c8a20 48% → #3d7017 50% → #2e5610` | Dialog title **HOTDOG** |
| `to bottom: #d9635a → #a83232 48% → #8a2626 50% → #6e1c1c` | Dialog title **NOT HOTDOG** |

---

## 15. Полупрозрачные rgba (тени и hover)

| Значение | Где используется |
|----------|------------------|
| `rgba(20, 30, 45, 0.35)` | Тень `.nh-page` |
| `rgba(0, 0, 0, 0.55)` | Text-shadow логотипа |
| `rgba(0, 0, 0, 0.4)` | Text-shadow tagline, кнопок, dialog title |
| `rgba(0, 0, 0, 0.5)` | Text-shadow nav tabs, channel logo |
| `rgba(0, 0, 0, 0.3)` | Тень кнопок |
| `rgba(0, 0, 0, 0.15)` | Inset shadow fake input |
| `rgba(0, 0, 0, 0.6)` | Тень thumb badge |
| `rgba(0, 0, 0, 0.8)` | Inset shadow счётчика |
| `rgba(255, 255, 255, 0.6)` | Inset highlight кнопок |
| `rgba(255, 255, 255, 0.5)` | Text-shadow panel head |
| `rgba(255, 255, 255, 0.12)` | Hover nav tabs |
| `rgba(255, 255, 255, 0.25)` | Hover неактивных табов, кнопки закрытия |

---

## 16. Inline-стили в `src/App.jsx`

| Цвет | Строка | Где |
|------|--------|-----|
| `#8896a6` | ~496 | Breadcrumb «Home » Live Detector» |
| `#ffd23f` | ~603 | Монограммы в блоке testimonials |

---

## 17. Семантическая карта

```
Фон страницы     → холодный голубовато-серый (#dbe4ee)
Каркас портала   → белый + синие границы (#8fa4bd, #a9b7c6)
Шапка/навигация  → тёмно-синие градиенты (#0f2438 … #6d8bab)
Акцент бренда    → жёлтый (#ffd23f)
CTA              → глянцевый синий градиент
Success/HOTDOG   → зелёная ветка (#2e6f16 … #8bcf4e)
Alert/NOT HOTDOG → красная ветка (#a3271a … #7a1414)
Срочность        → красный ticker
Счётчик          → чёрный LCD + неон #6dff5c
```

---

## Источники

- `src/index.css` — основная палитра
- `src/App.jsx` — два inline-цвета
