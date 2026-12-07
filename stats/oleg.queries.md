### Аналітичні запити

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
