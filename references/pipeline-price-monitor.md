# Tera Pipeline: Price Monitor

Пример конкретного пайплайна для ценового мониторинга IEK.

## Структура пайплайна

```
Cron (every 4h)
    │
    ▼
[scout:avs]  [scout:ankron]  [scout:electric]  ← параллельно
    │              │                │
    ▼              ▼                ▼
        [intake + dedup]
              │
              ▼
        [dispatcher: scoring]
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
[research:  [research:  [research:
 price]     specs]      market]
    │         │         │
    └─────────┼─────────┘
              ▼
        [aggregator]
              │
              ▼
        [human gate]  ← Telegram: approve/shelve/modify
              │
    ┌─────────┼─────────┐
    ▼         ▼         ▼
[fulfill:   [fulfill:   [fulfill:
 alert]      report]     update_db]
    │         │         │
    └─────────┼─────────┘
              ▼
        [delivery]  ← Telegram + Google Sheets
```

## Шаг 1: Scouts (cron agents)

### scout:avs
```
Ты — scout для AVS.by.
Собери цены на IEK продукцию: автоматические выключатели, серия ВА47-29, ВА47-60, ВА47-100.
Сохрани результат в /root/.hermes/data/tera/scrapes/avs_YYYY-MM-DD_HH-MM.json.
Формат: [{sku, name, price, url, scraped_at}, ...]
Если данных нет — создай пустой массив.
```

### scout:ankron
```
Ты — scout для ankron.by.
Собери цены на IEK продукцию: автоматические выключатели, серия ВА47-29.
Сохрани результат в /root/.hermes/data/tera/scrapes/ankron_YYYY-MM-DD_HH-MM.json.
```

### scout:electric
```
Ты — scout для e-electric.ru.
Собери цены на IEK продукцию: автоматические выключатели, серия ВА47-29, ВА47-60.
Сохрани результат в /root/.hermes/data/tera/scrapes/electric_YYYY-MM-DD_HH-MM.json.
```

## Шаг 2: Intake + Dedup

Dispatcher ждёт события от всех трёх scouts (или таймаут 30 минут),
затем запускает intake:

```
Ты — intake processor.
1. Прочитай все свежие scrape-файлы из /root/.hermes/data/tera/scrapes/
2. Дедуплицируй по SKU: если один SKU от разных источников — сохрани оба, пометь как cross-source
3. Сравни с предыдущими ценами из registry.db
4. Для каждого item с отклонением >3% от предыдущей цены:
   - создай research run через registry
5. Напиши сводку в events
```

## Шаг 3: Research (parallel)

### research:price
```
Цель: ценовой анализ
Данные: {item из intake}
1. Сравни цену с market average (из registry)
2. Проверь тренд: цена растёт/падает/стабильна (история из registry)
3. Вычисли отклонение в % и BYN
4. Проверь макро-факторы: курс EUR/BYN, USD/BYN (за последние 30 дней)
5. Результат: {price_score: 0-1, price_trend: up|down|stable, deviation_pct: N, macro_correlation: ...}
```

### research:specs
```
Цель: анализ спецификаций
Данные: {item из intake}
1. Сравни характеристики с эталонными (из базы IEK)
2. Проверь комплектность (полюса, номинал, кривая отключения)
3. Вычисли полноту данных (все ли поля заполнены)
4. Результат: {spec_score: 0-1, completeness: N%, missing_fields: [...]}
```

### research:market
```
Цель: рыночный контекст
Данные: {item из intake}
1. Проверь наличие на других площадках (7745.by, e-catalog)
2. Оцени объём предложения (много/мало/дефицит)
3. Проверь сезонность (месяц, квартал)
4. Результат: {market_score: 0-1, availability: high|medium|low, seasonality: ...}
```

## Шаг 4: Aggregator

```
Собери результаты всех research runs.
Вычисли итоговый score = (price_score * 0.4 + spec_score * 0.2 + market_score * 0.4)
Сгенерируй proposal:
- score > 0.7: alert (немедленное внимание)
- score 0.4-0.7: report (в еженедельный отчёт)
- score < 0.4: ignore (несущественно)
Отправь в human gate.
```

## Шаг 5: Human Gate

Сообщение в Telegram:

```
⚡️ Требуется решение
SKU: BR-M12-44-K47
Продукт: ВА47-29 2P 16A C
Источник: AVS.by
Текущая цена: 12.45 BYN
Рыночная средняя: 14.20 BYN
Отклонение: -12.3%
Score: 0.87/1.0

Анализ:
• Ценовой тренд: падение (-8% за месяц)
• Корреляция с EUR: 0.72 (курс EUR тоже падает)
• Конкуренты: на ankron.by цена 14.10 BYN
• Сезонность: низкий сезон (июнь)

Proposal: ALERT — значительное падение цены

[Approve] [Shelve] [Modify]
```

## Шаг 6: Fulfill

### Если approve + alert:
```
Создай alert-сообщение в Telegram с деталями.
Обнови Google Sheets (вкладка "Alerts").
Запиши в registry: result = {action: "alert_sent", ...}
```

### Если approve + report:
```
Добавь item в еженедельный отчёт.
Обнови Google Sheets (вкладка "Weekly").
```

### Если shelve:
```
Запиши в registry: result = {action: "shelved", reason: "user_choice"}
Добавь в shelved-архив (для будущего анализа).
```

## Шаг 7: Delivery

Финальный шаг — доставка результата пользователю.
Формат зависит от action:
- alert → немедленное сообщение в Telegram
- report → часть еженедельной сводки (каждый понедельник 9:00)
- shelved → не доставляется (только в registry)

## Cron setup для всего пайплайна

```bash
# Scouts — каждые 4 часа
tera spawn scout avs
tera spawn scout ankron
tera spawn scout electric

# Dispatcher — каждые 30 секунд (проверяет events)
tera spawn dispatcher

# Sweeper — каждые 5 минут
tera spawn sweeper

# Weekly report — каждый понедельник 9:00
tera spawn delivery weekly
```
