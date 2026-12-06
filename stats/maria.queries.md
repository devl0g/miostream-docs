### Аналітичні запити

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