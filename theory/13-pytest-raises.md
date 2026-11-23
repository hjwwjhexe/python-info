# 13. pytest: исключения

## Проблема

Функция должна падать на плохих данных. Как в тесте проверить, что исключение именно вылетело (и нужного типа)?

## Решение

```python
import pytest

def divide(a, b):
    if b == 0:
        raise ZeroDivisionError("division by zero")
    return a / b

def test_divide_ok():
    assert divide(10, 2) == 5

def test_divide_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

Проверка текста ошибки:

```python
def test_message():
    with pytest.raises(ValueError, match="empty"):
        raise ValueError("empty name")
```

`match` — регулярка по сообщению.

Без `pytest.raises` исключение уронит тест как сбой. С ним — ожидаемое поведение.

## Практическое задание

Файлы: `validate.py`, `test_validate.py`.

`parse_positive_int(text: str) -> int`:

- пустая строка → `ValueError`
- не число → `ValueError`
- число ≤ 0 → `ValueError`
- иначе вернуть `int`

Тесты: успешный разбор + три случая с `pytest.raises`.
