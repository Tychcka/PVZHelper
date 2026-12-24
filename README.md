<p align="center">
  <a href="https://github.com/Tychcka/PVZHelper/blob/main/icon.png">
    <img src="https://github.com/Tychcka/PVZHelper/raw/main/icon.png" width="104" height="104" alt="PVZHelper">
  </a>
</p>

<h1 align="center">PVZHelper</h1>

<p align="center">
  Смены, зарплаты и прибыль по каждому пункту выдачи заказов.<br>
  Shift planning, payroll and profit tracking for pickup points.
</p>

<p align="center">
  <a href="https://tychcka.github.io/PVZHelper/"><strong>Открыть приложение / Live Demo</strong></a>
  · <a href="#русский">Русский</a>
  · <a href="#english">English</a>
</p>

## Русский

**PVZHelper** помогает составить график смен, рассчитать выплаты сотрудникам и посмотреть, сколько заработал каждый ПВЗ. У приложения тёмная тема и интерфейс под iPhone. Оно работает в браузере без регистрации и подписки. Данные остаются на устройстве.

### Что нового в v1.7

- **Запуск без интернета.** Откройте приложение по HTTPS и дождитесь надписи «Готово к работе без интернета» внизу вкладки «Еще». Теперь можно закрыть приложение, отключить сеть и запустить его снова с того же адреса. Для ярлыка на iPhone проверьте готовность именно в приложении с домашнего экрана.
- **Личный график.** Откройте «Сотрудники» → «Смены» → «Личный график». Выберите человека и месяц. Поделитесь текстом, скопируйте его или сохраните PDF. В графике указаны ПВЗ, адрес, имя, даты и время смен. Данных коллег, телефонов и сумм выплат в нём нет.
- **Блокировка при сворачивании.** Включите PIN в «Еще» → «Защита входа». Когда страница станет скрытой, приложение закроет открытые формы и запросит код при возврате. Сохраните изменения перед выходом.

Для размещения на GitHub Pages загрузите вместе `index.html`, `sw.js`, `manifest.webmanifest` и `icon.svg` из одной сборки. Оставьте свой `icon.png` в той же папке. Офлайн-копия приложения хранится в браузере отдельно от базы. После очистки кэша снова откройте приложение с интернетом.

### Возможности версии 1.6

| Функция | Как пользоваться |
| --- | --- |
| **Автографик** | В разделе «Смены» нажмите «Автографик». Выберите сотрудника, первый рабочий день и цикл `2/2`, `3/3`, `5/2`, `1/3` или свой. Нажмите «Проверить», затем «Применить». |
| **История ставок** | В карточке сотрудника выберите дату, с которой действует новая ставка. Если повысить ставку с 15-го числа, смены по 14-е включительно сохранят прежнюю стоимость. |
| **Прогноз прибыли** | Откройте текущий месяц в «Финансах» и нажмите «Прогноз на конец месяца». Введите ожидаемый доход, чтобы увидеть прибыль с учётом зарплат, расходов, плановых платежей и налога. Записи в финансах не изменятся. |
| **Отчёты в PDF** | Для ведомости выберите «Отчеты» → «•••» → «Ведомость в PDF». Для списка операций нажмите «PDF» рядом с заголовком «Операции за месяц» в «Финансах». |
| **Отмена действия** | Нажмите «Отменить» в уведомлении или «Еще» → «Отменить последнее действие». Так можно отменить и весь автографик за один раз. |
| **Корзина** | В разделе «Еще» → «Корзина» выберите удалённую запись и нажмите «Вернуть». Доступны до 40 последних записей за 30 дней. |
| **Автокопии** | В разделе «Еще» → «Автокопии» хранится до пяти локальных копий всей базы. Приложение создаёт их перед первым изменением за день и перед заменой базы. |
| **Вход по PIN-коду** | Включите «Еще» → «Защита входа» и задайте от 6 до 12 цифр. База, корзина и автокопии хранятся в зашифрованном виде. Блокировка срабатывает после пяти минут бездействия. |

### Повседневная работа

- **Пункты выдачи.** В одной базе можно вести до 200 ПВЗ. У каждого свои сотрудники, календарь и платежи. В разделе «Все ПВЗ» видны общая прибыль и результат каждой точки за месяц или год.
- **Смены и команда.** Назначайте нескольких сотрудников на один день, заполняйте календарь карандашом, задавайте ставку стажёра и дату перехода на основную ставку. Карточку ушедшего сотрудника можно перенести в архив.
- **Зарплаты.** По умолчанию периоды идут с 10-го по 24-е и с 25-го по 9-е следующего месяца. Границы можно изменить. Добавляйте премии, авансы и удержания, копируйте расчётный листок или общую ведомость. При отметке «Выплачено» можно сразу записать расход в «Финансы».
- **Быстрая выплата.** В разделе «Финансы» → «Зарплаты» выберите сотрудника. Приложение предложит суммы за оба периода и за одну смену, подставит сумму и комментарий.
- **Доходы и расходы.** Учитывайте поступления от Ozon и Яндекса по отдельности. Налог считается с общего дохода по ставке ПВЗ, по умолчанию 6%. При вводе дохода можно быстро выбрать 25-е число. Для регулярных расходов задайте сумму и день платежа. Напоминания о платежах, зарплатах и резервных копиях появятся на вкладке «Смены».
- **Выгрузка.** В разделе «Еще» выберите «Экспорт всех ПВЗ в CSV», чтобы открыть данные в Excel или Numbers. Для переноса базы на другое устройство используйте JSON.

### Как добавить на iPhone

1. Откройте [PVZHelper](https://tychcka.github.io/PVZHelper/) в Safari.
2. Нажмите «Поделиться» → «На экран „Домой“».
3. Нажмите «Добавить» и запустите приложение с домашнего экрана.

### Хранение данных и резервные копии

Записи и автокопии хранятся в браузере на этом устройстве (`localStorage`). Синхронизации между устройствами нет. При очистке данных сайта можно потерять и базу, и автокопии.

**Перед обновлением, сменой устройства или включением PIN** сохраните отдельную копию через «Еще» → «Резервная копия (JSON)». Выберите папку в «Файлах» или iCloud Drive.

- Для копии с паролем удерживайте «Резервная копия (JSON)» около секунды. На компьютере нажмите на строку с зажатой клавишей `Shift`. Задайте отдельный пароль длиной от 12 символов.
- PIN защищает данные в приложении. Обычные файлы JSON, CSV и PDF выгружаются без пароля. Восстановить забытый PIN нельзя.
- Для переноса данных выберите «Еще» → «Восстановить из JSON» и проверьте сводку. **После подтверждения приложение заменит данные всех ПВЗ и очистит корзину.** Поддерживаются копии версий 1.5 и 1.6.

### Технологии

HTML, CSS и JavaScript без внешних библиотек. Для запуска с диска есть автономный файл `PVZHelper.html`. На сайте за запуск без сети отвечает Service Worker. Расчёты и создание PDF выполняются на устройстве. Для шифрования используется Web Crypto API.

---

## English

**PVZHelper** helps pickup point owners plan shifts, calculate pay and track profit across locations. It has a dark theme designed for iPhone and runs in the browser without an account or subscription. Records stay on your device. The interface is in Russian, so the instructions below include the labels you’ll see on screen.

### What’s new in v1.7

- **Offline launch.** Open the app over HTTPS and wait for «Готово к работе без интернета» at the bottom of «Еще». You can then reopen the same address without a connection. On iPhone, check the status from the Home Screen app if that is how you usually launch it.
- **Individual schedules.** Go to «Сотрудники» → «Смены» → «Личный график». Choose a person and month. Share the text, copy it or save a PDF. It includes the location, address, employee name, dates and shift times. It excludes other employees, phone numbers and pay.
- **Lock on backgrounding.** Enable a PIN under «Еще» → «Защита входа». Once the page becomes hidden, the app closes open forms and requires the PIN on return. Save edits before leaving.

For GitHub Pages, deploy `index.html`, `sw.js`, `manifest.webmanifest` and `icon.svg` together from the same build. Keep your existing `icon.png` in the same folder. The browser caches the app separately from the database. After clearing the cache, reopen the app online.

### Features introduced in v1.6

| Feature | How to use it |
| --- | --- |
| **Recurring shifts** | Go to «Смены» → «Автографик». Choose an employee, a start date and a work/rest pattern such as `2/2`, `3/3`, `5/2` or `1/3`, or set your own. Select «Проверить» to preview and «Применить» to apply. |
| **Rate history** | Set the effective date in the employee’s profile. A raise starting on the 15th leaves shifts through the 14th at the previous rate. |
| **Profit forecast** | Open the current month in «Финансы» and select «Прогноз на конец месяца». Try a revenue estimate to see profit after payroll, expenses, scheduled bills and tax. This leaves your transactions unchanged. |
| **PDF reports** | For payroll, go to «Отчеты» → «•••» → «Ведомость в PDF». For monthly transactions, select «PDF» next to «Операции за месяц» in «Финансы». |
| **Undo** | Tap «Отменить» in the notification or choose «Еще» → «Отменить последнее действие». You can undo an entire schedule in one step. |
| **Trash** | Go to «Еще» → «Корзина», choose a record and tap «Вернуть». Trash keeps up to 40 recent entries for 30 days. |
| **Local snapshots** | Open «Еще» → «Автокопии» to restore the full database. The app keeps up to five snapshots, taken before the first change of the day and before replacing the database. |
| **PIN lock** | Set a 6–12 digit PIN under «Еще» → «Защита входа». The app encrypts the database, trash and snapshots, then locks after five minutes of inactivity. |

### Everyday tasks

- **Locations.** Manage up to 200 pickup points in one database. Each has its own team, calendar and payments. «Все ПВЗ» shows monthly or annual profit for each location and the combined total.
- **Shifts and staff.** Assign several people to one day, use the pencil tool to fill the calendar, set a trainee rate and choose when regular pay starts. Archive former employees to keep their history.
- **Payroll.** The default pay periods run from the 10th to the 24th and from the 25th to the 9th of the following month. You can change both dates. Add bonuses, advances and deductions, copy a payslip or the full payroll, and optionally record a payment as an expense when marking it paid.
- **Quick payments.** Select an employee in «Финансы» → «Зарплаты». The app suggests amounts for both pay periods and a single shift, then fills in the amount and comment.
- **Income and expenses.** Track Ozon and Yandex revenue separately. The app applies each location’s tax rate to combined revenue. The default is 6%. Use the shortcut to date a payment on the 25th. Set amounts and due dates for recurring bills. The «Смены» tab shows reminders for bills, payroll and backups.
- **Export.** Select «Еще» → «Экспорт всех ПВЗ в CSV» for Excel or Numbers. Use JSON to move the database to another device.

### Add to your iPhone

1. Open [PVZHelper](https://tychcka.github.io/PVZHelper/) in Safari.
2. Tap **Share** → **Add to Home Screen**.
3. Tap **Add** and launch the app from your Home Screen.

### Storage and backups

Records and snapshots live in your browser’s `localStorage` on this device. There is no cross-device sync. Clearing site data can remove both the database and its snapshots.

**Before updating, switching devices or enabling a PIN**, save a separate backup via «Еще» → «Резервная копия (JSON)». Choose a folder in Files or iCloud Drive.

- To protect a backup with a password, press and hold «Резервная копия (JSON)» for about a second, or hold `Shift` and click on a computer. Choose a separate password of at least 12 characters.
- The PIN protects data inside the app. Standard JSON, CSV and PDF exports have no password. A forgotten PIN cannot be recovered.
- To import a backup, choose «Еще» → «Восстановить из JSON» and review the summary. **Confirming replaces all locations and empties the trash.** Backups from v1.5 and v1.6 are supported.

### Technology

PVZHelper uses HTML, CSS and JavaScript with no external libraries. Open the standalone `PVZHelper.html` file locally or use the website with its service worker for offline launch. Calculations and PDF generation run on the device. Encryption uses the Web Crypto API.
