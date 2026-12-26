<p align="center">
  <img src="assets/readme/cover.ru.webp" width="100%" alt="Tiny Printer: наклейки, открытки и QR-коды на маленьком принтере, с Mac. Название напечатано на длинной ленте, под ней отрывные записка, котик, открытка «Спасибо!», QR-код и поздравление с днём рождения">
</p>

<p align="center"><a href="#установка"><img src="assets/readme/install.ru.png" width="50%" alt="Установить на Mac: macOS 14 или новее, из исходников"></a><a href="https://buymeacoffee.com/remdee13"><img src="assets/readme/coffee.png" width="50%" alt="Buy me a coffee"></a></p>

<h1 align="center">Tiny Printer</h1>

<p align="center">
  <a href="README.md">English</a> · <b>Русский</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-1d1d1f?logo=apple&logoColor=white" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Swift-5.10%2B-F05138?logo=swift&logoColor=white" alt="Swift 5.10+">
  <img src="https://img.shields.io/badge/UI-SwiftUI-0A84FF" alt="SwiftUI">
  <img src="https://img.shields.io/badge/Bluetooth-LE-0082FC?logo=bluetooth&logoColor=white" alt="Bluetooth LE">
  <img src="https://img.shields.io/badge/paper-57%20mm-F2609A" alt="Лента 57 мм">
  <img src="https://img.shields.io/badge/languages-6-FF8A5B" alt="6 языков">
  <img src="https://img.shields.io/badge/tests-30%20passing-34C759" alt="30 тестов">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-8E8E93" alt="Лицензия MIT"></a>
</p>

<p align="center"><b>Дешёвый термопринтер с Bluetooth становится обычным принтером для Mac.</b></p>

<p align="center">
  <a href="#что-умеет">Что умеет</a> ·
  <a href="#установка">Установка</a> ·
  <a href="#как-это-устроено">Как устроено</a> ·
  <a href="#cli">CLI</a> ·
  <a href="#разработка">Разработка</a>
</p>

<p align="center">
  <img src="assets/readme/app.ru.webp" width="100%" alt="Окно Tiny Printer в светлой и тёмной теме: режимы слева, лента выходит из принтера в центре, галерея шаблонов открыток справа">
</p>

Дешёвые BLE-термопринтеры на 57 мм (HOMIN, «котики» и их родня) умеют печатать только из своих приложений для телефона. **Tiny Printer** делает из такого принтера обычный принтер для Mac: макет собирается в окне с живым превью ленты, а печатать можно из ⌘P любой программы, из строки меню или из терминала.

## Что печатает

<p align="center">
  <img src="assets/readme/prints.ru.webp" width="100%" alt="Настоящие отпечатки приложения: открытка «Спасибо!», QR-код с подписью, записка «Не забудь покормить кота!», стикер-котик с контуром, надпись «Специи» в рамке и дизеринг иконки приложения">
</p>

<sub>Это не макеты, а настоящий вывод рендера: `tinyprint … --preview out.png`, 1 бит, 203 dpi — ровно то, что уйдёт на принтер.</sub>

## Что умеет

<p align="center">
  <img src="assets/readme/modes.ru.svg" width="100%" alt="Четыре режима: Открытки ⌘1, Надписи ⌘2, QR-коды ⌘3, Фото ⌘4">
</p>

- **Открытки** — записки, маленькие открытки и стикеры. 9 шаблонов с живыми превью (записка со «скотчем», список дел, день рождения, спасибо, люблю, Новый год, купон, стикеры), 13 рамок, украшения, каллиграфические шрифты с кириллицей, контур для вырезания стикера, несколько штук подряд.
- **AI-картинки** — опишите словами («котик спит на книжке») или перерисуйте своё фото в стикер. Рисует OpenAI (GPT Image) или Google (Gemini / Imagen) по вашему ключу API, стиль подобран под термопечать: контур, гравюра, силуэт, пиксель-арт… После каждой картинки видна её примерная цена, в настройках — сумма за всё время.
- **Надписи** — наклейки любым шрифтом, в том числе длинные надписи вдоль ленты для корешков папок и проводов.
- **QR-коды** — ссылка, текст или Wi‑Fi, подпись сверху или сбоку.
- **Фото** — ч/б с растрированием (Аткинсон, Флойд–Стейнберг, Байер), яркость, контраст, гамма, резкость.
- **Системный принтер «Tiny Printer»** — виден в ⌘P браузера, Preview, Pages и любых других приложений. Размеры 57×20…150 мм и свой.
- **Печать из буфера** (⇧⌘P или строка меню): ссылка → QR, текст → наклейка, картинка → фото.
- **Шесть языков**: русский, English, Deutsch, Español, Français и 简体中文. Приложение говорит на языке macOS, или выберите язык в **Настройках → Основные → Язык**.
- **Светлая и тёмная тема** — как в системе или вручную: **Вид → Оформление**.
- **Без принтера** — задания сохраняются как PNG, удобно проверять макеты без железа.

### Окно

| Где | Что там |
|---|---|
| Слева | Режимы (⌘1…⌘4) и карточка принтера: состояние, заряд, подключение, тестовая печать |
| В центре | Лента выходит из щели принтера; масштаб «Вписать» или 50…300 %, картинки можно перетащить прямо на ленту; внизу — бумага (стикер / чек) и число копий |
| Справа | Настройки макета (⌃⌘I — скрыть). У открыток четыре вкладки: Шаблоны, Картинка, Текст, Вид |
| Наверху | **Печать** (⌘P) |

## Установка

Нужны macOS 14+ и Xcode или Command Line Tools (`xcode-select --install`).

```bash
git clone https://github.com/RemDee13/Tiny-Printer.git && cd Tiny-Printer
scripts/build-app.sh --install     # → /Applications/TinyPrinter.app и ~/.local/bin/tinyprint
```

Потом **Настройки (⌘,)**:

1. **Принтер → Куда печатать:** «Bluetooth-принтер».
2. Включить принтер, **отключить его от телефона** (BLE-принтер держит одно подключение) и нажать **Подключить** — здесь или в карточке принтера внизу слева.
3. **Основные → Печать из других приложений → Добавить** — в системе появится принтер «Tiny Printer» (без пароля, только для этого Mac).
4. Для AI-картинок: **AI** → вставить свой ключ OpenAI или Google.

Вкладки настроек: **Принтер** (подключение, устройства рядом, протокол), **Основные** (оформление, язык, бумага, плотность, системный принтер, документы), **AI** (ключ, модель, расходы), **Журнал** (задания и обмен по Bluetooth).

## Как это устроено

<p align="center">
  <img src="assets/readme/how-it-works.ru.svg" width="100%" alt="Задания приходят из окна приложения, из ⌘P любого приложения, из строки меню и из терминала; Tiny Printer переводит их в 1 бит 203 dpi и отправляет на термопринтер по Bluetooth LE или сохраняет PNG">
</p>

```
Любое приложение ⌘P → CUPS → ipp://localhost:8613 (ippeveprinter из macOS)
   → ipp-handler.sh → POST http://127.0.0.1:8614/print (PDF) → Tiny Printer.app
   → рендер 203 dpi → 1 бит (порог или дизеринг) → драйвер → Bluetooth LE
```

- Драйвера для BLE-принтеров в macOS нет, поэтому приложение запускает встроенный в macOS `ippeveprinter` (эмулятор IPP Everywhere) только на `localhost`, без анонса в сети. CUPS отдаёт ему PDF нужного размера.
- Bluetooth держит только приложение (у него своё разрешение macOS); CLI и системная печать ходят к нему через локальный API на `127.0.0.1:8614`.
- Если приложение закрыто, задания ждут в очереди macOS.

### Протоколы

Определяются автоматически по имени устройства, а если имя ничего не говорит — по ответу на безопасный запрос состояния (бумага не двигается). Протокол можно задать вручную: **Принтер → Протокол**.

| Семейство | Приложение производителя | GATT | Статус |
|---|---|---|---|
| Cat printer `51 78` (GB0x, GT0x, MX0x, X6h, YT01…) | Tiny Print, iPrint | AE30 / AE01 / AE02 | байты сверены с захватами |
| MXW01 / V5X `22 21` | Fun Print, iBleem | AE30 / AE01 / AE03 | реализован |
| Phomemo M02 / T02 | Phomemo | FF00 / FF02 | реализован |
| Luck Jingle `10 FF` | Luck Jingle | FF00 / FF02 | реализован |
| ESC/POS (18F0, ISSC, Gprinter; YHK) | разные | — | реализован |

> [!WARNING]
> Драйверы написаны по исходникам открытых проектов (NaitLee/Cat-Printer, rbaron/catprinter, TiMini-Print, MXW01-catprinter, phomemo-tools и др.) и **ещё не проверены на живом принтере**. Первый запуск с устройством: Настройки → Принтер → Подключить → Тестовая печать. Если что-то не так — Настройки → Журнал → «Скопировать» (там GATT-профиль и обмен).

### Приватность

- Ключи API хранятся только в Связке ключей macOS — не в настройках, не в файлах и не в этом репозитории.
- Запросы к AI идут напрямую в OpenAI или Google; других сетевых запросов приложение не делает.
- Обе локальные службы (IPP и API) слушают только `127.0.0.1` / `::1` — из сети к ним не подключиться.
- Картинки AI и журнал расходов лежат в `~/Library/Application Support/TinyPrinter/`.

## CLI

```bash
tinyprint status
tinyprint log                                      # журнал и GATT-профиль подключённого принтера
tinyprint text "Специи" --along                    # надпись вдоль ленты на всю ширину
tinyprint text "Верхняя полка\nкрупы" --size 20
tinyprint qr "https://example.com" --caption "Сайт" --side --length 30
tinyprint image photo.jpg --dither atkinson --rotate
tinyprint file doc.pdf --mode text --trim
tinyprint card --preset birthday --image torte.png  # открытка по шаблону; tinyprint card --list — все шаблоны
tinyprint card --preset sticker --image cat.png --repeat 3
```

Любая команда с `--preview out.png` сохраняет картинку вместо печати и работает без запущенного приложения. CLI говорит на том же языке, что и приложение.

## Разработка

```bash
swift build && swift test          # 30 тестов: протоколы, QR, PDF, открытки и контур стикера, запросы к OpenAI/Gemini, переводы
scripts/build-app.sh               # build/TinyPrinter.app (подпись Apple Development, чтобы macOS помнила доступ к Bluetooth)
scripts/check-localization.sh      # строки интерфейса в коде, у которых ещё нет перевода
swift scripts/make-icon.swift Resources/AppIcon-1024.png   # иконка (потом iconutil → Resources/AppIcon.icns)
```

| Папка | Что внутри |
|---|---|
| `Sources/TinyPrinterKit` | Рендер, дизеринг, открытки, AI-клиент, драйверы, BLE-транспорт |
| `Sources/TinyPrinterApp` | SwiftUI-приложение, локальный API, системный принтер |
| `Sources/tinyprint` | CLI |
| `Resources/Localization` | Переводы: `<язык>.lproj/Localizable.strings`, ключи — русские строки из кода |
| `Tests/TinyPrinterKitTests` | Тесты протоколов, рендера, открыток и переводов |
| `assets/readme` | Картинки этого README |

Удалить системный принтер: **Настройки → Основные → «Убрать»** (или `lpadmin -x Tiny_Printer`).

## Благодарности

Протоколы принтеров разобрали авторы [NaitLee/Cat-Printer](https://github.com/NaitLee/Cat-Printer), [rbaron/catprinter](https://github.com/rbaron/catprinter), [Dejniel/TiMini-Print](https://github.com/Dejniel/TiMini-Print), [jeremy46231/MXW01-catprinter](https://github.com/jeremy46231/MXW01-catprinter), [MaikelChan/CatPrinterBLE](https://github.com/MaikelChan/CatPrinterBLE), [velikodniy/meowprint](https://github.com/velikodniy/meowprint), [vivier/phomemo-tools](https://github.com/vivier/phomemo-tools) и статья WerWolv. Tiny Printer — самостоятельная реализация на Swift того, что они описали.

## Поддержать

Если Tiny Printer пригодился, можно угостить меня кофе.

<p align="center"><a href="#установка"><img src="assets/readme/install.ru.png" width="50%" alt="Установить на Mac: macOS 14 или новее, из исходников"></a><a href="https://buymeacoffee.com/remdee13"><img src="assets/readme/coffee.png" width="50%" alt="Buy me a coffee"></a></p>

## Лицензия

[MIT](LICENSE)
