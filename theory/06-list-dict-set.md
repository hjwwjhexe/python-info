# 6. list, dict, set

## Проблема

Нужны разные форматы данных: упорядоченный список, словарь «ключ → значение», множество уникальных. Как создавать и как по ним ходить?

## Решение

### `list` — упорядоченный, индексы, дубликаты ок

```python
xs = [1, 2, 2, 3]
for x in xs:
    print(x)
for i, x in enumerate(xs):
    print(i, x)
```

### `dict` — ключ → значение. Ключ уникален

```python
user = {"name": "Ken", "age": 20}
print(user["name"])
user["age"] = 21
user["city"] = "Krasnodar"

for key in user:
    print(key, user[key])

for key, value in user.items():
    print(key, value)

for value in user.values():
    print(value)
```

### `set` — только уникальные, без порядка/индекса

```python
s = {1, 2, 2, 3}   # {1, 2, 3}
s.add(4)
s.discard(2)

for x in s:
    print(x)

a, b = {1, 2, 3}, {2, 3, 4}
print(a | b)  # объединение
print(a & b)  # пересечение
print(a - b)  # разность
```

Когда что: `list` — порядок важен; `dict` — поиск по ключу; `set` — «есть ли элемент», уникальность.

## Практическое задание

1. Из списка `[1, 2, 2, 3, 3, 3, 4]` сделать `set` и вывести уникальные.
2. Построить `dict`: число → сколько раз встречается в исходном списке.
3. Пройти `dict.items()` и вывести только те пары, где счётчик > 1.
