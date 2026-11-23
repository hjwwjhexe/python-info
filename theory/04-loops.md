# 4. Циклы

## Проблема

Нужно повторить действие много раз или пройти все элементы. Какие есть варианты цикла?

## Решение

### `while` — пока условие истинно

```python
n = 3
while n > 0:
    print(n)
    n -= 1
```

### `for` + `range`

```python
for i in range(5):        # 0 1 2 3 4
    print(i)

for i in range(2, 8, 2):  # 2 4 6  (старт, стоп, шаг)
    print(i)

for i in range(5, 0, -1): # 5 4 3 2 1
    print(i)
```

### `for` по элементам (each)

```python
words = ["a", "b", "c"]
for w in words:
    print(w)
```

### `for` по индексам

```python
for i in range(len(words)):
    print(i, words[i])
```

### `enumerate` — индекс и значение сразу

```python
for i, w in enumerate(words):
    print(i, w)
```

`break` — выйти из цикла. `continue` — пропустить остаток тела, следующая итерация.

```python
for x in [1, 2, 3, 4]:
    if x == 2:
        continue
    if x == 4:
        break
    print(x)  # 1 3
```

## Практическое задание

Массив: `[4, 1, 7, 3, 9, 2]`.

1. `while`: сумма элементов.
2. `for` + `range`: произведение.
3. `for` по элементам: сколько чётных.
4. `enumerate`: вывести пары `индекс:значение`, остановиться (`break`), когда значение > 5.

Всё в одном скрипте, четыре блока вывода.
