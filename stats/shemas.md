# Документація схеми бази даних

Схема PostgreSQL описує користувачів, аніме, жанри, епізоди, коментарі, персональні списки перегляду та сесії. Нижче наведено стан таблиць після застосування всіх міграцій у `server/db/migrations`.

## Діаграма сутність-зв'язок (ERD)

```mermaid
erDiagram
    USERS ||--o{ COMMENTS : writes
    USERS ||--o{ USER_LINKS : owns
    USERS ||--o{ SESSIONS : has
    ANIMES ||--o{ COMMENTS : receives
    ANIMES ||--o{ EPISODES : contains
    ANIMES ||--o{ UPCOMING_EPISODES : schedules
    ANIMES ||--o{ GENRES : categorized_as
    ANIMES ||--o{ ANIME_LIST_UNITS : tracked_in
    USERS ||--o{ ANIME_LIST_UNITS : tracks
```

`anime_list_units.user_id` не має зовнішнього ключа на `users` у поточній схемі, тому зв'язок із `users` на ERD відображає логічне призначення поля, а не формальне обмеження бази даних.

## Опис таблиць

### Таблиця: `users`

**Призначення:** облікові записи, профілі та налаштування користувачів.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `user_id` | `UUID` | PRIMARY KEY, DEFAULT `uuidv7()` | Ідентифікатор користувача |
| `nickname` | `VARCHAR(30)` | NOT NULL | Публічне ім'я користувача |
| `full_name` | `VARCHAR(100)` | NOT NULL | Повне ім'я |
| `email` | `TEXT` | NOT NULL | Адреса електронної пошти |
| `google_id` | `TEXT` | UNIQUE, NULL | Ідентифікатор Google для OAuth-входу |
| `bio` | `TEXT` | NOT NULL, DEFAULT `''` | Опис профілю |
| `password_hash` | `TEXT` | NULL | Хеш пароля; може бути відсутнім для Google-входу |
| `avatar_id` | `UUID` | NULL | Ідентифікатор аватара у сховищі |
| `max_streak` | `INT` | NOT NULL, DEFAULT `0`, CHECK `>= 0` | Найдовша серія днів перегляду |
| `timezone` | `TEXT` | NOT NULL, DEFAULT `'Europe/Kyiv'` | Часовий пояс користувача |
| `streak_start_date` | `DATE` | NULL | Початок поточної серії |
| `last_watch_date` | `DATE` | NULL | Дата останнього перегляду |
| `profile_frame_url` | `TEXT` | NULL | Посилання на рамку профілю |
| `profile_background_url` | `TEXT` | NULL | Посилання на фон профілю |
| `user_role` | `user_role_enum` | NOT NULL, DEFAULT `'user'` | Роль: `user` або `admin` |
| `user_status` | `user_status_enum` | NOT NULL, DEFAULT `'active'` | Статус: `active`, `banned` або `deactivated` |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `now()` | Час створення запису |
| `updated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `now()` | Час останнього оновлення |

Додаткове обмеження: має бути задано принаймні один спосіб входу — `password_hash` або `google_id`.

**Індекси:**
- `idx_users_status` на `user_status`.
- `idx_users_unique_lower_nickname` — унікальний індекс на `lower(nickname)`.
- `idx_users_unique_lower_email` — унікальний індекс на `lower(email)`.
- Унікальне обмеження на `google_id`.

**Зв'язки:**
- Один-до-багатьох із `comments` через `comments.author_id`; видалення користувача каскадно видаляє його коментарі.
- Один-до-багатьох із `user_links` через `user_links.user_id`; видалення користувача каскадно видаляє посилання.
- Один-до-багатьох із `sessions` через `sessions.user_id`; видалення користувача каскадно видаляє сесії.

### Таблиця: `animes`

**Призначення:** каталог аніме та його описові й зовнішні ідентифікатори.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `anime_id` | `UUID` | PRIMARY KEY, DEFAULT `uuidv7()` | Ідентифікатор аніме |
| `slug` | `TEXT` | NOT NULL, UNIQUE | URL-ідентифікатор |
| `title_ua` | `TEXT` | NOT NULL, DEFAULT `''` | Українська назва |
| `title_en` | `TEXT` | NOT NULL, DEFAULT `''` | Англійська назва |
| `title_original` | `TEXT` | NOT NULL, DEFAULT `''` | Оригінальна назва |
| `anime_description` | `TEXT` | NOT NULL, DEFAULT `''` | Опис аніме |
| `cover_id` | `UUID` | NULL | Ідентифікатор обкладинки у сховищі |
| `production_studio` | `TEXT` | NOT NULL, DEFAULT `''` | Студія-виробник |
| `mal_id` | `BIGINT` | UNIQUE, NULL | Ідентифікатор у MyAnimeList |
| `anilist_id` | `BIGINT` | UNIQUE, NULL | Ідентифікатор у AniList |
| `hikka_id` | `TEXT` | UNIQUE, NULL | Ідентифікатор у Hikka |
| `imdb_id` | `TEXT` | UNIQUE, NULL | Ідентифікатор у IMDb |
| `year_released` | `SMALLINT` | NULL, CHECK `>= 1900` | Рік виходу |
| `avg_episode_duration` | `SMALLINT` | NOT NULL, DEFAULT `0`, CHECK `>= 0` | Середня тривалість епізоду |
| `episodes_count` | `SMALLINT` | NOT NULL, DEFAULT `0`, CHECK `>= 0` | Кількість епізодів |
| `age_restriction` | `mpaa_rating_enum` | NULL | Віковий рейтинг |
| `anime_status` | `anime_status_enum` | NULL | Статус: `upcoming`, `ongoing`, `cancelled` або `finished` |
| `anime_format` | `anime_format_enum` | NOT NULL, DEFAULT `'tv'` | Формат: `tv`, `ova`, `ona`, `movie`, `special`, `music` або `other` |
| `available` | `BOOLEAN` | NOT NULL, DEFAULT `TRUE` | Чи доступне аніме в каталозі |

**Індекси:**
- `idx_animes_available` на `available`.
- Унікальні обмеження на `slug`, `mal_id`, `anilist_id`, `hikka_id` та `imdb_id`.

**Зв'язки:**
- Один-до-багатьох із `comments`, `episodes`, `upcoming_episodes`, `genres` і `anime_list_units`.
- Видалення аніме каскадно видаляє пов'язані записи в цих таблицях.

### Таблиця: `genres`

**Призначення:** зв'язує аніме з жанрами; один запис відповідає одному жанру одного аніме.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `anime_id` | `UUID` | NOT NULL, FK → `animes.anime_id` ON DELETE CASCADE, частина PRIMARY KEY | Аніме |
| `genre_type` | `genre_type_enum` | NOT NULL, частина PRIMARY KEY | Жанр зі скінченного переліку enum |

Складений первинний ключ `(anime_id, genre_type)` не дозволяє призначити той самий жанр тому самому аніме двічі.

**Індекси:**
- `idx_genres_type` на `genre_type`.
- Первинний ключ створює індекс на `(anime_id, genre_type)`.

**Зв'язки:** багато-до-одного з `animes`; разом таблиця реалізує зв'язок багато-до-багатьох між аніме та значеннями жанру.

### Таблиця: `episodes`

**Призначення:** доступні епізоди та інформація про їхню локалізацію.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `episode_id` | `BIGINT` | PRIMARY KEY, GENERATED ALWAYS AS IDENTITY | Ідентифікатор епізоду |
| `anime_id` | `UUID` | NOT NULL, FK → `animes.anime_id` ON DELETE CASCADE | Аніме, до якого належить епізод |
| `source_url` | `TEXT` | NOT NULL, UNIQUE | URL джерела епізоду |
| `episode_name` | `TEXT` | NOT NULL, CHECK після `trim` не порожній | Назва епізоду |
| `localization_studio` | `TEXT` | NOT NULL, DEFAULT `''` | Студія локалізації |
| `localization_type` | `episode_localization_type_enum` | NULL | Тип локалізації: `sub` або `dub` |

**Індекси:**
- `idx_episodes_anime_id` на `anime_id`.
- Унікальне обмеження на `source_url`.

**Зв'язки:** багато-до-одного з `animes`.

### Таблиця: `upcoming_episodes`

**Призначення:** розклад майбутніх епізодів.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `upcoming_episode_id` | `UUID` | PRIMARY KEY, DEFAULT `uuidv7()` | Ідентифікатор запису розкладу |
| `anime_id` | `UUID` | NOT NULL, FK → `animes.anime_id` ON DELETE CASCADE | Аніме |
| `episode_name` | `TEXT` | NOT NULL, CHECK після `trim` не порожній | Назва епізоду |
| `episode_date` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `now()` | Запланований час виходу |

**Індекси та унікальність:**
- `idx_upcoming_episodes_date` на `episode_date ASC`.
- UNIQUE на `(anime_id, episode_name)`.

**Зв'язки:** багато-до-одного з `animes`.

### Таблиця: `comments`

**Призначення:** коментарі користувачів до аніме.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `comment_id` | `BIGINT` | PRIMARY KEY, GENERATED ALWAYS AS IDENTITY | Ідентифікатор коментаря |
| `author_id` | `UUID` | NOT NULL, FK → `users.user_id` ON DELETE CASCADE | Автор |
| `anime_id` | `UUID` | NOT NULL, FK → `animes.anime_id` ON DELETE CASCADE | Обговорюване аніме |
| `content` | `TEXT` | NOT NULL, CHECK після `trim` не порожній | Текст коментаря |
| `created_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `now()` | Час створення |
| `is_edited` | `BOOLEAN` | NOT NULL, DEFAULT `FALSE` | Чи редагувався коментар |

**Індекси:**
- `idx_comments_anime_created` на `(anime_id, comment_id DESC)` для вибірки коментарів аніме у зворотному порядку.

**Зв'язки:** багато-до-одного з `users` (автор) та `animes`.

### Таблиця: `user_links`

**Призначення:** зовнішні посилання, додані до профілю користувача.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `user_link_id` | `BIGINT` | PRIMARY KEY, GENERATED ALWAYS AS IDENTITY | Ідентифікатор посилання |
| `user_id` | `UUID` | NOT NULL, FK → `users.user_id` ON DELETE CASCADE | Власник посилання |
| `user_link_url` | `TEXT` | NOT NULL | URL |

**Індекси та унікальність:** UNIQUE на `(user_id, user_link_url)`, щоб користувач не додавав однакове посилання повторно.

**Зв'язки:** багато-до-одного з `users`.

### Таблиця: `anime_list_units`

**Призначення:** персональний запис про перегляд конкретного аніме користувачем.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `user_id` | `UUID` | NOT NULL, частина PRIMARY KEY; FK на `users` не задано | Ідентифікатор користувача |
| `anime_id` | `UUID` | NOT NULL, FK → `animes.anime_id` ON DELETE CASCADE, частина PRIMARY KEY | Аніме у списку |
| `watched_episodes` | `INT` | NOT NULL, DEFAULT `0`, CHECK `>= 0` | Переглянута кількість епізодів |
| `repeat_times` | `INT` | NOT NULL, DEFAULT `0`, CHECK `>= 0` | Кількість повторних переглядів |
| `started_watching` | `DATE` | NOT NULL, DEFAULT поточна UTC-дата | Дата початку перегляду |
| `list_unit_status` | `anime_list_unit_status_enum` | NOT NULL, DEFAULT `'watching'` | Статус: `finished`, `watching`, `delayed` або `dropped` |
| `grade` | `SMALLINT` | NULL, CHECK від `-5` до `5` включно | Оцінка користувача |

**Індекси:** первинний ключ `(user_id, anime_id)` також підтримує пошук записів списку за користувачем та аніме.

**Зв'язки:** логічно багато-до-одного з `users` і `animes`; формальний зовнішній ключ задано лише на `anime_id`. Видалення аніме каскадно видаляє запис списку.

### Таблиця: `sessions`

**Призначення:** активні сесії автентифікації та дані для ротації refresh-токенів.

**Стовпці:**

| Стовпець | Тип | Обмеження | Опис |
|---|---|---|---|
| `session_id` | `BIGINT` | PRIMARY KEY, GENERATED ALWAYS AS IDENTITY | Ідентифікатор сесії |
| `user_id` | `UUID` | NOT NULL, FK → `users.user_id` ON DELETE CASCADE | Власник сесії |
| `refresh_token` | `BYTEA` | NULL, UNIQUE, CHECK NULL або довжина 64 байти | Поточний refresh-токен |
| `expire_time` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `now() + INTERVAL '180 days'` | Час завершення сесії |
| `device_type` | `TEXT` | NULL | Тип пристрою |
| `device_name` | `TEXT` | NULL | Назва пристрою |
| `os` | `TEXT` | NULL | Операційна система |
| `browser` | `TEXT` | NULL | Браузер |
| `user_location` | `TEXT` | NULL | Локація користувача |
| `ip_address` | `INET` | NULL | IP-адреса |
| `previous_refresh_token` | `BYTEA` | NULL, UNIQUE, CHECK NULL або довжина 64 байти | Попередній токен після ротації |
| `rotated_at` | `TIMESTAMPTZ` | NOT NULL, DEFAULT `now()` | Час останньої ротації токена |

**Індекси:**
- `idx_sessions_user_id` на `user_id`.
- `idx_sessions_expire_time` на `expire_time ASC`.
- Унікальні обмеження на `refresh_token` і `previous_refresh_token`.

**Зв'язки:** багато-до-одного з `users`.

## Рішення щодо дизайну

- **Структура та нормалізація.** Схема розділяє облікові записи, каталог аніме та залежні записи (епізоди, коментарі, жанри, посилання, сесії). Таблиця `genres` представляє жанровий зв'язок окремими рядками, а `anime_list_units` зберігає атрибути зв'язку користувача з аніме. Це відповідає переважно третій нормальній формі для реляційних даних; текстові описи й поля профілю залишаються в сутностях-власниках.
- **Обмеження й типи.** UUID застосовуються для публічних сутностей, а identity-ключі — для внутрішніх рядків. Enum-типи обмежують статуси й категорії фіксованими наборами. CHECK-обмеження забезпечують базову валідацію чисел і непорожнього тексту на рівні бази.
- **Компроміси.** Значення жанрів та статусів як enum спрощують валідацію, але зміна переліків потребує міграції. `anime_list_units.user_id` не має FK на `users`: схема не гарантує відсутність сирітських записів у списках при видаленні користувача. `updated_at` має значення за замовчуванням, але його автоматичне оновлення при кожній зміні має забезпечувати запит застосунку.
- **Стратегія індексування.** Унікальні й складені ключі обслуговують пошук за ідентифікаторами та запобігають дублікатам. Окремі індекси покривають фактичні фільтри/сортування: статус і нечутливий до регістру пошук користувачів, доступність аніме, жанр, епізоди за аніме, дату майбутнього епізоду, коментарі за аніме у зворотному порядку та сесії за користувачем/часом завершення. Окремих індексів на всі можливі поля немає, щоб не збільшувати вартість запису без підтвердженої потреби.