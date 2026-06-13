# Run Registry — SQLite Schema

## База данных

Файл: `/root/.hermes/data/tera/registry.db`

SQLite с WAL-режимом для concurrent read/write из разных cron-агентов.

## Схема

```sql
PRAGMA journal_mode=WAL;

CREATE TABLE IF NOT EXISTS runs (
    run_id TEXT PRIMARY KEY,          -- UUID v4
    lane TEXT NOT NULL,                -- scout|research|fulfill|delivery
    parent_id TEXT,                    -- кто spawn'ил (NULL для root)
    controller TEXT NOT NULL,          -- agent_id владельца
    status TEXT NOT NULL DEFAULT 'pending',  -- pending|running|completed|failed|orphaned|killed
    goal TEXT NOT NULL,                -- что должен сделать агент
    context TEXT,                      -- контекст для агента
    toolsets TEXT,                     -- comma-separated
    max_retries INTEGER DEFAULT 3,     -- для sweeper
    retry_count INTEGER DEFAULT 0,     -- текущее количество ретраев
    priority INTEGER DEFAULT 0,        -- 0=normal, 1=high, -1=low
    result TEXT,                       -- JSON с результатом
    error TEXT,                        -- последняя ошибка
    cron_job_id TEXT,                  -- ID cron-задачи Hermes
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    updated_at TEXT NOT NULL DEFAULT (datetime('now')),
    completed_at TEXT
);

CREATE TABLE IF NOT EXISTS events (
    event_id INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id TEXT NOT NULL,
    event_type TEXT NOT NULL,          -- spawned|started|progress|completed|failed|killed|orphaned
    payload TEXT,                      -- JSON
    timestamp TEXT NOT NULL DEFAULT (datetime('now')),
    FOREIGN KEY (run_id) REFERENCES runs(run_id)
);

CREATE INDEX IF NOT EXISTS idx_runs_status ON runs(status);
CREATE INDEX IF NOT EXISTS idx_runs_lane ON runs(lane);
CREATE INDEX IF NOT EXISTS idx_runs_parent ON runs(parent_id);
CREATE INDEX IF NOT EXISTS idx_runs_updated ON runs(updated_at);
CREATE INDEX IF NOT EXISTS idx_events_run ON events(run_id);
CREATE INDEX IF NOT EXISTS idx_events_type ON events(event_type);
```

## Атомарные операции

### Spawn нового run
```sql
INSERT INTO runs (run_id, lane, parent_id, controller, goal, context, toolsets, priority)
VALUES (?, ?, ?, ?, ?, ?, ?, ?);

INSERT INTO events (run_id, event_type, payload)
VALUES (?, 'spawned', ?);
```

### Claim run (dispatcher берёт в работу)
```sql
UPDATE runs SET status='running', updated_at=datetime('now')
WHERE run_id=? AND status='pending';
```

### Complete run
```sql
UPDATE runs SET status='completed', result=?, updated_at=datetime('now'), completed_at=datetime('now')
WHERE run_id=?;

INSERT INTO events (run_id, event_type, payload)
VALUES (?, 'completed', ?);
```

### Fail run
```sql
UPDATE runs SET status='failed', error=?, retry_count=retry_count+1, updated_at=datetime('now')
WHERE run_id=?;

INSERT INTO events (run_id, event_type, payload)
VALUES (?, 'failed', ?);
```

### Sweeper query — найти stuck runs
```sql
SELECT run_id, lane, retry_count, max_retries, updated_at
FROM runs
WHERE status='running'
  AND updated_at < datetime('now', '-30 minutes');
```

### Sweeper query — найти забытые pending
```sql
SELECT run_id, lane, created_at
FROM runs
WHERE status='pending'
  AND created_at < datetime('now', '-1 hour');
```

## Python helper

```python
import sqlite3
import uuid
from datetime import datetime

DB_PATH = '/root/.hermes/data/tera/registry.db'

def get_db():
    conn = sqlite3.connect(DB_PATH)
    conn.execute('PRAGMA journal_mode=WAL')
    conn.row_factory = sqlite3.Row
    return conn

def spawn_run(lane, controller, goal, context=None, toolsets=None, parent_id=None, priority=0):
    run_id = str(uuid.uuid4())
    db = get_db()
    db.execute('''INSERT INTO runs (run_id, lane, parent_id, controller, goal, context, toolsets, priority)
                  VALUES (?, ?, ?, ?, ?, ?, ?, ?)''',
               (run_id, lane, parent_id, controller, goal, context, toolsets, priority))
    db.execute('INSERT INTO events (run_id, event_type, payload) VALUES (?, ?, ?)',
               (run_id, 'spawned', '{}'))
    db.commit()
    db.close()
    return run_id

def list_runs(status=None, lane=None):
    db = get_db()
    query = 'SELECT * FROM runs WHERE 1=1'
    params = []
    if status:
        query += ' AND status=?'
        params.append(status)
    if lane:
        query += ' AND lane=?'
        params.append(lane)
    query += ' ORDER BY priority DESC, created_at DESC LIMIT 20'
    rows = db.execute(query, params).fetchall()
    db.close()
    return [dict(r) for r in rows]
```
