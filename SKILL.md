---
name: tera-harness
description: >
  Autonomous agent swarm management system for commercial intelligence.
  Implements swarm management on top of Hermes Agent: registry, lanes, sweeper,
  human gate. Based on Agent Harness 1.0 architecture (Arize/Alyx) and
  extended to Swarm Management.
category: tera-harness
trigger:
  - start harness
  - show swarm status
  - configure lanes
  - start sweeper
  - create pipeline
  - tera-harness
version: 1.0.0
author: bytheby72
metadata:
  hermes:
    tags: [swarm, orchestration, autonomous-agents, business-intelligence]
    layer: 2
    depends_on:
      - hermes-agent
    industry-os: true
---

# Tera Harness — Swarm Management Layer

## Контекст

Tera Harness — это слой над Hermes Agent, добавляющий управление роем автономных агентов.
Создан на основе анализа 6 архитектурных документов Arize/Alyx и практик Hermes Agent.

**Hermes даёт нам:** Outer Loop, Context Compression, Skills/Tools, SubAgents,
Session Persistence, System Prompt, Lifecycle Hooks, Cron.

**Мы добавляем:** Run Registry, Lane System, Completion Routing, Control Plane,
Recovery Sweeper, Human Gate.

## Принципы (из документов)

1. Completion is a routing problem, not a return value
2. State outlives the run
3. Queues matter more than prompts
4. Roles enforced in control plane, not prompts
5. The sweeper makes the system real

## Компоненты

### 1. Run Registry (references/registry.md)

SQLite таблица в `/root/.hermes/data/tera/registry.db`.

Полная схема — в `references/registry.md`. Ключевые колонки:
- `runs`: run_id, lane, parent_id, controller, status, **goal** (NOT NULL), context, toolsets, max_retries, retry_count, priority, result, error, cron_job_id, **created_at**, **updated_at**, completed_at
- `events`: event_id, run_id, **event_type**, payload, timestamp

Каждый run имеет:
- UUID v4 как run_id
- lane: scout | research | fulfill | delivery
- status: pending | running | completed | failed | orphaned | killed
- controller: agent_id владельца (для steer/kill)

### 2. Lane System (references/lanes.md)

4 изолированные очереди:

| Lane | Роль | Workers | Toolsets |
|------|------|---------|----------|
| scout | Мониторинг источников | cron-агенты | web, terminal, file |
| research | Глубокий анализ | delegate_task | web, terminal, file, search |
| fulfill | Исполнение решений | delegate_task | terminal, file, skills |
| delivery | Доставка результатов | cron | telegram, file |

### 3. Completion Routing

Agents НЕ возвращают результат родителю. Они пишут event в registry.
Dispatcher (cron 30s) читает events и роутит:

```
scout event → intake → scoring → research spawn
research event → aggregation → human gate queue
human gate decision → fulfill spawn или shelve
fulfill event → delivery spawn
```

### 4. Control Plane (references/control-plane.md)

Команды через Telegram:
- `/tera status` — состояние всех runs
- `/tera kill <run_id>` — убить run
- `/tera steer <run_id> <priority>` — изменить приоритет
- `/tera gate` — открыть human gate (очередь решений)

### 5. Recovery Sweeper (references/sweeper.md)

Cron job каждые 5 минут:
1. SELECT * FROM runs WHERE status='running' AND updated_at < NOW() - 30m
2. Для каждого: попытка перезапуска (max 3)
3. После 3 попыток: status='orphaned', alert в Telegram
4. SELECT * FROM runs WHERE status='pending' AND created_at < NOW() - 1h
5. Для каждого: alert о забытых задачах

### 7. OMP Bridge (references/omp-bridge.md)

Bridge между registry и oh-my-pi (omp) — omp как worker в fulfill lane.

Функции в `tera_registry.py`:
- `omp_spawn(goal, model)` — создаёт run в `fulfill` lane, `controller="omp"`
- `omp_fulfill(run_id)` — выполняет omp с goal из run, парсит JSON-вывод, пишет `complete()`/`fail()`
- `omp_batch_fulfill(lane, limit)` — пачкой обрабатывает pending runs в lane

CLI: `python3 tera_registry.py omp-spawn "задача"` / `omp-fulfill <run_id>` / `omp-batch <limit>`

Настройки: `OMP_BIN = os.path.expanduser("~/.local/bin/omp")` с fallback на `which omp`, `OMP_DEFAULT_MODEL = "deepseek-v4-flash"`.

Подробный API и примеры — в `references/omp-bridge.md`.

### 8. Hashline — цепочка хешей событий

Каждый event в registry получает `hashline` — хеш-подпись, связывающую его с предыдущим событием в цепочке:

```
prev_hashline = последний hashline в цепочке (или run_id для первого события)
hashline = SHA256(prev_hashline | run_id | event_type | payload_json | timestamp)[:16]
```

Функции:
- `emit()` — авто-вычисляет hashline при записи события
- `verify_chain(run_id)` — проверяет целостность цепочки (каждый hashline = SHA256 от предыдущего + данных события)

CLI: `python3 tera_registry.py verify <run_id>` → `Chain valid: True`

### 9. Stream Rules — контекстные правила по триггерам

Реестр правил, срабатывающих при определённых событиях:

```python
def register_rule(name, trigger, condition_fn, action)
def check_rules(run_id, last_event_type) -> (verdict, triggered_rules)
```

Встроенные правила:
- `consecutive_errors` — 3 ошибки подряд → auto_fail
- `empty_scrape` — пустой скрап → mark_low_quality

CLI: `python3 tera_registry.py check-rules <run_id>`

### 10. Human Gate

Единственная точка участия человека.
Формат сообщения в Telegram:

```
⚡️ Решение требуется
Продукт: BR-M12-44-K47
Событие: цена -12% от рынка
Score: 0.87/1.0
Research: цена коррелирует с падением EUR, объём стабилен
Предложено: alert_price_drop

[Approve] [Shelve] [Modify]
```

## Файлы

- `SOUL.md` — идентичность harness
- `references/registry.md` — схема registry + SQL
- `references/lanes.md` — проектирование lanes
- `references/sweeper.md` — recovery sweeper
- `references/control-plane.md` — команды управления
- `references/pipeline-price-monitor.md` — пример пайплайна для ценового мониторинга
- `references/avs-parser-pattern.md` — техника парсинга AVS.by (название и цена на одной строке)
- `references/omp-bridge.md` — API bridge между registry и oh-my-pi (omp_spawn, omp_fulfill, omp_batch)

## Pitfalls

### AVS.by: название и цена на одной строке

Парсинг AVS.by snapshot: название товара и цена рендерятся на **одной строке** (например «KARAT Авт.выкл. ВА47-29 1P C 16А IEK — 8.44 руб»). Не искать название на строку выше — цена на той же строке. См. `references/avs-parser-pattern.md` для полного рецепта и кода.

### Mock-source как regression test

После PATCH-002: `mock_20260602_180000.json` — минимальный fixture для проверки пайплайна (scout → registry → dispatcher). Не удалять, запускать при каждом изменении dispatcher/scout кода.

### Runtime proof: end-to-end цикл

Для проверки что harness работает: (1) положить scrape JSON в `data/tera/scrapes/`, (2) дождаться dispatcher (cron `*/2 * * * *`), (3) проверить `registry.db` — должны быть runs в `completed` с events. Dispatcher не исполняет агентов, только роутит events и создаёт runs.

### `$HOME` не раскрывается в Python

В Python `os.path.expanduser("$HOME/.local/bin/omp")` **не работает** — `$HOME` остаётся литералом.
Использовать `os.path.expanduser("~/.local/bin/omp")` или `shutil.which("omp")` как fallback.

### `init_db()` обязан совпадать с фактической схемой БД

При любом изменении схемы БД (ALTER TABLE) сначала обновить `init_db()` в `tera_registry.py`, потом мигрировать БД, потом код.
Расхождение ломает INSERT и SELECT. Порядок: **registry.md → init_db() → миграция → код скриптов**.

### Колонки БД: `_at` — обязательно

Фактическая схема (`registry.md` — канон) использует `created_at`/`updated_at`/`event_type`.
Код скриптов (`tera_registry.py`, `tera_sweeper.py`) должен строго соответствовать.
При любом изменении схемы: сначала `registry.md`, потом миграция БД, потом код.

### `goal` — NOT NULL

Колонка `goal` в таблице `runs` имеет constraint `NOT NULL`.
Любой `INSERT` без `goal` упадёт с `IntegrityError`.
`spawn_run()` обязан принимать и передавать `goal`.

### Dispatcher не запускает агентов автоматически

`tera-dispatcher` только создаёт run в БД и роутит events.
Сами агенты запускаются через cron или вручную.
Не жди что dispatcher сам выполнит работу — он оркестратор, не исполнитель.
