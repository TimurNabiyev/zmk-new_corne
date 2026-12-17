# Eyelash Corne — конфигурация прошивки ZMK

Личный репозиторий прошивки ZMK для беспроводной сплит-клавиатуры **Eyelash Corne** (форк [a741725193/zmk-new_corne](https://github.com/a741725193/zmk-new_corne)).

> **Важно:** эта клавиатура отличается от классической [foostan Corne (crkbd)](https://github.com/foostan/crkbd) наличием энкодера, 5-позиционного джойстика и другой разводкой — стандартная прошивка `corne` сюда не подходит.

![Фото Eyelash Corne](https://ae01.alicdn.com/kf/Sa797fee25edd44248fbfdb0e13d44e00B.jpg)

---

## Железо и стек прошивки

- **Контроллеры:** `nice!nano` v2 (`nRF52840`, `UF2 Bootloader 0.6.0`, `SoftDevice S140 v6.1.1`)
- **Экраны:** `nice!view` (ч/б отражающие дисплеи Sharp `ls0xx` на обеих половинках; ресурсоёмкая GIF-анимация на правой половинке отключена для экономии заряда)
- **Подсветка:** RGB underglow (`ws2812`, по умолчанию выключена при старте, автоотключение при простое)
- **Прошивка:** ZMK 4.1 (`cormoran/zmk@main+dya`) с поддержкой **DYA Studio** и **ZMK Studio**

## Отличия от стокового репозитория

1. **Передача заряда батареи обеих половинок по Bluetooth:**
   В [`boards/shields/eyelash_corne/eyelash_corne_left.conf`](boards/shields/eyelash_corne/eyelash_corne_left.conf) включены:
   - `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING=y` — левая (central) половинка запрашивает заряд у правой;
   - `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_PROXY=y` — левая половинка отдаёт заряд правой по BLE как второй Battery Service (`0x180F`, `Peripheral 0`).
2. **Персональные правки раскладки** в [`config/eyelash_corne.keymap`](config/eyelash_corne.keymap):
   - Слой `QWERTY` (правый крайний большой палец): `&mt LSHFT LALT` (удержание — `Left Shift`, нажатие — `Left Alt`);
   - Слой `Fn` (верхняя левая клавиша): `&kp LA(TAB)` (`Alt + Tab`);
   - Слой `Fn` (позиция `S`): `&kp LA(LG(S))` (`Alt + Super + S`).

---

## Возможности на лету (DYA Studio)

Прошивка собрана с модулями ZMK 4.1 DYA (на левой/центральной половинке) и позволяет редактировать раскладку, комбо, макросы и tap-dance без перепрошивки через **[DYA Studio](https://studio.dya.cormoran.works/)**:

- **Combos** — комбинации клавиш по слотам;
- **Macros** — создание/редактирование макросов и привязка `&rmacro <слот>`;
- **Tap Dance** — одиночное/двойное/тройное нажатие и привязка `&rtd <ID>`;
- **Энкодер и ввод** — настройка поворота энкодера и параметров курсора в реальном времени.

> В Linux для доступа браузера к `/dev/ttyACM*` по USB используется правило `/etc/udev/rules.d/70-zmk-studio.rules`:
> ```udev
> SUBSYSTEM=="tty", ATTRS{idVendor}=="1d50", ATTRS{idProduct}=="615e", TAG+="uaccess"
> ```

## Полезные комбинации

- **Soft Off (глубокий сон для переноски):** зажать одновременно `Q + S + Z` на **2 секунды** — клавиатура полностью выключится и не будет просыпаться от нажатий. Пробуждение — **однократное нажатие кнопки Reset**.
- **Смена профилей Bluetooth:** слой `NUMBER` → `A` (`BT_CLR_ALL`), `S`/`D`/`F`/`G` (`BT_SEL 0..3`).
- **Переключение USB / BLE:** слой `SYMBOL` → `Z` (`OUT_USB`), `X` (`OUT_BLE`).

---

## Сборка и прошивка

### 1. Сборка через GitHub Actions
При каждом `git push` в ветку `main` workflow `Build ZMK firmware` автоматически собирает артефакт `firmware.zip` с тремя файлами (цели заданы в [`build.yaml`](build.yaml)):
- `eyelash_corne_studio_left.uf2` — левая (central) половинка с `nice!view` и Studio;
- `eyelash_corne_right nice_view-nice_nano__zmk-zmk.uf2` — правая (peripheral) половинка с `nice!view`;
- `settings_reset-nice_nano__zmk-zmk.uf2` — сброс NVS-настроек и Bluetooth-связок.

Параллельно workflow `Draw Keymap` автоматически обновляет SVG-схему раскладки ниже.

### 2. Прошивка половинок
1. Подключить нужную половинку по USB и **дважды быстро нажать Reset** — она смонтируется как флешка `NICENANO`.
2. Скопировать соответствующий `.uf2` на `NICENANO` (после записи половинка перезагрузится сама; ошибка `Input/output error` при автоотмонтировании в Linux — нормальное поведение).
3. При крупных обновлениях версии ZMK/Zephyr предварительно прошить `settings_reset` на **обе** половинки, затем прошить обе половинки из одной сборки, нажать **Reset** одновременно на обеих и переподключить клавиатуру в Bluetooth (чтобы обновился кэш GATT-сервисов).

> **Лимит памяти загрузчика `0.6.0`:** текущий `UF2 Bootloader 0.6.0` принимает образы до адреса `0x000AD000` (**540 КБ** от `0x26000`). Перед прошивкой крупных изменений проверяйте размер `eyelash_corne_studio_left.uf2` (в текущей конфигурации занимает ~507 КБ). При нехватке места можно либо отключить неиспользуемые runtime-модули DYA в `eyelash_corne_left.conf`, либо обновить загрузчик до `Adafruit_nRF52_Bootloader 0.11.0` (~792 КБ).

---

## Структура репозитория

- [`build.yaml`](build.yaml) — список собираемых целей (левая, правая, `settings_reset`, в будущем — донгл)
- [`config/eyelash_corne.keymap`](config/eyelash_corne.keymap) — раскладка, слои, комбо и поведения
- [`config/eyelash_corne.conf`](config/eyelash_corne.conf) — общие настройки обеих половинок (сон, RGB, NKRO, debounce, мощность Bluetooth)
- [`boards/shields/eyelash_corne/eyelash_corne_left.conf`](boards/shields/eyelash_corne/eyelash_corne_left.conf) — настройки левой (central) половинки (Studio, DYA-модули, проксирование батареи)
- [`boards/shields/eyelash_corne/eyelash_corne_right.conf`](boards/shields/eyelash_corne/eyelash_corne_right.conf) — настройки правой (peripheral) половинки
- [`config/west.yml`](config/west.yml) — версии ZMK, Zephyr и подключаемые модули
- `backup/` *(локально, в `.gitignore`)* — сохранённые заводские дампы `CURRENT.UF2` обеих половинок для отката

## Схема раскладки

![Схема раскладки config/eyelash_corne.keymap](keymap-drawer/eyelash_corne.svg "сгенерировано Keymap Drawer")
