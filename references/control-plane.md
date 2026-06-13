# Control Plane — Управление роем

## Принцип (из документов)

> "Roles enforced in control plane, not prompts."

> "Cancellation too weak — need steer, interrupt, kill, cascade."

Control plane — это место, где оркестратор имеет права, которых нет у leaf-агентов.
Эти права **enforced на уровне tools**, не в промптах.

## Команды (Telegram интерфейс)

### `/tera status` — состояние роя

```
🐝 Tera Swarm Status
━━━━━━━━━━━━━━━━━━━━━
Scout:     3 running, 0 pending
Research:  1 running, 2 pending
Fulfill:   0 running, 0 pending
Delivery:  0 running, 0 pending
Orphaned:  1 (aa-bb-cc)
Dispatcher: ✅ alive (last: 2s ago)
Sweeper:    ✅ alive (last: 3min ago)
```

### `/tera kill <run_id>` — убить run

- Статус → `killed`
- Если есть cron_job_id → `cronjob remove`
- Event: `killed`
- Для дочерних: cascade kill

### `/tera steer <run_id> <priority>` — изменить приоритет

- priority: high (1), normal (0), low (-1)
- Event: `priority_changed`

### `/tera gate` — открыть human gate

Показывает очередь решений, ожидающих approval.

### `/tera spawn <lane> <goal>` — вручную создать run

- Пример: `/tera spawn research "Проанализируй цену BR-M12-44-K47 на ankron.by"`

### `/tera sweep` — принудительный запуск sweeper

## Реализация через Hermes

Команды обрабатываются как Telegram-сообщения → Hermes Gateway → agent.
Agent имеет доступ к `tera-harness` skill и registry.db.

### privilege enforcement

```python
# В Hermes toolsets:
# - orchestrator_tools: содержит доступ к registry write
# - leaf_tools: ТОЛЬКО read-only к registry
```

Leaf-агенты могут:
- Читать registry (свой run)
- Писать events о себе

Leaf-агенты НЕ могут:
- Спавнить другие runs
- Менять чужие runs
- Менять приоритеты
- Kill'ить

Это enforced через toolsets Hermes, не через промпты.

## Cascade Kill

Когда оркестратор kill'ит run, все дочерние runs тоже kill'ятся:

```sql
-- Рекурсивно найти всех потомков
WITH RECURSIVE descendants AS (
    SELECT run_id FROM runs WHERE run_id = ?
    UNION ALL
    SELECT r.run_id FROM runs r
    JOIN descendants d ON r.parent_id = d.run_id
)
UPDATE runs SET status='killed', updated_at=datetime('now')
WHERE run_id IN (SELECT run_id FROM descendants);
```

## События Control Plane

| Событие | Откуда | Куда | Действие |
|---------|--------|------|----------|
| run.spawned | Registry | Dispatcher | Взять в работу |
| run.completed | Registry | Dispatcher | Зародить следующий шаг |
| run.failed | Registry | Sweeper | Retry или orphan |
| run.orphaned | Sweeper | Telegram | Alert пользователю |
| run.killed | Telegram→Agent | Registry→Cascade | Kill всех потомков |
| gate.decision | Telegram→Agent | Registry | Спавнить fulfill или shelve |
