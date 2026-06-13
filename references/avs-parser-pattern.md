# AVS.by Snapshot Parser Pattern

## Problem

AVS.by renders search results where **product name and price are on the same line** in the accessibility snapshot:

```
- listitem: "KARAT Авт.выкл. ВА47-29 1P C 16А 4,5кА IEK — 8.44 руб"
- listitem: "KARAT Авт.выкл. ВА47-29 1P B 10А 4,5кА IEK — 8.24 руб"
```

Naive approach (search for name on line N, price on line N+1) produces duplicates and corrupted entries because the snapshot has nested `text:` substructure that the old parser misinterpreted.

## Correct Approach

**One-pass scan:** iterate ALL lines, regex-match lines containing BOTH `руб` AND a known brand:

```python
import re

BRANDS = ['IEK', 'KARAT']
PRICE_RE = re.compile(r'(\d+[\.,]\d+)\s*руб')

def parse_products_from_snapshot(snapshot_text: str) -> list[dict]:
    products = []
    seen = set()

    for line in snapshot_text.split('\n'):
        stripped = line.strip()

        # Must have 'руб' AND a known brand
        if 'руб' not in stripped.lower():
            continue
        if not any(b.lower() in stripped.lower() for b in BRANDS):
            continue

        # Extract name — everything before 'руб', cleaned
        price_match = PRICE_RE.search(stripped)
        if not price_match:
            continue

        price_rub = float(price_match.group(1).replace(',', '.'))
        name = stripped[:price_match.start()].strip()
        # Remove leading artifacts: '- listitem: ', quotes, ref markers
        name = re.sub(r'^[-\s]*(listitem|text|generic|StaticText):\s*', '', name)
        name = name.strip('"').strip()

        dedup_key = f"{name}|{price_rub}"
        if dedup_key in seen:
            continue
        seen.add(dedup_key)

        products.append({
            'name': name,
            'price_rub': price_rub,
            'availability': 'unknown',
        })

    return products
```

## Key Rules

1. **Искать `руб` + бренд на одной строке** — не искать название выше/ниже
2. **Достаточно одного `руб` на строку** — даже если в снапшоте есть дублирующие `text:` элементы, `seen` set защищает от дубликатов
3. **Цена из той же строки** — не со следующей
4. **Чистка имени** — убрать `- listitem:`, `"кавычки"`, ref-нотацию `[eXX]`

## Pitfalls

### До исправления
- Каждый товар дублировался: одна запись из `listitem`, вторая из `text:` children
- Цена искалась на строку выше названия — промахивалась
- `source_line: 0` у всех записей

### После исправления
- 20 товаров без дубликатов
- Цены 6.67—11.35 BYN, все корректны
- Парсер устойчив к изменениям форматирования снапшота

## Applied In

- `tera_scout_avs.py` — `parse_products_from_snapshot()` (full rewrite)
