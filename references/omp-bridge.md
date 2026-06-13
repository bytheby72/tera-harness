# OMP Bridge — oh-my-pi как worker в fulfill lane

## Назначение

Bridge связывает registry с oh-my-pi (omp) CLI — omp выступает как worker для исполнения задач в `fulfill` lane.
Вместо delegate_task или прямого вызова LLM, задача уходит в omp, результат парсится и записывается в registry.

## Настройки (tera_registry.py)

```python
OMP_BIN = os.path.expanduser("~/.local/bin/omp")  # не "$HOME"!
OMP_FALLBACK = shutil.which("omp")
OMP_DEFAULT_MODEL = "deepseek-v4-flash"
OMP_TIMEOUT = 120  # секунд
```

## API

### omp_spawn(goal, model=None) → run_id

Создаёт run в `fulfill` lane с `controller="omp"`.
Возвращает `run_id` (UUID).

```python
from tera_registry import omp_spawn
run_id = omp_spawn("Проанализируй цены конкурентов по BR-M12-44-K47")
```

### omp_fulfill(run_id, model=None) → dict

Выполняет omp с goal из run-а. Парсит stdout как JSON.
При успехе: `complete(run_id, result)`, emit `omp_completed`.
При ошибке: `fail(run_id, error)`, emit `omp_failed`.

```python
result = omp_fulfill(run_id)
# {"success": True, "exit_code": 0, "run_id": "...", "output": "{...}"}
```

### omp_batch_fulfill(lane="fulfill", limit=5) → list[dict]

Пачкой обрабатывает все pending runs в указанном lane.

```python
results = omp_batch_fulfill(lane="fulfill", limit=10)
# [{"success": True, ...}, {"success": False, ...}, ...]
```

## CLI

```
python3 tera_registry.py omp-spawn "задача"     # создать run и сразу выполнить
python3 tera_registry.py omp-fulfill <run_id>    # выполнить конкретный run
python3 tera_registry.py omp-batch 5             # обработать 5 pending runs
```

## E2E цикл: human gate → omp fulfill

```
1. human gate создаёт run в human_gate lane
2. пользователь принимает решение (approve)
3. omp_spawn() создаёт run в fulfill lane (parent_id=gate_run_id)
4. omp_fulfill() выполняет omp, пишет complete/fail
5. registry events: omp_queued → omp_started → omp_completed
6. verify_chain() подтверждает целостность цепочки
```

## Pitfalls

### $HOME vs ~

`os.path.expanduser("$HOME/...")` не раскрывает переменную окружения.
Всегда использовать `os.path.expanduser("~/...")` или `shutil.which("omp")`.

### JSON-парсинг вывода omp

`omp_fulfill()` ожидает JSON в stdout. Если omp возвращает не-JSON (обычный текст),
обернуть результат в `{"output": "..."}`.

### Модель по умолчанию

`OMP_DEFAULT_MODEL = "deepseek-v4-flash"` — быстрая модель для fulfill задач.
Для сложного анализа передать `model="deepseek-v4-pro"` в `omp_spawn()`.
