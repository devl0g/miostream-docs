## Аналітичні запити

### Олег Бондаренко

#### Запит 1: Публічний профіль і статистика користувача за UUID

**Назва sqlc-запиту:** `GetPublicUserProfileWithStatsById`

**Бізнес-питання:** які публічні дані профілю, показники перегляду аніме, оцінок, улюбленого жанру та коментарів має користувач із заданим UUID?

```sql
WITH target_user AS (
    SELECT
        "user_id",
        "nickname",
        "full_name",
        "bio",
        "avatar_id",
        "max_streak",
        "timezone",
        "streak_start_date",
        "last_watch_date",
        "profile_frame_url",
        "profile_background_url",
        "user_role",
        "user_status",
        "created_at",
        "updated_at"
    FROM public.users
    WHERE "user_id" = @user_id::uuid
    LIMIT 1
),
list_stats AS (
    SELECT
        lu.user_id,
        count(*) FILTER (WHERE lu.list_unit_status = 'finished')::int AS finished_anime_count,
        count(*) FILTER (WHERE lu.list_unit_status = 'watching')::int AS watching_anime_count,
        count(*) FILTER (WHERE lu.list_unit_status = 'delayed')::int AS delayed_anime_count,
        count(*) FILTER (WHERE lu.list_unit_status = 'dropped')::int AS dropped_anime_count,
        coalesce(sum(lu.watched_episodes), 0)::int AS watched_episodes_count,
        coalesce(sum(lu.watched_episodes * a.avg_episode_duration), 0)::int AS watched_minutes_estimate,
        count(lu.grade)::int AS rated_anime_count,
        round(avg(lu.grade)::numeric, 2)::float8 AS avg_grade
    FROM target_user tu
    INNER JOIN public.anime_list_units lu ON lu.user_id = tu.user_id
    LEFT JOIN public.animes a ON a.anime_id = alu_fix
    GROUP BY lu.user_id
),
comment_stats AS (
    SELECT
        c.author_id AS user_id,
        count(*)::int AS comments_count,
        count(DISTINCT c.anime_id)::int AS commented_animes_count
    FROM target_user tu
    INNER JOIN public.comments c ON c.author_id = tu.user_id
    GROUP BY c.author_id
),
genre_stats AS (
    SELECT
        lu.user_id,
        g.genre_type::text AS favorite_genre,
        row_number() OVER (
            PARTITION BY lu.user_id
            ORDER BY count(*) DESC, g.genre_type ASC
        ) AS rn
    FROM target_user tu
    INNER JOIN public.anime_list_units lu ON lu.user_id = tu.user_id
    INNER JOIN public.genres g ON g.anime_id = lu.anime_id
    WHERE lu.list_unit_status IN ('finished', 'watching')
    GROUP BY lu.user_id, g.genre_type
)
SELECT
    tu."user_id",
    tu."nickname",
    tu."full_name",
    tu."bio",
    tu."avatar_id",
    tu."max_streak",
    tu."timezone",
    tu."streak_start_date",
    tu."last_watch_date",
    tu."profile_frame_url",
    tu."profile_background_url",
    tu."user_role",
    tu."user_status",
    tu."created_at",
    tu."updated_at",
    coalesce(ls.finished_anime_count, 0)::int AS finished_anime_count,
    coalesce(ls.watching_anime_count, 0)::int AS watching_anime_count,
    coalesce(ls.delayed_anime_count, 0)::int AS delayed_anime_count,
    coalesce(ls.dropped_anime_count, 0)::int AS dropped_anime_count,
    coalesce(ls.watched_episodes_count, 0)::int AS watched_episodes_count,
    coalesce(ls.watched_minutes_estimate, 0)::int AS watched_minutes_estimate,
    coalesce(ls.rated_anime_count, 0)::int AS rated_anime_count,
    ls.avg_grade,
    coalesce(cs.comments_count, 0)::int AS comments_count,
    coalesce(cs.commented_animes_count, 0)::int AS commented_animes_count,
    gs.favorite_genre
FROM target_user tu
LEFT JOIN list_stats ls ON ls.user_id = tu.user_id
LEFT JOIN comment_stats cs ON cs.user_id = tu.user_id
LEFT JOIN genre_stats gs ON gs.user_id = tu.user_id AND gs.rn = 1;
```

- Окремі CTE `list_stats`, `comment_stats` і `genre_stats` зводять кожне джерело до одного рядка на користувача, тож `LEFT JOIN` не перемножує рядки.
- `FILTER` розкладає список за чотирма статусами без окремих проходів; `finished_anime_count` не змішується з `dropped` і `delayed`.
- `watched_minutes_estimate` дає орієнтовний час перегляду за `avg_episode_duration` і не враховує повторні перегляди.
- `avg_grade` лишається `NULL` без оцінок, бо `0` входить у шкалу `-5..5`.
- `row_number()` із сортуванням `count(*) DESC, g.genre_type ASC` детерміновано обирає один жанр серед `finished` і `watching`.
- Приватні поля (`email`, `password_hash`, `google_id`) виключені; `timezone`, `streak_start_date` і `last_watch_date` потрібні для обчислення поточного `streak` у коді.

#### Запит 2: Публічний профіль і статистика користувача за нікнеймом

**Назва sqlc-запиту:** `GetPublicUserProfileWithStatsByNickname`

**Бізнес-питання:** як отримати той самий публічний профіль і статистику активності за нікнеймом?

```sql
WITH target_user AS (
    SELECT
        "user_id",
        "nickname",
        "full_name",
        "bio",
        "avatar_id",
        "max_streak",
        "timezone",
        "streak_start_date",
        "last_watch_date",
        "profile_frame_url",
        "profile_background_url",
        "user_role",
        "user_status",
        "created_at",
        "updated_at"
    FROM public.users
    WHERE lower("nickname") = lower(@nickname::text)
    LIMIT 1
),
list_stats AS (
    SELECT
        lu.user_id,
        count(*) FILTER (WHERE lu.list_unit_status = 'finished')::int AS finished_anime_count,
        count(*) FILTER (WHERE lu.list_unit_status = 'watching')::int AS watching_anime_count,
        count(*) FILTER (WHERE lu.list_unit_status = 'delayed')::int AS delayed_anime_count,
        count(*) FILTER (WHERE lu.list_unit_status = 'dropped')::int AS dropped_anime_count,
        coalesce(sum(lu.watched_episodes), 0)::int AS watched_episodes_count,
        coalesce(sum(lu.watched_episodes * a.avg_episode_duration), 0)::int AS watched_minutes_estimate,
        count(lu.grade)::int AS rated_anime_count,
        round(avg(lu.grade)::numeric, 2)::float8 AS avg_grade
    FROM target_user tu
    INNER JOIN public.anime_list_units lu ON lu.user_id = tu.user_id
    LEFT JOIN public.animes a ON a.anime_id = lu.anime_id
    GROUP BY lu.user_id
),
comment_stats AS (
    SELECT
        c.author_id AS user_id,
        count(*)::int AS comments_count,
        count(DISTINCT c.anime_id)::int AS commented_animes_count
    FROM target_user tu
    INNER JOIN public.comments c ON c.author_id = tu.user_id
    GROUP BY c.author_id
),
genre_stats AS (
    SELECT
        lu.user_id,
        g.genre_type::text AS favorite_genre,
        row_number() OVER (
            PARTITION BY lu.user_id
            ORDER BY count(*) DESC, g.genre_type ASC
        ) AS rn
    FROM target_user tu
    INNER JOIN public.anime_list_units lu ON lu.user_id = tu.user_id
    INNER JOIN public.genres g ON g.anime_id = lu.anime_id
    WHERE lu.list_unit_status IN ('finished', 'watching')
    GROUP BY lu.user_id, g.genre_type
)
SELECT
    tu."user_id",
    tu."nickname",
    tu."full_name",
    tu."bio",
    tu."avatar_id",
    tu."max_streak",
    tu."timezone",
    tu."streak_start_date",
    tu."last_watch_date",
    tu."profile_frame_url",
    tu."profile_background_url",
    tu."user_role",
    tu."user_status",
    tu."created_at",
    tu."updated_at",
    coalesce(ls.finished_anime_count, 0)::int AS finished_anime_count,
    coalesce(ls.watching_anime_count, 0)::int AS watching_anime_count,
    coalesce(ls.delayed_anime_count, 0)::int AS delayed_anime_count,
    coalesce(ls.dropped_anime_count, 0)::int AS dropped_anime_count,
    coalesce(ls.watched_episodes_count, 0)::int AS watched_episodes_count,
    coalesce(ls.watched_minutes_estimate, 0)::int AS watched_minutes_estimate,
    coalesce(ls.rated_anime_count, 0)::int AS rated_anime_count,
    ls.avg_grade,
    coalesce(cs.comments_count, 0)::int AS comments_count,
    coalesce(cs.commented_animes_count, 0)::int AS commented_animes_count,
    gs.favorite_genre
FROM target_user tu
LEFT JOIN list_stats ls ON ls.user_id = tu.user_id
LEFT JOIN comment_stats cs ON cs.user_id = tu.user_id
LEFT JOIN genre_stats gs ON gs.user_id = tu.user_id AND gs.rn = 1;
```

Повторює агрегацію `GetPublicUserProfileWithStatsById`, але знаходить користувача через `lower("nickname") = lower(@nickname::text)` за унікальним індексом `idx_users_unique_lower_nickname`.

### Інші запити `users.sql`

| Запит | Призначення |
|---|---|
| `CreateUser` | Створює обліковий запис із часовим поясом за замовчуванням `Europe/Kyiv`. |
| `GetOrCreateUserByGoogleId` | Ідемпотентно створює або повертає користувача за `google_id` через `ON CONFLICT DO NOTHING`. |
| `GetUserById` | Повертає повний профіль користувача за UUID. |
| `GetUserByEmailOrNickname` | Знаходить користувача для входу за email або нікнеймом (без урахування регістру) разом із `password_hash`. |
| `GetUserByNickname` | Повертає профіль користувача за регістронезалежним нікнеймом. |
| `GetUserByEmail` | Повертає профіль користувача за регістронезалежним email. |
| `GetUserByGoogleId` | Повертає профіль користувача за `google_id`. |
| `GetPasswordHashById` | Читає лише `password_hash` для перевірки поточного пароля. |
| `UpdateUserProfile` | Частково оновлює `nickname`, `full_name`, `bio` і `timezone`, зберігаючи непередані поля. |
| `UpdateUserCustomization` | Оновлює `profile_frame_url` і `profile_background_url`; `null_fields` дозволяє явно скинути поле в `NULL`. |
| `UpdateUserPassword` | Записує новий `password_hash` за UUID. |
| `UpdateUserStreak` | Оновлює стрік лише за збігу попереднього стану (`max_streak`, дат і `timezone`) для захисту від гонок. |
| `UpdateUserStatus` | Змінює статус облікового запису (`active`, `banned`, `deactivated`). |
| `UpdateUserRole` | Змінює роль користувача (`user`, `admin`). |
| `DeleteUserById` | Видаляє користувача за UUID і повертає його ідентифікатор. |
| `SelectUserById` | Застарілий запит `SELECT *`: фільтрує за колонкою `"id"` замість `"user_id"`. |
| `GetAvatarIdByUserId` | Повертає `avatar_id` користувача. |
| `UpdateUserAvatarReturningOld` | Блокує рядок через `FOR UPDATE`, оновлює `avatar_id` і повертає попередній `old_avatar_id` для прибирання в S3. |

## Лінки користувача - `server/db/queries/user_links.sql`

Аналітичних запитів у файлі немає - містить лише CRUD-операції для зовнішніх посилань профілю.

| Запит | Призначення |
|---|---|
| `CreateUserLink` | Додає зовнішнє посилання користувача та повертає створений рядок. |
| `ListUserLinksByUserId` | Повертає всі посилання користувача, відсортовані за `user_link_id ASC`. |
| `UpdateUserLink` | Оновлює URL посилання в межах власника (`user_link_id` + `user_id`). |
| `DeleteUserLink` | Видаляє посилання в межах власника й повертає `user_link_id`. |

## Коментарі - `server/db/queries/comments.sql`

#### Запит 3: Курсорна сторінка коментарів до аніме з даними автора

**Назва sqlc-запиту:** `GetCommentsByAnimeId`

**Бізнес-питання:** як отримати пагіновано порцію коментарів до аніме з профілем автора без `OFFSET`?

```sql
SELECT 
    c.comment_id,
    c.content,
    c.created_at,
    c.is_edited,
    u.user_id,
    u.nickname,
    u.avatar_id
FROM public.comments c
INNER JOIN public.users u ON 
    u.user_id = c.author_id
WHERE 
    c.anime_id = @anime_id::uuid
    AND (
        @last_loaded_id::bigint <= 0 
        OR c.comment_id < @last_loaded_id::bigint
    )
ORDER BY c.comment_id DESC
LIMIT @max_count::int;
```

- `last_loaded_id <= 0` відкриває першу сторінку; додатний курсор відсікає вже завантажені коментарі умовою `comment_id < @last_loaded_id`.
- `INNER JOIN` підтягує `nickname` і `avatar_id` автора без окремого запиту.
- Умова фільтрації та `ORDER BY c.comment_id DESC` лягають на індекс `idx_comments_anime_created(anime_id, comment_id DESC)`.

### Інші запити `comments.sql`

| Запит | Призначення |
|---|---|
| `CreateComment` | Вставляє коментар у CTE і повертає його разом із `user_id`, `nickname` та `avatar_id` автора. |
| `UpdateComment` | Оновлює текст коментаря власника в межах аніме, виставляє `is_edited = TRUE` і повертає рядок з автором. |
| `DeleteComment` | Видаляє коментар за `comment_id` і `anime_id`, якщо користувач є автором або має прапорець `is_privileged`. |

### Марія Синевич

#### Запит 1: Кількість доступних аніме за статусами

**Назва sqlc-запиту:** `CountAnimesByStatus`

**Бізнес-питання:** скільки доступних аніме має кожен заданий статус?

```sql
SELECT
    a.anime_status,
    COUNT(*)::int AS total
FROM public.animes a
WHERE a.available = TRUE
  AND a.anime_status IS NOT NULL
GROUP BY a.anime_status
ORDER BY total DESC;
```

Рахує доступні аніме з непорожнім статусом, групує за статусом і сортує групи за кількістю у спадному порядку.

#### Запит 2: Статистика каталогу за студіями

**Назва sqlc-запиту:** `GetStudioStats`

**Бізнес-питання:** скільки тайтлів і епізодів пов'язано з кожною студією та яка середня тривалість епізоду?

```sql
SELECT
    a.production_studio AS studio,
    COUNT(*)::int AS titles_count,
    COALESCE(SUM(a.episodes_count), 0)::int AS total_episodes,
    ROUND(AVG(NULLIF(a.avg_episode_duration, 0))::numeric, 1)::float8 AS avg_episode_duration
FROM public.animes a
WHERE a.production_studio <> ''
GROUP BY a.production_studio
ORDER BY total_episodes DESC, a.production_studio;
```

Порожні назви студій виключено. Запит рахує кількість тайтлів, суму епізодів і середню тривалість епізоду; `NULLIF` відкидає нульові тривалості від середнього, а `COALESCE` задає нульове значення для NULL-суми.

#### Запит 3: Статистика каталогу за форматами

**Назва sqlc-запиту:** `GetFormatStats`

**Бізнес-питання:** скільки тайтлів кожного формату є в каталозі та якими є мінімальна, максимальна й середня кількості епізодів?

```sql
SELECT
    a.anime_format,
    COUNT(*)::int AS titles_count,
    ROUND(AVG(a.episodes_count)::numeric, 1)::float8 AS avg_episodes,
    MAX(a.episodes_count)::int AS max_episodes,
    MIN(a.episodes_count)::int AS min_episodes
FROM public.animes a
GROUP BY a.anime_format
ORDER BY titles_count DESC;
```

Групує каталог за форматом і рахує кількість тайтлів та агрегати кількості епізодів. Запит не фільтрує записи за доступністю.

#### Запит 4: Студії вище загального середнього за кількістю епізодів

**Назва sqlc-запиту:** `GetStudiosAboveAverageEpisodes`

**Бізнес-питання:** у яких студій середня кількість епізодів на тайтл більша за середню кількість епізодів у каталозі?

```sql
SELECT
    a.production_studio AS studio,
    ROUND(AVG(a.episodes_count)::numeric, 1)::float8 AS avg_episodes
FROM public.animes a
WHERE a.production_studio <> ''
GROUP BY a.production_studio
HAVING AVG(a.episodes_count) > (
    SELECT AVG(episodes_count)
    FROM public.animes
    WHERE episodes_count > 0
)
ORDER BY avg_episodes DESC;
```

Зовнішній запит рахує середнє для кожної студії, а підзапит — загальне середнє для тайтлів із ненульовою кількістю епізодів. `HAVING` залишає студії, середній показник яких строго перевищує базовий.

### Складні запити каталогу

#### Запит 5: Фільтрований каталог із жанрами, сортуванням і пагінацією

**Назва sqlc-запиту:** `ListAnimes`

**Бізнес-питання:** як отримати сторінку каталогу з необов'язковими фільтрами за жанром, статусом, форматом, роком і доступністю та повернути жанри кожного тайтлу?

```sql
SELECT
    a.anime_id,
    a.slug,
    a.title_ua,
    a.title_en,
    a.title_original,
    a.anime_description,
    a.cover_id,
    a.production_studio,
    a.mal_id,
    a.anilist_id,
    a.hikka_id,
    a.imdb_id,
    a.year_released,
    a.avg_episode_duration,
    a.episodes_count,
    a.age_restriction,
    a.anime_status,
    a.anime_format,
    a.available,
    ARRAY(
        SELECT g.genre_type
        FROM public.genres g
        WHERE g.anime_id = a.anime_id
        ORDER BY g.genre_type
    )::text[] AS genres
FROM public.animes a
WHERE
    (sqlc.narg('genre')::genre_type_enum IS NULL OR EXISTS (
        SELECT 1
        FROM public.genres fg
        WHERE fg.anime_id = a.anime_id
          AND fg.genre_type = sqlc.narg('genre')::genre_type_enum
    ))
    AND (sqlc.narg('status')::anime_status_enum IS NULL OR a.anime_status = sqlc.narg('status')::anime_status_enum)
    AND (sqlc.narg('format')::anime_format_enum IS NULL OR a.anime_format = sqlc.narg('format')::anime_format_enum)
    AND (sqlc.narg('year')::smallint IS NULL OR a.year_released = sqlc.narg('year')::smallint)
    AND (sqlc.narg('available')::boolean IS NULL OR a.available = sqlc.narg('available')::boolean)
ORDER BY
    CASE WHEN @sort::text = 'oldest' THEN a.anime_id END ASC,
    CASE WHEN @sort::text = 'title' THEN lower(a.title_ua) END ASC,
    CASE WHEN @sort::text = 'year_desc' THEN a.year_released END DESC NULLS LAST,
    CASE WHEN @sort::text = 'year_asc' THEN a.year_released END ASC NULLS LAST,
    a.anime_id DESC
LIMIT sqlc.arg('limit')::int OFFSET sqlc.arg('offset')::int;
```

- Корельований підзапит повертає відсортований масив жанрів для кожного тайтлу.
- `EXISTS` фільтрує за жанром, не множачи рядки результату; NULL-параметр вимикає відповідний фільтр.
- `CASE` перемикає сортування, а `anime_id DESC` забезпечує додатковий стабільний порядок.
- `LIMIT` і `OFFSET` реалізують пагінацію.
- `CountAnimes` нижче повторює фільтри, щоб обчислити кількість результатів для сторінок.

#### Запит 6: Підрахунок результатів каталогу з тими самими фільтрами

**Назва sqlc-запиту:** `CountAnimes`

```sql
SELECT COUNT(*)::int AS total
FROM public.animes a
WHERE
    (sqlc.narg('genre')::genre_type_enum IS NULL OR EXISTS (
        SELECT 1
        FROM public.genres fg
        WHERE fg.anime_id = a.anime_id
          AND fg.genre_type = sqlc.narg('genre')::genre_type_enum
    ))
    AND (sqlc.narg('status')::anime_status_enum IS NULL OR a.anime_status = sqlc.narg('status')::anime_status_enum)
    AND (sqlc.narg('format')::anime_format_enum IS NULL OR a.anime_format = sqlc.narg('format')::anime_format_enum)
    AND (sqlc.narg('year')::smallint IS NULL OR a.year_released = sqlc.narg('year')::smallint)
    AND (sqlc.narg('available')::boolean IS NULL OR a.available = sqlc.narg('available')::boolean);
```

Підрахунок має збігатися з умовами `ListAnimes`; він не містить сортування чи обмежень сторінки, щоб повертати загальну кількість збігів.

#### Робота з жанрами

**`CreateAnimeGenres`** додає набір жанрів для одного аніме через `unnest(@genres::genre_type_enum[])`; `ON CONFLICT DO NOTHING` і складений ключ `(anime_id, genre_type)` запобігають дублюванню зв'язків.

**`DeleteAnimeGenres`** видаляє всі рядки з `public.genres` для заданого `anime_id`.

**`GetAnimeById`** і **`GetAnimeBySlug`** повертають дані тайтлу та формують відсортований масив його жанрів, відповідно шукаючи за UUID або slug.

### Інші запити `animes.sql`

| Запит | Призначення |
|---|---|
| `CreateAnime` | Створює тайтл каталогу та повертає створений рядок. |
| `GetAnimesByIds` | Повертає тайтли, чиї UUID входять до переданого масиву. |
| `GetOngoingAnimes` | Вибирає аніме зі статусом `ongoing`, упорядковані за кількістю епізодів. |
| `GetAvailableAnimesByCurrentYear` | Вибирає доступні тайтли, рік релізу яких збігається з поточним роком. |
| `UpdateAnimeById` | Оновлює поля аніме; `null_fields` дозволяє явно очистити підтримувані nullable-поля, не змінюючи інші поля, які не передано. |
| `UpdateAnimeStatusById` | Оновлює статус аніме за UUID. |
| `UpdateAnimeAvailableById` | Змінює прапорець доступності аніме. |
| `IncrementAnimeEpisodesById` | Оновлює кількість епізодів через `GREATEST`, не зменшуючи поточне значення. |

## Персональні списки перегляду — `server/db/queries/anime_list_units.sql`

### Запит 7: Список користувача з фільтром, сортуванням і пагінацією

**Назва sqlc-запиту:** `ListListUnits`

```sql
SELECT
    lu.anime_id,
    a.slug,
    a.title_ua,
    a.title_en,
    a.cover_id,
    lu.watched_episodes,
    lu.repeat_times,
    lu.started_watching,
    lu.list_unit_status,
    lu.grade
FROM public.anime_list_units lu
JOIN public.animes a ON a.anime_id = lu.anime_id
WHERE lu.user_id = sqlc.arg(user_id)::uuid
  AND (sqlc.narg(status)::anime_list_unit_status_enum IS NULL OR lu.list_unit_status = sqlc.narg(status)::anime_list_unit_status_enum)
ORDER BY
    CASE WHEN sqlc.arg(sort)::text = 'grade' THEN lu.grade END DESC NULLS LAST,
    CASE WHEN sqlc.arg(sort)::text = 'startedWatching' THEN lu.started_watching END DESC,
    a.title_ua ASC
LIMIT sqlc.arg('limit')::int OFFSET sqlc.arg('offset')::int;
```

З'єднує рядки списку з каталогом, щоб разом із прогресом перегляду повернути дані аніме. Статус фільтрується, якщо заданий; `sort` вибирає сортування за оцінкою або датою початку, після чого застосовуються назва та параметри сторінки.

### Запит 8: Кількість записів списку за користувачем і статусом

**Назва sqlc-запиту:** `CountListUnits`

```sql
SELECT COUNT(*)::int AS total
FROM public.anime_list_units lu
WHERE lu.user_id = sqlc.arg(user_id)::uuid
  AND (sqlc.narg(status)::anime_list_unit_status_enum IS NULL OR lu.list_unit_status = sqlc.narg(status)::anime_list_unit_status_enum);
```

Повертає загальну кількість рядків для пагінації `ListListUnits`. NULL у параметрі статусу означає, що рахуються всі статуси.

### Інші запити `anime_list_units.sql`

| Запит | Призначення |
|---|---|
| `CreateListUnit` | Створює запис аніме у списку користувача з прогресом, статусом, датою початку й оцінкою. |
| `GetListUnit` | Знаходить один запис за складеним ключем `user_id` + `anime_id`. |
| `UpdateListUnit` | Оновлює прогрес і статус; `null_fields` дає змогу явно очистити оцінку, тоді як відсутній nullable-параметр її зберігає. |
| `DeleteListUnit` | Видаляє запис за користувачем та аніме й повертає видалений рядок. |

## Розклад майбутніх епізодів — `server/db/queries/schedule.sql`


### Запит 9: Епізоди за часовим діапазоном з даними аніме й жанрами

**Назва sqlc-запиту:** `GetUpcomingEpisodesByDate`

```sql
SELECT
    ue.upcoming_episode_id,
    ue.episode_name,
    ue.episode_date,
    a.anime_id,
    a.slug,
    a.title_ua,
    a.title_en,
    a.title_original,
    a.cover_id,
    a.production_studio,
    a.mal_id,
    a.anilist_id,
    a.hikka_id,
    a.imdb_id,
    a.year_released,
    a.avg_episode_duration,
    a.episodes_count,
    a.age_restriction,
    a.anime_status,
    a.anime_format,
    ARRAY(
        SELECT g.genre_type
        FROM public.genres g
        WHERE g.anime_id = a.anime_id
        ORDER BY g.genre_type
    )::text[] AS genres
FROM public.upcoming_episodes ue
INNER JOIN public.animes a ON a.anime_id = ue.anime_id
WHERE ue.episode_date >= @from_date::timestamptz
  AND ue.episode_date < @to_date::timestamptz
ORDER BY ue.episode_date ASC, ue.upcoming_episode_id ASC;
```

Напіввідкритий часовий інтервал включає `from_date` та виключає `to_date`, щоб суміжні вікна не дублювали епізоди на межі. JOIN додає метадані аніме, корельований підзапит збирає жанри, а другорядне сортування за UUID стабілізує порядок епізодів з однаковою датою.


### Ілля Дяденчук

#### Запит 1: Стан черги вихідних HTTP-запитів (outbox health)

**Назва sqlc-запиту:** `CheckOutboxHealth`

Бізнес-питання:
Скільки завдань зараз у черзі доставки, яка їх частина вже перезапускалася і наскільки великою є кількість повторних спроб?

SQL-запит:
```sql
SELECT
  count(*) AS queued_tasks,
  count(*) FILTER (WHERE attempts > 0) AS restarted_tasks,
  coalesce(round(avg(attempts), 2), 0) AS average_attempts,
  coalesce(max(attempts), 0) AS max_attempts
FROM outbox.http_outbox;
```

Пояснення:
- Агрегатні функції `COUNT`, `AVG`, `MAX` по всій таблиці `outbox.http_outbox`
- `COUNT(*) FILTER (WHERE attempts > 0)` рахує лише завдання, які вже перезапускалися, без підзапиту
- `COALESCE` повертає 0 замість `NULL` на порожній черзі, тож клієнт не падає
- Запит повертає один рядок (`:one`) і є «пульсом» черги: за ним видно, чи накопичуються проблемні завдання
- Звичайний `SELECT` не блокується воркером (`FOR UPDATE SKIP LOCKED`) і бачить останній закомічений стан
- Інтерфейс: CLI-команда `cli outbox health`

Приклад виводу:
| queued_tasks | restarted_tasks | average_attempts | max_attempts |
|--------------|-----------------|------------------|--------------|
| 128 | 17 | 0.42 | 9 |

---

#### Запит 2: Рейтинг застряглих груп outbox

**Назва sqlc-запиту:** `GetOutboxStuckedGroups`

Бізнес-питання:
Які групи завдань найчастіше повторюють спроби доставки і яку частку всіх повторних спроб вони дають?

SQL-запит:
```sql
SELECT
  outbox_group,
  rank() OVER (ORDER BY sum(attempts) DESC) AS stuck_rank,
  sum(attempts) AS retries,
  count(*) AS tasks,
  round(sum(attempts) * 100.0 / sum(sum(attempts)) OVER (), 1) AS shared_part
FROM outbox.http_outbox
WHERE outbox_group IS NOT NULL
GROUP BY outbox_group
HAVING sum(attempts) > 0
ORDER BY stuck_rank
LIMIT sqlc.arg('limit')::int;
```

Пояснення:
- Фільтрація `WHERE outbox_group IS NOT NULL` залишає лише згруповані завдання, для яких діє правило «диспетчеризується тільки перше в групі»
- Групування за `outbox_group`, агрегати `SUM(attempts)` і `COUNT(*)` дають кількість повторних спроб і завдань на групу
- `HAVING sum(attempts) > 0` відсіює здорові групи, де жодної повторної спроби не було
- Віконна функція `RANK() OVER (ORDER BY sum(attempts) DESC)` ранжує групи за кількістю повторних спроб
- `SUM(SUM(attempts)) OVER ()` рахує загальну суму по всіх групах, звідки береться частка групи (`shared_part`) у відсотках. Ділення на нуль неможливе, бо `HAVING` залишає лише групи з ненульовою сумою
- Сортування за рангом і параметр `limit` для CLI (`--limit`)
- Інтерфейс: CLI-команда `cli outbox stuck-groups --limit 10`

Приклад виводу:
| outbox_group | stuck_rank | retries | tasks | shared_part |
|--------------|------------|---------|-------|-------------|
| anime:3f2a9c | 1 | 46 | 12 | 52.3 |
| anime:81bd07 | 2 | 25 | 3 | 28.4 |
| anime:c4e1d5 | 3 | 11 | 7 | 12.5 |
| anime:9a07be | 3 | 6 | 2 | 6.8 |
