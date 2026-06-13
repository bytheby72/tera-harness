# Sweeper — Recovery Agent

## Принцип (из документов)

> "The sweeper is not glamorous. It makes the system real."

Без sweeper любой swarm деградирует: stuck runs копятся, ресурсы утекают,
пользователь не получает результаты.

## Реализация

Cron job в Hermes, запускается каждые 5 минут.

### Шаг 1: найти stuck runs

Runs, которые висят в `running` дольше 30 минут (timeout для fulfill lane):

```sql
SELECT run_id, lane, controller, goal, retry_count, max_retries,
       CAST((julianday('now') - julianday(updated_at)) * 1440 AS INTEGER) AS minutes_stuck
FROM runs
WHERE status = 'running'
  AND updated_at < datetime('now', '-30 minutes');
```

### Шаг 2: решить судьбу каждого

```
Если retry_count < max_retries:
    → status='pending' (вернуть в очередь на перезапуск)
    → retry_count += 1
    → event: 'retry_scheduled'
    → логировать

Если retry_count >= max_retries:
    → status='orphaned'
    → event: 'orphaned', payload = {reason: 'max_retries_exceeded', minutes_stuck: N}
    → ALERT пользователю через Telegram
```

### Шаг 3: найти забытые pending

Runs, которые в `pending` дольше 1 часа (dispatcher не подобрал):

```sql
SELECT run_id, lane, controller, goal,
       CAST((julianday('now') - julianday(created_at)) * 1440 AS INTEGER) AS minutes_pending
FROM runs
WHERE status = 'pending'
  AND created_at < datetime('now', '-1 hour');
```

Действие:
→ ALERT пользователю: «В очереди забытые задачи»
→ Не меняем статус — возможно, dispatcher упал

### Шаг 4: отправить сводку

После каждого цикла sweeper отправляет сводку (только если есть изменения):

```
🧹 Sweeper report
Stuck runs recovered: 2
Orphaned runs: 1
Forgotten pending: 0
Total active runs: 5
```

## Cron job конфигурация

```yaml
# В Hermes cron
sweeper:
  schedule: "*/5 * * * *"
  skills: [tera-harness]
  prompt: |
    Выполни sweeper cycle:
    1. Найди stuck runs (running > 30 min)
    2. Retry если retry_count < max_retries
    3. Orphan если retries исчерпаны
    4. Найди forgotten pending (> 1 hour)
    5. Отправь сводку ТОЛЬКО если были изменения
    База: /root/.hermes/data/tera/registry.db
```

## Python sweeper script

```python
#!/usr/bin/env python3
"""Tera Harness Sweeper — recovery agent."""
import sqlite3
import json
from datetime import datetime, timedelta

DB = '/root/.hermes/data/tera/registry.db'
STUCK_TIMEOUT_MIN = 30
FORGOTTEN_TIMEOUT_MIN = 60

def sweep():
    db = sqlite3.connect(DB)
    db.row_factory = sqlite3.Row

    # 1. Stuck runs
    stuck = db.execute('''SELECT run_id, lane, retry_count, max_retries
        FROM runs WHERE status='running'
        AND updated_at < datetime('now', ?)''',
        (f'-{STUCK_TIMEOUT_MIN} minutes',)).fetchall()

    recovered = 0
    orphaned = 0

    for r in stuck:
        if r['retry_count'] < r['max_retries']:
            db.execute('''UPDATE runs SET status='pending', retry_count=retry_count+1,
                updated_at=datetime('now') WHERE run_id=?''', (r['run_id'],))
            db.execute('''INSERT INTO events (run_id, event_type, payload)
                VALUES (?, 'retry_scheduled', ?)''',
                (r['run_id'], json.dumps({'retry': r['retry_count']+1})))
            recovered += 1
        else:
            db.execute('''UPDATE runs SET status='orphaned', updated_at=datetime('now')
                WHERE run_id=?''', (r['run_id'],))
            db.execute('''INSERT INTO events (run_id, event_type, payload)
                VALUES (?, 'orphaned', ?)''',
                (r['run_id'], json.dumps({'reason': 'max_retries_exceeded'})))
            orphaned += 1

    # 2. Forgotten pending
    forgotten = db.execute('''SELECT run_id FROM runs WHERE status='pending'
        AND created_at < datetime('now', ?)''',
        (f'-{FORGOTTEN_TIMEOUT_MIN} minutes',)).fetchall()

    db.commit()
    db.close()

    # 3. Report
    if recovered or orphaned or forgotten:
        print(f"🧹 Sweeper: recovered={recovered} orphaned={orphaned} forgotten={len(forgotten)}")
    return recovered, orphaned, len(forgotten)

if __name__ == '__main__':
    recovered, orphaned, forgotten = sweep()
```
