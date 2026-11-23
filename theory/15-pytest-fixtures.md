# 15. pytest: fixtures

## Проблема

В каждом тесте заново собирается один и тот же объект. Как вынести подготовку данных без копипасты?

## Решение

**Fixture** — функция с `@pytest.fixture`. Тест получает её результат по имени аргумента.

```python
import pytest
from product import ProductShort, ProductList

@pytest.fixture
def short():
    return ProductShort(1, "Book", 12.5)

@pytest.fixture
def empty_list():
    return ProductList()

def test_info(short):
    assert "Book" in short.get_short_info()

def test_add(empty_list, short):
    empty_list.add(short)
    assert empty_list.find_by_id(1) is short
```

Область жизни по умолчанию — один тест (`function`). Для дорогой подготовки: `@pytest.fixture(scope="module")`.

`conftest.py` в папке тестов — fixtures видны всем тестам папки без импорта.

```python
# conftest.py
import pytest

@pytest.fixture
def sample_name():
    return "Ken"
```

Фикстура может использовать другую фикстуру — просто укажи аргументом.

## Практическое задание

Файлы: `bag.py`, `test_bag.py`, `conftest.py`.

`Bag`: методы `add(item)`, `size()`, `has(item)`.

В `conftest.py` — fixture `bag` (пустой) и `bag_with_apple` (уже с `"apple"`).

Тесты используют fixtures, без ручного создания `Bag()` внутри каждого теста (кроме случая, где это осознанно нужно).
