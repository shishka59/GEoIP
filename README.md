<div align="center">

<img src="assets/logo.svg" alt="GeOIP — IP · GEO · DNS · OPEN DATA" width="560"/>

**IP-локатор на открытых данных** — провайдер, ASN, координаты и честный DNS-детектор.
Чистый HTML · CSS · JS. Ноль сборки, ноль API-ключей, ноль выдуманных данных.

<a href="LICENSE"><img src="https://img.shields.io/github/license/shishka59/GEoIP?style=for-the-badge&color=16a34a" alt="License"/></a>
<img src="https://img.shields.io/badge/stack-HTML_%C2%B7_CSS_%C2%B7_JS-0ea5e9?style=for-the-badge" alt="Stack"/>
<img src="https://img.shields.io/badge/сборка-не_нужна-22c55e?style=for-the-badge" alt="No build"/>
<img src="https://img.shields.io/badge/данные-открытые_API-f59e0b?style=for-the-badge" alt="Open data"/>
<a href="https://github.com/shishka59/GEoIP/stargazers"><img src="https://img.shields.io/github/stars/shishka59/GEoIP?style=for-the-badge&color=f59e0b" alt="Stars"/></a>
<a href="https://github.com/shishka59/GEoIP/commits/main"><img src="https://img.shields.io/github/last-commit/shishka59/GEoIP?style=for-the-badge&color=38bdf8" alt="Last commit"/></a>

<img src="assets/banner.png" alt="GeOIP — интерфейс: данные слева, живая карта справа" width="100%"/>

</div>

---

## ⚡ Что это

**GeOIP** — статическое веб-приложение: вводишь IP-адрес (IPv4 или IPv6) — получаешь провайдера, ASN, организацию, страну, часовой пояс, город и точку на карте. Один клик — и приложение находит твой собственный публичный IP. DNS-детектор определяет провайдера любого резолвера по реальным PTR и ASN.

> 🧭 **Принцип проекта: показывать только то, что реально известно.**
> Браузер не видит системный DNS — так и написано. Геолокация приблизительна — так и написано.
> Никаких синтетических баз и «нарисованных» процентов надёжности.

## ✨ Возможности

| | Фича | Как работает |
|---|---|---|
| 🔎 | **Поиск IPv4 и IPv6** | Валидация обоих форматов, примеры-чипы в один клик |
| 🛰️ | **«Мы нашли ваш IP»** | Публичный IP через STUN, автоподстановка в поиск |
| 🏢 | **Провайдер и ASN** | ISP, организация, страна, часовой пояс, тип адреса |
| 🗺️ | **Живая карта** | MapLibre GL + OpenFreeMap — без ключей и регистрации |
| 🌐 | **DNS-детектор** | Провайдер резолвера по PTR/ASN, метки известных публичных DNS |
| 🕘 | **История «Недавние»** | Быстрые повторные запросы, очистка в один клик |
| 🎯 | **Полнота данных** | Честный индикатор: считается только по реально пришедшим полям |
| ⌨️ | **Горячие клавиши** | `/` — фокус на поле, `Enter` — поиск |
| 🧩 | **Graceful fallback** | Нет WebGL2 или тайлов? Данные всё равно показаны, ошибка объяснена |

## 🚀 Быстрый старт

```bash
git clone https://github.com/shishka59/GEoIP.git
cd GEoIP
```

Дальше — просто открой `index.html` в браузере. **Сборка не нужна.**

Если браузер ограничивает `file://`, подними любой статический сервер:

```bash
python3 -m http.server 8080
# → http://localhost:8080
```

**GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / `root` — и приложение живёт в интернете.

## 🧭 Как это работает

```mermaid
flowchart LR
  A["⌨️ Ввод IP"] --> B["✅ Валидация IPv4 / IPv6"]
  B --> C["🌐 ipwho.is — ISP · ASN · гео"]
  C --> D["🗺️ MapLibre + OpenFreeMap"]
  C --> E["📇 Карточки данных"]
  F["🛰️ Мы нашли ваш IP"] --> G["STUN — публичный IP"]
  G --> B
  H["🔎 DNS-детектор"] --> I["DoH — PTR · whoami"]
  I --> J["🏢 Провайдер по ASN"]
```

## 🌍 Источники данных

| Источник | Что даёт | Ключ | Условия |
|---|---|---|---|
| [ipwho.is](https://ipwhois.io) | ISP, ASN, организация, геолокация | не нужен | ~10 000 запросов/мес бесплатно |
| [Google DoH](https://dns.google/resolve) | DNS-записи, PTR | не нужен | публичный JSON API |
| [Cloudflare DoH](https://cloudflare-dns.com/dns-query) | DNS-записи, whoami | не нужен | публичный JSON API |
| STUN (Google / Cloudflare) | публичный IP через WebRTC | не нужен | — |
| [OpenFreeMap](https://openfreemap.org) | векторные тайлы карты | не нужен | © OpenMapTiles © участники OSM |
| [MapLibre GL JS](https://maplibre.org) | рендер карты | не нужен | BSD-3-Clause |

## 🧪 Честность по умолчанию

- 🌐 **Браузер физически не может увидеть системный DNS-резолвер** — приложение говорит об этом прямо, а не притворяется.
- 📡 **STUN показывает публичный IP** (и возможные WebRTC-leak), а не DNS-сервер. Это подписано в интерфейсе.
- 📍 **Геолокация по IP приблизительна** — уровень города, не почтовый адрес.
- 🗄️ **Никаких синтетических баз.** Только живые ответы открытых API; неизвестные поля остаются пустыми.

## ⌨️ Горячие клавиши

| Клавиша | Действие |
|---|---|
| `/` | Фокус на поле ввода |
| `Enter` | Поиск |
| Клик по чипу | Мгновенный запрос примера или истории |

## 📁 Структура

```
GEoIP/
├── index.html        # приложение целиком
├── css/              # стили
├── js/               # поиск, карта, DNS-детектор
├── assets/
│   ├── logo.svg      # логотип: O — глобус с геомёткой
│   ├── icon.svg      # favicon
│   └── banner.png    # превью для README
├── LICENSE           # AGPL-3.0
└── README.md
```

Favicon подключается одной строкой в `<head>`:

```html
<link rel="icon" type="image/svg+xml" href="assets/icon.svg">
```

## 🛠 Стек

<div align="center">
<img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS, JavaScript"/>
</div>

- **Vanilla JS** — без фреймворков и сборщиков
- **MapLibre GL JS** — открытая карта (BSD-3-Clause)
- **Lucide / Feather** — иконки (ISC)

## 🤝 Вклад

Нашёл баг или знаешь открытый API лучше текущего? Открывай issue или PR.
Единственное правило: **никаких выдуманных данных** — если поле нельзя подтвердить, оно остаётся пустым.

## 📄 Лицензия и атрибуция

Проект распространяется под **[AGPL-3.0](LICENSE)**.

- Картографические данные © [участники OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL)
- Тайлы: [OpenFreeMap](https://openfreemap.org) © OpenMapTiles
- Карта: [MapLibre GL JS](https://maplibre.org) — BSD-3-Clause
- Иконки: Lucide / Feather — ISC
- Геоданные: [ipwho.is](https://ipwhois.io)

---

<div align="center">

Сделано с 💚 [@shishka59](https://github.com/shishka59) · Новосибирск · 55.03° N, 82.92° E

Если проект полезен — поставь ⭐

</div>