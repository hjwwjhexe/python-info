# 12. pytest: основы

> Глава 2 — тестирование.

## Проблема

Код вроде работает, но после правок легко сломать. Как автоматически проверять поведение?

## Решение

Установка:

```bash
pip install pytest
```

Имя файла с тестами: `test_*.py` или `*_test.py`. Имя функции: `test_*`.

```python
# calc.py
def add(a, b):
    return a + b
```

```python
# test_calc.py
from calc import add

def test_add():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, 1) == 0
```

Запуск из папки с тестами:

```bash
pytest -v
```

`assert` — основное утверждение. Падение = тест красный, причина в выводе pytest.

Несколько `assert` в одном тесте допустимы, но лучше один сценарий на тест.

## Практическое задание

Файлы: `calc.py`, `test_calc.py`.

В `calc.py`:

- `add(a, b)`
- `sub(a, b)`
- `mul(a, b)`

В тестах — минимум по одному `test_*` на каждую функцию. Запуск: `pytest -v`.
