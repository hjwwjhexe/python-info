# 10. ООП: 4 принципа и import

## Проблема

Как строить код объектами так, чтобы прятать детали, переиспользовать, подменять поведение? Как вынести класс в другой файл и подключить?

## Решение

Четыре принципа:

1. **Инкапсуляция** — данные и методы вместе; внутреннее можно не светить наружу (`_private` по договорённости).
2. **Наследование** — новый класс на базе старого, забирает поведение.
3. **Полиморфизм** — один интерфейс, разное поведение у разных классов.
4. **Абстракция** — в наружу только нужное; детали реализации скрыты.

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Dog(Animal):
    def speak(self):
        return "woof"

class Cat(Animal):
    def speak(self):
        return "meow"

animals = [Dog("Bob"), Cat("Mila")]
for a in animals:
    print(a.name, a.speak())  # полиморфизм: один вызов speak — разный результат
```

Инкапсуляция:

```python
class BankAccount:
    def __init__(self, balance):
        self._balance = balance   # «не трогай снаружи напрямую»

    def deposit(self, amount):
        if amount > 0:
            self._balance += amount

    def balance(self):
        return self._balance
```

### `import`

Файл `shapes.py`:

```python
class Circle:
    def __init__(self, r):
        self.r = r

    def area(self):
        return 3.14159 * self.r * self.r
```

Другой файл:

```python
import shapes
c = shapes.Circle(2)

from shapes import Circle
c = Circle(2)

import shapes as sh
c = sh.Circle(2)
```

## Практическое задание

Два файла.

`vehicles.py` — классы:

- `Vehicle(name)` с методом `move()` → `"..."`;
- `Car(Vehicle)` — `move()` → `"drive"`;
- `Boat(Vehicle)` — `move()` → `"sail"`.

`main.py` — `from vehicles import Car, Boat`, список из машины и лодки, для каждого напечатать `name` и `move()`.
