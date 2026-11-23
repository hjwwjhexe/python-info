# 8. Рекурсия

## Проблема

Задача разбивается на такую же, но меньшую. Как писать «вниз» (к базе) и собирать ответ «вверх» (на возврате)?

## Решение

Рекурсия = функция вызывает сама себя. Нужен **базовый случай**, иначе бесконечный спуск.

### Вниз — работа на пути к базе

```python
def print_down(n):
    if n == 0:          # база
        return
    print(n)            # действие «вниз»
    print_down(n - 1)

print_down(3)  # 3 2 1
```

### Вверх — работа на возврате из рекурсии

```python
def print_up(n):
    if n == 0:
        return
    print_up(n - 1)     # сначала уходим вниз
    print(n)            # действие «вверх»

print_up(3)  # 1 2 3
```

### Накопление результата вверх (`return`)

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)
# factorial(4) = 4 * 3 * 2 * 1
```

### Накопление вниз (аккумулятор)

```python
def factorial_acc(n, acc=1):
    if n <= 1:
        return acc
    return factorial_acc(n - 1, acc * n)
```

Сумма массива:

```python
def sum_rec(xs, i=0):
    if i == len(xs):
        return 0
    return xs[i] + sum_rec(xs, i + 1)
```

## Практическое задание

1. `countdown(n)` — печать `n … 1` (действие вниз).
2. `countup(n)` — печать `1 … n` (действие вверх).
3. `sum_to(n)` — сумма `1+…+n` через `return` вверх.
4. `sum_to_acc(n, acc=0)` — та же сумма аккумулятором вниз.

Вызвать все для `n=5`.
