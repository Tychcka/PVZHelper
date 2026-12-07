<p align="center">
  <img src="icon.png" alt="PVZHelper" width="110" style="border-radius: 24px;" />
</p>

<h1 align="center">PVZHelper</h1>

<p align="center">
  Автономное мобильное веб-приложение (PWA) для учёта смен, зарплат и финансов одного или нескольких ПВЗ.<br/>
  Standalone mobile web app (PWA) for managing shifts, payroll, and finances across one or multiple pickup points (PVZ).
</p>

<p align="center">
  <a href="https://tychcka.github.io/PVZHelper/"><strong>Открыть приложение / Live Demo</strong></a> ·
  <a href="#русский">Русский</a> ·
  <a href="#english">English</a>
</p>

---

## Русский

**PVZHelper** — тёмное веб-приложение под iPhone в стиле iOS для владельцев пунктов выдачи заказов. Работает полностью локально в браузере без серверов, регистрации и подписок.

### Возможности

* **Несколько пунктов выдачи (Multi-PVZ)** — добавление неограниченного числа точек с собственными названиями и обязательными адресами. У каждого пункта изолированный календарь, команда, расчёты, налоги и график платежей.
* **Общая чистая прибыль («Все ПВЗ»)** — сводка суммарной чистой прибыли, доходов, зарплат, расходов и налогов по всем пунктам за месяц или год с разбивкой по каждой точке и её адресу.
* **Доходы Ozon и Яндекс в одном помещении** — выбор источника (**Ozon** или **Яндекс**) при внесении или редактировании дохода, разбивка поступлений по сервисам и автоматический расчёт единого налога **6%** с общей суммы дохода.
* **Смены сотрудников** — календарь до 2100 года с поддержкой нескольких сотрудников в день и режимом быстрой расстановки (карандаш).
* **Отчёты и расчёт выплат** — автоматический подсчёт смен по периодам (по умолчанию `10–24` и `25–9` или любые свои границы), отдельные поля для премий, авансов и удержаний, отметка «Выплачено» с автозаписью в финансы и копирование расчётки.
* **Умная стажировка** — отдельная ставка на период обучения с переводом на основную ставку с выбранной даты (прошлые смены не пересчитываются).
* **Финансы и годовая аналитика** — учёт доходов, зарплат и расходов, быстрое добавление фиксированных трат в один тап, сравнение прибыли с прошлым месяцем и диаграмма по 12 месяцам.
* **Налоги и умные напоминания** — учёт налога УСН с историей оплат, плашки напоминаний о ближайших платежах (аренда, интернет, видеонаблюдение, зарплаты) и резервном копировании.
* **Команда** — карточки сотрудников с графиком, ставками, архивом, исключением из ФОТ и кнопкой быстрого звонка.
* **Экспорт и резервное копирование** — выгрузка всех точек с адресами и источниками дохода в CSV (UTF-8 для Excel / Numbers) и полная резервная копия базы в JSON.

### Установка на iPhone

1. Откройте [https://tychcka.github.io/PVZHelper/](https://tychcka.github.io/PVZHelper/) в **Safari**.
2. Нажмите **«Поделиться»** → **«На экран „Домой“»**.
3. Нажмите **«Добавить»** — ярлык запустит приложение на весь экран без адресной строки.

### Хранение данных

Все записи хранятся **только локально на устройстве** (`localStorage`) и никуда не отправляются. Регулярно сохраняйте копию через **«Еще → Резервная копия (JSON)»** в iCloud Drive или «Файлы».

### Технологии

* Один автономный файл `index.html`: чистый HTML5, CSS3 и модульный Vanilla JavaScript (IIFE, делегирование событий, ноль внешних зависимостей).
* Адаптация под iOS (`viewport-fit=cover`, `safe-area-inset`, Web Share API).

---

## English

**PVZHelper** is a dark-mode, iOS-inspired mobile web app (PWA) built for pickup point owners to manage shifts, payroll, expenses, and taxes across one or multiple locations directly on an iPhone. Runs 100% locally with zero backend or accounts.

### Features

* **Multi-Location Support (Multi-PVZ)** — Manage unlimited pickup points with custom names and required addresses. Each point keeps its own isolated schedule, staff roster, payroll, tax history, and payment calendar.
* **Combined Net Profit ("All Points")** — Aggregated monthly and yearly net profit, revenue, payroll, expenses, and taxes across all locations with per-point breakdown and addresses.
* **Ozon & Yandex Income Sources** — Select **Ozon** or **Яндекс** when logging or editing income within a point, view per-source breakdowns, and calculate a unified **6%** tax on total combined revenue.
* **Shift Calendar** — Supershift-style dark calendar through 2100 with multi-staff days and quick-paint scheduling.
* **Payroll & Payout Tracking** — Automatic shift calculation for custom pay periods (default `10–24` / `25–9`), separate bonus, advance, and deduction fields, per-employee "Paid" tracking with auto-logging to finances, and copyable payslips.
* **Smart Internship Mode** — Dedicated trainee rate with date-based graduation to the standard shift rate while preserving past shift math.
* **Finances & Yearly Overview** — Net profit tracking (`Income − Salaries − Expenses − Tax`), one-tap recurring expenses, month-over-month comparison, and a 12-month profit chart.
* **Taxes & Smart Reminders** — Monthly tax tracking with payment logs, plus in-app alerts for upcoming bills (rent, internet, CCTV, paydays) and periodic JSON backups.
* **Staff Management** — Employee cards with shift hours, rates, tap-to-call phone numbers, payroll exclusion toggle, and archive support.
* **Export & Backup** — Full multi-point CSV export (UTF-8 with BOM for Excel / Apple Numbers) and JSON backup/restore (backward compatible with v1.0–v1.3).

### Add to iPhone Home Screen

1. Open [https://tychcka.github.io/PVZHelper/](https://tychcka.github.io/PVZHelper/) in **Safari**.
2. Tap **Share** → **Add to Home Screen**.
3. Tap **Add** to launch in full-screen standalone mode.

### Privacy & Storage

All data stays **strictly on your device** in `localStorage`. Use **More → Backup (JSON)** regularly to save a backup to iCloud Drive or Files.

### Tech Stack

* Single-file zero-dependency HTML5, CSS3, and modular Vanilla JavaScript (`index.html`).
* Native-feel iOS PWA layout (`safe-area-inset`, touch gestures, Web Share API).

---

<p align="center">
  Made by <strong>Tychcka</strong>
</p>
