# EstateHub

**EstateHub** — платформа для купівлі та продажу нерухомості напряму, де покупець, продавець і юрист працюють в одному спільному просторі. Від першого перегляду на карті до передачі ключів: запис на огляд, пропозиції ціни, депозит, Condition Day і Possession Day, документи угоди та сповіщення на кожному кроці — без хаосу в листуванні та месенджерах.

Кожна роль бачить власний кабінет зі своїми інструментами й статистикою, а вся угода проходить чіткий, прозорий процес: **Offer → Deposit → Condition Day → Possession Day**.

Побудовано на **Laravel 12**, **React 19**, **TypeScript** та **Inertia.js v3**. Код проєкту знаходиться в репозиторії/папці `MPRealEstate`.

---

## Можливості

### Продавець (Seller)

- **Створення та редагування оголошень** — повна картка об'єкта: тип, ціна, спальні, ванні, площа, ділянка, рік побудови, гараж, підвал, HOA-внески, податки на нерухомість, позначка «ціну знижено», ключові слова.
- **Адреса з автодоповненням і картою** — пошук адреси через Mapbox SearchBox, вибір точки на карті з автоматичним зворотним геокодуванням (Канада).
- **Галерея фотографій** — головне фото та додаткові зображення, заміна й видалення; ліміт розміру файлу автоматично враховує налаштування PHP сервера (`upload_max_filesize`, `post_max_size`).
- **Деактивація оголошення** — м'яке видалення: оголошення зникає з пошуку, але історія пропозицій, переглядів і угод зберігається.
- **Керування записами на огляд** — підтвердження з кодом доступу до об'єкта або відхилення з причиною.
- **Вхідні пропозиції** — перегляд, прийняття чи відхилення; прийняття автоматично відкриває угоду та переводить оголошення в статус `pending`.
- **Дії в угоді** — встановлення суми security deposit, підтвердження оплати депозиту, Condition Day та Possession Day.
- **Аналітичний дашборд** — перегляди оголошень (усього, унікальні, сьогодні, за 7 днів), додавання в обране, статистика пропозицій, угод і записів на огляд з графіками активності (Chart.js).

### Покупець (Buyer)

- **Розширений пошук** — фільтри за локацією (місто, провінція, поштовий індекс, вулиця), типом, ціною, кількістю спалень і ванних, площею, ділянкою, роком побудови, гаражем, підвалом, HOA-внесками, податками, знижкою ціни, датою публікації та ключовими словами.
- **Інтерактивна карта** — легкий JSON-ендпоінт для тисяч пінів, групування об'єктів в одній будівлі в один пін зі слайдером-попапом (фото, ціна в CAD, посилання), повноекранний режим.
- **Обране** — збереження оголошень, окрема сторінка та фільтр «лише обране»; на дашборді — кількість доданих за останній тиждень.
- **Нещодавно переглянуті** — історія переглядів оголошень на дашборді.
- **Запис на огляд** — вибір часу слотами по 30 хвилин (:00 / :30), захист від подвійного бронювання того самого слоту, скасування запису покупцем.
- **Календар оглядів** — календар із підсвіченими днями запланованих візитів і зведенням (очікують, підтверджені, найближчий огляд).
- **Пропозиції ціни** — надсилання пропозиції з повідомленням, сторінка «Мої пропозиції» зі статусами.
- **Дії в угоді** — позначення депозиту як оплаченого, вибір дат Condition Day та Possession Day.
- **Галерея** — окремі версії для десктопу та мобільних, повноекранний перегляд (lightbox) на базі Swiper.

### Юрист (Lawyer)

- **Запрошення в угоду за номером юриста** — покупець або продавець додає свого юриста через його `lawyer_number`; система позначає, на чиєму боці юрист.
- **Кабінет юриста** — список призначених угод і статистика: закриті та активні угоди.
- **Хронологія угоди** — таймлайн етапів з датами: встановлення, оплата й підтвердження депозиту, вибір і підтвердження Condition Day та Possession Day.
- **Спільні документи** — доступ до файлів угоди разом із покупцем і продавцем.

### Спільне для учасників угоди

- **Документи угоди** — завантаження PDF, DOC і DOCX до 10 МБ, завантаження та видалення; автор файлу зберігається.
- **Розірвання угоди** — запит від однієї сторони, підтвердження або відхилення іншою; при підтвердженні документи угоди видаляються, а об'єкт повертається в продаж.
- **Сповіщення** — 18 типів (огляди, пропозиції, депозит, Condition Day, Possession Day, запрошення юриста, розірвання угоди), що надсилаються через пошту та базу даних у фоновій черзі.
- **Центр сповіщень** — дзвіночок з лічильником непрочитаних, позначення одного або всіх як прочитаних.

### Адміністратор (Admin)

- **Дашборд** — загальна кількість користувачів, оголошень та угод.

### Інші можливості

- **Демо-сторінка `/demo`** — картки ролей (покупець, продавець, юрист) відкривають форму входу з уже підставленим демо-email.
- **Головна сторінка** — жива статистика платформи (користувачі, оголошення, активні угоди) з кешуванням на 15 хвилин.
- **Реєстрація з вибором ролі** — роль обирається при реєстрації; роль адміністратора недоступна для публічної реєстрації.
- **Підтвердження email і скидання пароля** — на базі Laravel Breeze.
- **Доступ за ролями** — маршрути розділені за ролями через `spatie/laravel-permission`, політики доступу до оголошень (редагувати й деактивувати може лише власник).
- **Архітектура** — бізнес-логіка угод винесена в окремі Actions (`lorisleiva/laravel-actions`) та сервіси.
- **Моніторинг** — Laravel Telescope для запитів, черг і помилок; health-check за адресою `/up`.
- **Тести** — Pest для бекенду, Vitest + Testing Library для фронтенду.

---

## Технологічний стек

| Шар | Технологія |
|---|---|
| Backend | Laravel 12, PHP 8.4, Inertia.js v3, Laravel Actions |
| Frontend | React 19, TypeScript, Inertia.js v3, MUI v7, MUI X Date Pickers, Vite |
| Графіки / слайдери | Chart.js (`react-chartjs-2`), Swiper |
| Database | MySQL 8.2 |
| Cache / Queue | Redis 7 |
| Maps | Mapbox GL + `@mapbox/search-js-react` |
| Auth / Roles | Laravel Breeze + `spatie/laravel-permission` |
| Моніторинг | Laravel Telescope |
| Тести | Pest, Vitest + Testing Library |
| Dev Server | Docker + nginx (port 8000) |

---

## Вимоги

- Docker Desktop
- Node.js 22+ & npm
- PHP 8.4+ (усередині Docker — локальне встановлення для запуску не потрібне)

---

## Структура проєкту

```
MPRealEstate/
├── laravel/          ← Laravel 12 app (PHP backend + React/TS frontend)
│   ├── app/
│   ├── resources/js/ ← React 19 + TypeScript + Inertia.js pages & components
│   └── ...
├── docker/           ← Docker Compose configuration
│   └── docker-compose.yaml
├── scripts/          ← server deployment scripts
└── README.md
```

---

## Docker-сервіси

| Сервіс | Контейнер | Призначення | Порт |
|---|---|---|---|
| `php` | mprealestate-php | Laravel-застосунок + PHP-FPM (PHP 8.4) | — |
| `nginx` | mprealestate-nginx | Вебсервер | 8000 |
| `node` | mprealestate-node | Node 22, збірка фронтенду | — |
| `mysql` | mprealestate-mysql | MySQL 8.2 | 3316 |
| `redis` | mprealestate-redis | Кеш + черги | 6379 |

---

## Встановлення

```bash
# 1. Copy environment file
cp laravel/.env.example laravel/.env

# 2. Start Docker services
cd docker && docker compose up -d

# 3. Install PHP dependencies
docker compose exec php composer install

# 4. Generate app key
docker compose exec php php artisan key:generate

# 5. Run migrations with seeders
docker compose exec php php artisan migrate --seed

# 6. Install Node dependencies and start dev server
cd ../laravel && npm install && npm run dev
```

Відкрийте **http://localhost:8000** у браузері.

---

## Основні команди

```bash
# Start services
cd docker && docker compose up -d

# Stop services
cd docker && docker compose down

# Artisan
cd docker && docker compose exec php php artisan <command>

# Composer
cd docker && docker compose exec php composer <command>

# Run migrations
cd docker && docker compose exec php php artisan migrate

# Fresh migrations with seeders
cd docker && docker compose exec php php artisan migrate:fresh --seed

# Run tests (Pest)
cd docker && docker compose exec php php artisan test

# Fix code style (Pint)
cd docker && docker compose exec php ./vendor/bin/pint

# Frontend dev server (run from laravel/)
cd laravel && npm run dev

# Frontend build
cd laravel && npm run build

# Frontend tests (Vitest, run from laravel/)
cd laravel && npm run test
```

---

## Демо-дані для презентації

Використовуйте, коли потрібна чиста база даних, готова до презентації: з оголошеннями, пропозиціями, записами на огляд, угодами та етапами процесу.

```bash
# Reset the database and seed the full demo dataset
cd docker && docker compose exec php php artisan migrate:fresh --seed

# Re-apply only the named showcase scenarios
cd docker && docker compose exec php php artisan db:seed --class=PresentationScenarioSeeder
```

### Демо-акаунти

Усі демо-акаунти використовують пароль: `password`

| Роль | Email |
|---|---|
| Admin | `admin@example.com` |
| Buyer | `buyer@example.com` |
| Buyer | `buyer2@example.com` |
| Seller | `seller@example.com` |
| Seller | `seller2@example.com` |
| Lawyer | `lawyer@example.com` |

### Демонстраційні сценарії

Ці оголошення створюються з назвами, що починаються з `Presentation - `, тож їх легко знайти в інтерфейсі та базі даних.

| Назва оголошення | Що демонструє |
|---|---|
| `Presentation - Viewing Request Pending` | Запит покупця на огляд очікує підтвердження продавця |
| `Presentation - Viewing Approved` | Підтверджений огляд із кодом доступу |
| `Presentation - Offer Negotiation` | Кілька пропозицій на одне оголошення, включно з очікуваними та відхиленими |
| `Presentation - Deal Started` | Прийнята пропозиція з щойно відкритою угодою |
| `Presentation - Deposit In Progress` | Security deposit запитано та позначено як оплачений |
| `Presentation - Condition Day Stage` | Депозит підтверджено, Condition Day обрано |
| `Presentation - Break Request Pending` | Активна угода з очікуваним запитом на розірвання |
| `Presentation - Broken Deal Reopened` | Розірвана угода, об'єкт повернуто в статус `available` |
| `Presentation - Closed Sale` | Повністю завершена угода, оголошення в статусі `sold` |

### Примітки до демо

- `buyer@example.com` і `buyer2@example.com` — найкращі акаунти, щоб показати оголошення, пропозиції, записи на огляд і перебіг угоди з боку покупця.
- `seller@example.com` і `seller2@example.com` — найкращі акаунти, щоб показати вхідні пропозиції, керування оглядами та дії продавця в угоді.
- `lawyer@example.com` прив'язаний до демонстраційних угод, тож можна показати кабінет юриста та хронологію угоди.
- Сідер також створює додаткові дані поза сценаріями, тож застосунок виглядає наповненим.
- Сторінка **http://localhost:8000/demo** дозволяє обрати роль і відкрити форму входу з уже підставленим демо-email.

---

## Скрипти для деплою на сервер

Папка `scripts/` містить bash-скрипти для керування деплоєм на сервері в `/var/www/MPRealEstate`.

### Оновлення проєкту

Підтягує останні зміни з поточної гілки та перевстановлює PHP-залежності:

```bash
/var/www/MPRealEstate/scripts/update.sh
```

Що робить: `git pull` → `composer install --optimize-autoloader`

> Міграції навмисно не входять у скрипт. Запускайте їх вручну після перевірки змін:
> ```bash
> php artisan migrate:status
> php artisan migrate --force
> ```

### Перезбірка фронтенду + оптимізація бекенду

Перевстановлює Node-залежності, збирає фронтенд, очищає та перебудовує кеш Laravel:

```bash
/var/www/MPRealEstate/scripts/rebuild.sh
```

Що робить: `npm ci` → `npm run build` → `php artisan optimize:clear` → `php artisan optimize`

### Типовий процес деплою

```bash
# 1. Pull latest code + update PHP deps
/var/www/MPRealEstate/scripts/update.sh

# 2. Check and apply migrations (if any)
php artisan migrate:status
php artisan migrate --force

# 3. Rebuild frontend and optimize backend
/var/www/MPRealEstate/scripts/rebuild.sh
```

---

## Обробники черг

Сповіщення (пошта + база даних) обробляються асинхронно через **черги Redis**.

```bash
# Start the queue worker
cd docker && docker compose exec php php artisan queue:work

# List failed jobs
docker compose exec php php artisan queue:failed

# Retry all failed
docker compose exec php php artisan queue:retry all

# Clear failed queue
docker compose exec php php artisan queue:flush
```

---

## Оточення — ключові змінні

```env
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel
DB_PASSWORD=password

REDIS_HOST=redis
QUEUE_CONNECTION=redis

VITE_APP_NAME=MPRealEstate
VITE_MAPBOX_TOKEN=your_mapbox_token
```

---

## Ліцензія

MIT
