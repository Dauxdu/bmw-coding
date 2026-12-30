# E-Sys — FDL/VO-кодирование

[← На главную](../README.md)

## Быстрый старт

```text
1. Подключить ENET к OBD-II
2. Включить зажигание, подождать 30 сек
3. E-Sys → Connection → Connect (F3)
4. Выбрать Target Series (например, F020 для F30)
5. Read SVT → Выбрать ECU → Read Coding (F5)
6. Изменить FDL-параметры → Write Coding (F6)
```

---

## 01 — Настройка

- [Подключение по ENET](../ENET-Connection.md)
- [Настройки E-Sys](01-Setup/E-Sys-Settings.md)

## 02 — Кодирование

**Кузов**

- [Зеркала](02-Codings/Body/Mirrors.md)
- [Старт-стоп](02-Codings/Body/Start-Stop.md)
- [Багажник (HKL)](02-Codings/Body/Trunk-HKL.md)
- [Стёкла и двери](02-Codings/Body/Windows-Doors.md)
- [Омыватели фар](02-Codings/Body/Headlamp-Washers.md)

**Помощь водителю**

- [FCW](02-Codings/Driver-Assistance/FCW.md)
- [LDW](02-Codings/Driver-Assistance/LDW.md)
- [Распознавание дорожных знаков](02-Codings/Driver-Assistance/Traffic-Sign.md)

**Головное устройство**

- [CarPlay](02-Codings/Head-Unit/CarPlay.md)
- [Кодеки и видео с USB](02-Codings/Head-Unit/Codecs-USB-Video.md)
- [HUD](02-Codings/Head-Unit/HUD.md)
- [Функции iDrive](02-Codings/Head-Unit/iDrive-Features.md)
- [Настройки радио](02-Codings/Head-Unit/Radio-Settings.md)
- [Видео в движении](02-Codings/Head-Unit/Video-in-Motion.md)

**Освещение**

- [Адаптивное освещение](02-Codings/Lighting/Adaptive-Lighting.md)
- [Подсветка салона](02-Codings/Lighting/Ambient-Lighting.md)
- [Дневные ходовые огни](02-Codings/Lighting/Daytime-Running-Lights.md)
- [Наружное освещение](02-Codings/Lighting/Exterior-Lights.md)
- [Противотуманные фары](02-Codings/Lighting/Fog-Lights.md)
- [Ассистент дальнего света](02-Codings/Lighting/High-Beam-Assistant.md)
- [Указатели поворота](02-Codings/Lighting/Turn-Signals.md)

**Трансмиссия**

- [Подрулевые лепестки](02-Codings/Transmission/Paddle-Shifters.md)
- [Режим Sport](02-Codings/Transmission/Sport-Mode.md)

**Приборная панель**

- [Приборная панель](02-Codings/Instrument-Cluster.md)

## 03 — Функции

- [Функции комфорта](03-Features/Comfort-Features.md)
- [Функции безопасности](03-Features/Safety-Features.md)
- [Спортивные функции](03-Features/Sport-Features.md)

## 04 — Справочник

- [Интервалы обслуживания](04-Reference/Service-Intervals.md)
- [Коды серий BMW](04-Reference/Vehicle-Series-Codes.md)

---

## Поддерживаемые кузова

| Платформа | Модели                                                      |
| :-------- | :---------------------------------------------------------- |
| F001      | F01, F02, F03, F04, F07, RR                                 |
| F010      | F05, F06, F10, F11, F12, F13, F18                           |
| F020      | F20, F21, F22, **F30**, F31, F32, F33, F34, F35, F36, M3/M4 |
| F025      | F15, F16, F25, F26, X5M, X6M                                |
| F056      | F39, F45, F46, F47, F48, F54, F55, F56, F57, F60            |
| S15A      | G01, G02, G11, G12, **G30**, G31, G32                       |
| S18A      | **G20**, G21, G22, G23, G26, G28, G29, G42, G80, G82, G83   |

---

## Основные блоки ECU

| ECU             | Назначение                          |
| :-------------- | :---------------------------------- |
| FEM_BODY        | Кузов, освещение, стёкла (F-series) |
| BDC_BODY        | Кузов, освещение, стёкла (G-series) |
| REM             | Задние фонари, стёкла               |
| KOMBI / DKOMBI4 | Приборная панель, HUD               |
| HU_NBT / HU_MGU | iDrive, мультимедиа, навигация      |
| KAFAS2 / KAFAS  | Камера: FCW, LDW, знаки, HBA        |
| ICM             | Режимы вождения, ACC                |
| EGS             | Логика АКПП, лепестки               |
| DME / DDE       | Двигатель, MSA (G-series)           |
| IHKA            | Климат-контроль                     |
| ACSM            | Ремни, подушки безопасности         |
| HKFM / HKL      | Привод багажника                    |
| ASD             | Active Sound Design                 |
| SM2             | Сиденья, Easy Entry                 |
