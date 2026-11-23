# 14. pytest: parametrize

## Проблема

Одна логика, много входов. Копировать десять почти одинаковых `test_*` — шум. Как прогнать таблицу случаев?

## Решение

```python
import pytest
from calc import add

@pytest.mark.parametrize(
    "a, b, expected",
    [
        (1, 2, 3),
        (0, 0, 0),
        (-1, 1, 0),
        (10, -3, 7),
    ],
)
def test_add(a, b, expected):
    assert add(a, b) == expected
```

pytest сделает отдельный прогон на каждую строку. В `-v` видно параметры в имени теста.

Несколько наборов параметров — несколько декораторов (декартово произведение) или один с полным набором колонок.

```python
@pytest.mark.parametrize("n", [1, 2, 3])
@pytest.mark.parametrize("sign", ["+", "-"])
def test_combo(n, sign):
    assert sign in "+-"
```

Для «должно упасть / не упасть» удобно колонка `ok: bool` и ветка с `pytest.raises`.

## Практическое задание

Файл: `grade.py` — функция `letter(score: int) -> str`:

- 90–100 → `"A"`
- 80–89 → `"B"`
- 70–79 → `"C"`
- 60–69 → `"D"`
- 0–59 → `"F"`
- иначе → `ValueError`

`test_grade.py`: один `@parametrize` на валидные оценки, один — на невалидные с `pytest.raises`.
