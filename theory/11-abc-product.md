# 11. Абстрактный класс + наследники

> Конец главы 1.

## Проблема

Есть несколько видов товара с общей частью и разным отображением. Как запретить создать «голый» базовый объект и заставить наследников реализовать метод?

## Решение

`ABC` + `@abstractmethod` — экземпляр базового класса создать нельзя, пока не реализованы все абстрактные методы.

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    def __init__(self, name: str):
        if not name:
            raise ValueError("empty name")
        self.name = name

    @abstractmethod
    def area(self) -> float:
        ...

    def __str__(self) -> str:
        return self.name

class Square(Shape):
    def __init__(self, name: str, side: float):
        super().__init__(name)
        self.side = side

    def area(self) -> float:
        return self.side * self.side
```

`Shape("x")` → `TypeError`. `Square("s", 2)` — ок.

`super().__init__(...)` вызывает конструктор родителя. Общую логику кладут в базу, различия — в наследников.

## Практическое задание

Файл: `product.py`.

### 1. Абстрактный класс `Product` (ABC)

Поля: `id: int`, `name: str`, `price: float`.

Абстрактный метод: `get_short_info() -> str`.

Общие методы в базе:

- `__init__` с валидацией: имя не пустое, цена > 0
- `__str__` / `__repr__`
- `to_dict()` — словарь с общими полями
- `validate()` — проверка корректности данных

### 2. `ProductFull(Product)`

Доп. поля: `category: str`, `description: str`, `quantity: int` (по умолчанию 0).

Реализовать `get_short_info()`.

### 3. `ProductShort(Product)`

Только `id`, `name`, `price`.

Создание из `ProductFull` или напрямую. Реализовать `get_short_info()`.

### 4. `ProductList` (желательно)

Хранит список `Product` (полных и коротких).

Методы: `add()`, `get_all()`, `total_price()`, `find_by_id()`.
