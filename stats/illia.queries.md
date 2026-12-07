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
