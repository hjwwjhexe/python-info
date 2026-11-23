# 9. Класс

## Проблема

Нужно связать данные и действия над ними в одну сущность. Как создать объект, задать начальное состояние и красиво его печатать?

## Решение

```python
class Point:
    def __init__(self, x, y):   # конструктор
        self.x = x
        self.y = y

    def __str__(self):          # строка для print / str()
        return f"({self.x}, {self.y})"

    def move(self, dx, dy):
        self.x += dx
        self.y += dy

p = Point(1, 2)
print(p)       # (1, 2)
p.move(3, 0)
print(p.x)     # 4
```

- `__init__` — вызывается при `ClassName(...)`.
- `self` — текущий объект.
- `__str__` — человекочитаемый вид.
- `__repr__` — обычно для отладки; если нет `__str__`, `print` берёт `__repr__`.

```python
class Counter:
    def __init__(self, start=0):
        self.value = start

    def inc(self):
        self.value += 1
        return self.value

    def __str__(self):
        return f"Counter({self.value})"
```

Атрибуты класса общие для всех экземпляров; атрибуты `self.*` — у каждого свои.

## Практическое задание

Класс `Student`:

- `__init__(self, name, grade)` — имя и оценка (0–100).
- `is_pass(self)` — `True`, если оценка ≥ 60.
- `__str__` — вид `"Имя: 85 (pass)"` или `"Имя: 40 (fail)"`.

Создать двух студентов, напечатать обоих, для каждого вывести `is_pass()`.
