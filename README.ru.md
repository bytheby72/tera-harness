# 🔥 Tera Harness — Управление роем агентов для Hermes

> Автономная система управления роем агентов. Run Registry, Lane System, Completion Routing, Recovery Sweeper, Human Gate. Построено на Hermes Agent.

**Tera Harness** — слой Swarm Management в [Industry OS](https://github.com/bytheby72/industry-os) — операционной системе для автономной бизнес-аналитики.

## Архитектура

```
┌─────────────────────────────────────────────┐
│              Tera Harness                    │
│  ┌─────────┐  ┌──────────┐  ┌────────────┐  │
│  │Registry │  │  Lanes   │  │  Sweeper   │  │
│  │(SQLite) │  │(4 лейна) │  │(восст-ние) │  │
│  └────┬────┘  └────┬─────┘  └─────┬──────┘  │
│       │            │              │          │
│  ┌────┴────────────┴──────────────┴──────┐   │
│  │        Completion Routing             │   │
│  │    (шина событий + cron dispatcher)   │   │
│  └────────────────┬──────────────────────┘   │
│                   │                           │
│  ┌────────────────┴──────────────────────┐   │
│  │            Human Gate                  │   │
│  │      (approve / shelve / modify)       │   │
│  └───────────────────────────────────────┘   │
│                                               │
│  Основа: Hermes Agent                         │
│  (cron, delegate_task, skills, memory)        │
└─────────────────────────────────────────────┘
```

## Ключевые принципы

1. **Completion — это проблема роутинга, а не return value** — агенты пушат события в шину, никогда не возвращают результат родителю
2. **Состояние переживает запуск** — каждый запуск имеет durable UUID, восстанавливается после перезапуска
3. **Очереди важнее промптов** — координация это инфраструктура очередей, а не промпт-инжиниринг
4. **Роли enforced в control plane, не в промптах** — оркестратор может spawn, leaf не может (enforced на уровне tools)
5. **Sweeper делает систему настоящей** — без восстановления брошенных запусков рой деградирует

## Компоненты

| Компонент | Описание | Файл |
|-----------|----------|------|
| **Run Registry** | SQLite-база всех запусков агентов | `references/registry.md` |
| **Lane System** | 4 изолированные очереди: scout, research, fulfill, delivery | `references/lanes.md` |
| **Completion Routing** | Шина событий, маршрутизирующая результаты | Встроено в registry |
| **Control Plane** | Telegram-команды: status, kill, steer, gate | `references/control-plane.md` |
| **Recovery Sweeper** | Cron job восстановления stuck/orphaned runs | `references/sweeper.md` |
| **Human Gate** | Единственная точка участия человека | В SKILL.md |
| **OMP Bridge** | Мост к oh-my-pi как worker в fulfill lane | `references/omp-bridge.md` |
| **Hashline** | SHA256 цепочка хешей для integrity событий | `SKILL.md §8` |
| **Stream Rules** | Контекстные правила по триггерам | `SKILL.md §9` |

## Быстрый старт

```bash
# 1. Установить skill в Hermes
cp -r tera-harness ~/.hermes/skills/tera-harness

# 2. Проверить загрузку
hermes skill list | grep tera-harness

# 3. Инициализировать registry
python3 tera_registry.py init

# 4. Запустить первый scout
python3 tera_registry.py spawn "scrape AVS.by for BR-M12-44-K47" --lane scout

# 5. Запустить dispatcher (роутит события между лейнами)
hermes cron create "tera-dispatcher" "*/2 * * * *" \
  --prompt "Run tera-dispatcher: check registry for new events and route them" \
  --skill tera-harness

# 6. Запустить sweeper (восстанавливает orphaned runs)
hermes cron create "tera-sweeper" "*/5 * * * *" \
  --prompt "Run tera-sweeper: find and recover orphaned/stuck runs" \
  --skill tera-harness
```

## Восстановление

Если рой замолчал:

```bash
# Проверить здоровье registry
python3 tera_registry.py status

# Найти orphaned runs
python3 tera_registry.py orphans

# Проверить целостность цепочки событий
python3 tera_registry.py verify <run_id>

# Ручной sweep
python3 tera_sweeper.py --force
```

## Контекст Industry OS

Tera Harness — **Слой 2** Industry OS:

```
Слой 4: Intelligence Pipelines
Слой 3: Business OS
Слой 2: Swarm Management  ← ВЫ ЗДЕСЬ
Слой 1: DevOps Core
Слой 0: Hermes Agent
```

## Лицензия

MIT
