# 5. Двумерный массив

## Проблема

Дан прямоугольник чисел (таблица). Как обратиться к ячейке и как обойти всю таблицу?

## Решение

Двумерный массив — массив массивов. `grid[row][col]`.

```python
grid = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]
print(grid[0][0])  # 1 — строка 0, столбец 0
print(grid[2][1])  # 8
```

Размеры:

```python
rows = len(grid)
cols = len(grid[0])
```

Обход по строкам:

```python
for r in range(rows):
    for c in range(cols):
        print(grid[r][c], end=" ")
    print()
```

Обход по столбцам:

```python
for c in range(cols):
    for r in range(rows):
        print(grid[r][c], end=" ")
    print()
```

Диагональ (квадратная матрица):

```python
for i in range(rows):
    print(grid[i][i])
```

Соседи ячейки `(r, c)` — вверх/вниз/влево/вправо с проверкой границ:

```python
dirs = [(-1, 0), (1, 0), (0, -1), (0, 1)]
for dr, dc in dirs:
    nr, nc = r + dr, c + dc
    if 0 <= nr < rows and 0 <= nc < cols:
        print(grid[nr][nc])
```

## Практическое задание

Матрица 3×3:

```
1 2 3
4 5 6
7 8 9
```

1. Сумма всех элементов.
2. Сумма главной диагонали.
3. Максимум в каждой строке.
4. Вывести соседей центральной ячейки `(1, 1)`.
