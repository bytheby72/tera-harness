# Lane System — Queue Design

## 4 изолированные очереди

Принцип из Swarm Management: «Queues matter more than prompts.»

Каждая lane имеет:
- Собственную очередь в registry (отдельный статус или приоритет)
- Ограниченный toolset (leaf-агенты не могут spawn)
- Rate limit (не более N параллельных runs)
- Timeout (максимальное время выполнения)

## Lane: scout

| Параметр | Значение |
|----------|----------|
| Роль | Мониторинг источников, сбор сырых данных |
| Workers | cron-агенты Hermes |
| Toolsets | web, terminal, file, search |
| Rate limit | 3 параллельных |
| Timeout | 10 минут |
| Спавнит | research runs (через events) |
| Пример | Сканирование AVS.by, ankron.by, e-electric.ru |

**Scout workflow:**
1. Cron запускает scout по расписанию
2. Scout собирает данные → пишет в файл
3. Scout создаёт event в registry: `{type: "data_collected", source: "avs", items: [...]}`
4. Dispatcher видит event → создаёт research run(s)
5. Scout завершается

## Lane: research

| Параметр | Значение |
|----------|----------|
| Роль | Глубокий анализ данных, сравнение, корреляция |
| Workers | delegate_task (Hermes subagents) |
| Toolsets | web, terminal, file, search, skills |
| Rate limit | 2 параллельных |
| Timeout | 15 минут |
| Спавнит | ничего (leaf — enforced) |
| Пример | Корреляция цена ↔ характеристики ↔ валюта |

**Research workflow:**
1. Получает item от intake (через dispatcher)
2. Собирает контекст: макро-факторы, история, спецификации
3. Вычисляет score по рубрике
4. Генерирует proposal: alert / report / ignore
5. Пишет event completion в registry
6. Dispatcher роутит в human gate или fulfil

## Lane: fulfill

| Параметр | Значение |
|----------|----------|
| Роль | Исполнение утверждённых решений |
| Workers | delegate_task |
| Toolsets | terminal, file, skills, google-workspace |
| Rate limit | 1 параллельный |
| Timeout | 30 минут |
| Спавнит | delivery runs |
| Пример | Создание отчёта, отправка alert, обновление Google Sheets |

**Fulfill workflow:**
1. Получает approved decision от human gate
2. Исполняет действие: строит отчёт, обновляет базу, шлёт алерт
3. Пишет completion event
4. Dispatcher роутит в delivery

## Lane: delivery

| Параметр | Значение |
|----------|----------|
| Роль | Доставка результатов пользователю |
| Workers | cron или мгновенный запуск |
| Toolsets | telegram, file, gmail, google-drive |
| Rate limit | без ограничений |
| Timeout | 5 минут |
| Спавнит | ничего |

## Конфигурация (templates/lanes.yaml)

```yaml
lanes:
  scout:
    max_parallel: 3
    timeout_minutes: 10
    toolsets: [web, terminal, file, search]
    schedule: "every 4h"
    roles: [leaf]
  research:
    max_parallel: 2
    timeout_minutes: 15
    toolsets: [web, terminal, file, search, skills]
    schedule: "on-demand"
    roles: [leaf]
  fulfill:
    max_parallel: 1
    timeout_minutes: 30
    toolsets: [terminal, file, skills]
    schedule: "on-demand"
    roles: [leaf]
  delivery:
    max_parallel: 0  # unlimited
    timeout_minutes: 5
    toolsets: [telegram]
    schedule: "on-demand"
    roles: [leaf]
  dispatcher:
    max_parallel: 1
    timeout_minutes: 1
    toolsets: [terminal, file]
    schedule: "every 30s"
    roles: [orchestrator]
```
