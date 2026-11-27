<p align="center">
  <img src="icon.png" alt="PVZHelper" width="110" style="border-radius: 24px;" />
</p>

<h1 align="center">PVZHelper</h1>

<p align="center">
  Личное мобильное веб-приложение для учёта смен, зарплат и финансов ПВЗ в стиле iOS.<br/>
  Personal mobile web app for pickup point (PVZ) shift scheduling, payroll, and finance tracking.
</p>

<p align="center">
  <a href="https://tychcka.github.io/PVZHelper/"><strong>Открыть приложение / Live Demo</strong></a> ·
  <a href="#русский">Русский</a> ·
  <a href="#english">English</a>
</p>

---

## Русский

**PVZHelper** — автономное веб-приложение под iPhone (PWA) для владельцев пунктов выдачи заказов. Работает полностью локально в браузере без серверов, регистрации и подписок.

### Возможности

* **Смены сотрудников** — тёмный календарь до 2100 года в стиле Supershift с поддержкой нескольких сотрудников в один день и режимом быстрой расстановки (карандаш).
* **Отчеты и расчёт выплат** — автоматический подсчёт смен и зарплат по периодам выплат (по умолчанию `10–24` и `25–9` или любые свои границы), отдельные поля для премий, авансов и удержаний, отметка «Выплачено» по каждому сотруднику и копирование готовой расчётки.
* **Умная стажировка** — отдельная ставка на период обучения с переводом на основную ставку с выбранной даты (прошлые смены не пересчитываются).
* **Финансы и аналитика** — учёт доходов, зарплат, постоянных и разовых расходов, быстрое добавление фиксированных трат в один тап, сравнение прибыли с прошлым месяцем и сводка «Итоги года» с диаграммой по 12 месяцам.
* **Налоги и напоминания** — расчёт налога УСН (по умолчанию 6%) с историей оплат, умные уведомления внутри приложения о ближайших платежах (аренда, интернет, видеонаблюдение, зарплаты) и резервном копировании.
* **Команда** — карточки сотрудников с графиком, ставками, архивом, исключением из ФОТ и кнопкой быстрого звонка.
* **Экспорт и бэкап** — выгрузка отчётов в CSV (UTF-8 для Excel / Numbers) и полная резервная копия базы в JSON.

### Установка на iPhone

1. Откройте [https://tychcka.github.io/PVZHelper/](https://tychcka.github.io/PVZHelper/) в браузере **Safari**.
2. Нажмите **«Поделиться»** внизу экрана → **«На экран „Домой“»**.
3. Нажмите **«Добавить»** — приложение будет запускаться на весь экран как нативное.

### Конфиденциальность и данные

Все записи хранятся **только локально на вашем устройстве** (`localStorage`) и никуда не передаются. Для переноса на другой телефон или защиты от очистки кэша Safari используйте встроенный экспорт в **«Еще → Резервная копия (JSON)»**.

### Технологии

* Чистый HTML5, CSS3 и Vanilla JavaScript в одном автономном файле (`index.html`) без сторонних фреймворков и CDN.
* Адаптация под iOS (`viewport-fit=cover`, `safe-area-inset`, Web Share API).

---

## English

**PVZHelper** is a lightweight, dark-mode mobile web app (PWA) designed for pickup point owners to manage employee shifts, payroll, expenses, and taxes directly from an iPhone. It runs 100% client-side with zero backend or accounts required.

### Features

* **Shift Calendar** — Supershift-inspired dark calendar through 2100, supporting multiple staff per day and a quick-paint mode for fast scheduling.
* **Payroll & Reports** — Automatic shift counting and payout calculation across custom pay periods (default `10–24` and `25–9`), separate fields for bonuses, advances, and deductions, per-employee "Paid" tracking, and one-tap text payslips.
* **Internship Tracking** — Dedicated trainee shift rate with date-based graduation to the standard rate while preserving historical shift calculations.
* **Finances & Yearly Overview** — Net profit tracking (`Income − Salaries − Expenses − Tax`), one-tap preset expenses, month-over-month profit comparison, and an interactive 12-month yearly summary chart.
* **Taxes & Smart Reminders** — Monthly tax tracking (default 6%) with payment dates, plus in-app reminders for upcoming recurring bills, paydays, and periodic backups.
* **Staff Management** — Employee profiles with shift hours, rates, tap-to-call phone numbers, payroll exclusion toggle, and archive support.
* **Export & Backup** — Native Share export to CSV (UTF-8 with BOM for Excel / Apple Numbers) and full JSON backup/restore.

### Add to iPhone Home Screen

1. Open [https://tychcka.github.io/PVZHelper/](https://tychcka.github.io/PVZHelper/) in **Safari**.
2. Tap the **Share** button → **Add to Home Screen**.
3. Tap **Add** to launch it in full-screen standalone mode.

### Privacy & Storage

All data stays **strictly on your device** in browser `localStorage` — nothing is sent to any external server. Use **More → Backup (JSON)** regularly to save a copy to iCloud Drive or Files.

### Tech Stack

* Single-file zero-dependency HTML5, CSS3, and modular Vanilla JavaScript (`index.html`).
* Native-feel iOS PWA layout (`safe-area-inset`, touch gestures, Web Share API).

---

<p align="center">
  Made by <strong>Tychcka</strong>
</p>
