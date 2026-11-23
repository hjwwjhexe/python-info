# 3. Условные операторы

## Проблема

Как сделать развилку в решении: «если так — одно, иначе — другое»? Как разобрать несколько вариантов команды?

## Решение

```python
x = 10

if x > 0:
    print("положительное")
elif x == 0:
    print("ноль")
else:
    print("отрицательное")
```

Сравнения: `== != < > <= >=`. Логика: `and`, `or`, `not`.

```python
age = 20
if age >= 18 and age < 65:
    print("взрослый")
```

Тернарный вид:

```python
label = "чёт" if n % 2 == 0 else "нечёт"
```

**`match` / `case`** (Python 3.10+) — развилка по значению:

```python
cmd = "start"
match cmd:
    case "start":
        print("запуск")
    case "stop" | "exit":
        print("стоп")
    case _:
        print("неизвестно")
```

**`sys.argv`** — аргументы запуска скрипта. `argv[0]` — имя файла, дальше — то, что передал пользователь.

```python
import sys

if len(sys.argv) < 2:
    print("нет команды")
else:
    match sys.argv[1]:
        case "add":
            print(int(sys.argv[2]) + int(sys.argv[3]))
        case "sub":
            print(int(sys.argv[2]) - int(sys.argv[3]))
        case _:
            print("неизвестная команда")
```

## Практическое задание

Мини-калькулятор через `sys.argv` и `match`/`case`.

Команды:

- `add a b` — сумма
- `mul a b` — произведение
- `cmp a b` — вывести `greater` / `less` / `equal`
- `sign n` — `positive` / `negative` / `zero`

Если аргументов мало или команда неизвестна — вывести `error`.

```bash
python task.py add 2 3
python task.py cmp 5 5
python task.py sign -1
```
