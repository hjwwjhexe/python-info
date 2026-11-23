# 16. Итог: тесты для Product

> Конец главы 2.

## Проблема

Классы из темы 11 написаны. Как закрыть их нормальным набором тестов: создание, валидация, методы, список смешанных типов?

## Решение

Свести вместе всё из главы 2:

| Инструмент | Зачем здесь |
|------------|-------------|
| `assert` | создание, `to_dict`, `get_short_info` |
| `pytest.raises` | пустой `name`, цена ≤ 0, абстрактный `Product` |
| `@parametrize` | таблица имя/цена |
| fixtures | готовые `ProductFull` / `ProductShort` / `ProductList` |

Рядом с `product.py` из темы 11 кладётся `test_product.py`. Запуск:

```bash
pytest -v
```

Импорт: `from product import ...` (запуск pytest из папки с этими файлами).

## Практическое задание

Файлы: `product.py` (из темы 11), `test_product.py`.

Покрыть:

1. Создание `ProductFull` и `ProductShort` (в т.ч. short из full).
2. Нельзя создать экземпляр абстрактного `Product` — `TypeError`.
3. Валидация: пустой `name`, цена ≤ 0 — `pytest.raises(ValueError)`.
4. `get_short_info()` для обоих классов.
5. `to_dict()`.
6. `ProductList`: `add`, `get_all`, `total_price`, `find_by_id` — объекты обоих типов.
7. Параметризованные тесты на цену/имя.
8. (желательно) fixtures для full/short/list.

```bash
pytest -v
```
