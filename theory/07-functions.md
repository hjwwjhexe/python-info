# 7. Функции

## Проблема

Один и тот же кусок кода нужен в нескольких местах. Как вынести его, передать данные внутрь и получить результат наружу?

## Решение

```python
def add(a, b):
    return a + b

print(add(2, 3))  # 5
```

**Аргументы:**

```python
def greet(name, hello="Привет"):   # hello — по умолчанию
    return f"{hello}, {name}"

greet("Ken")
greet("Ken", hello="Yo")
```

Позиционные и именованные:

```python
def rect(w, h):
    return w * h

rect(3, 4)
rect(h=4, w=3)
```

`*args` — пачка позиционных, `**kwargs` — пачка именованных:

```python
def total(*nums):
    s = 0
    for n in nums:
        s += n
    return s

total(1, 2, 3)  # 6
```

Без `return` функция возвращает `None`. `return` сразу выходит из функции.

```python
def abs_val(x):
    if x < 0:
        return -x
    return x
```

## Практическое задание

Написать функции:

1. `clamp(x, lo, hi)` — ограничить `x` в `[lo, hi]`, вернуть результат.
2. `avg(*nums)` — среднее арифметическое; если чисел нет — вернуть `None`.
3. `label(n, *, even="even", odd="odd")` — строка `even`/`odd` (только именованные `even`/`odd`).

В `main` вызвать каждую и напечатать результаты.
