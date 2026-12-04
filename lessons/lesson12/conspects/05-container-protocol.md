# Протокол контейнера

> **Главная мысль.** **Протокол контейнера** состоит из одного метода:
> `__contains__(self, item)`. Оператор `in` вызывает его и преобразует
> результат к `bool`. Объект, в котором этот метод определен, считается
> контейнером, независимо от того, хранит ли он элементы. Протокол описан в
> `collections.abc.Container`.

---

## 1. Оператор in для пользовательского класса

Оператор `in` проверяет принадлежность значения объекту. Он работает с
разными встроенными типами:

```python
print(3 in [1, 2, 3])        # True  -- элемент списка
print("th" in "python")      # True  -- подстрока
print("a" in {"a": 1})       # True  -- ключ словаря
print(2 in {1, 2})           # True  -- элемент множества
print(5 in range(10))        # True  -- число в диапазоне
```

Запись `value in obj` одинакова для всех типов. Рассмотрим собственный класс,
описывающий диапазон целых чисел от `start` включительно до `stop`
исключительно. Элементы он не хранит, а только запоминает границы:

```python
class Interval:
    def __init__(self, start: int, stop: int) -> None:
        self.start = start
        self.stop = stop

    def contains(self, value: int) -> bool:
        return self.start <= value < self.stop


interval = Interval(1, 5)
print(interval.contains(3))  # True
print(3 in interval)
# TypeError: argument of type 'Interval' is not a container or iterable
```

Метод `contains` выбран автором класса произвольно. Другой автор назовет
такой метод `has`, `includes` или `is_inside`. Функция, использующая запись
`value in obj`, с таким классом не работает.

---

## 2. Метод __contains__

Выражение `value in obj` интерпретатор выполняет так:

1. Находит в классе объекта `obj` метод `__contains__`.
2. Вызывает `type(obj).__contains__(obj, value)`.
3. Преобразует результат к `bool`.

Выражение `value not in obj` возвращает противоположное значение.

Переименуем метод `contains` в `__contains__`:

```python
class Interval:
    def __init__(self, start: int, stop: int) -> None:
        self.start = start
        self.stop = stop

    def __contains__(self, item: object) -> bool:
        return isinstance(item, int) and self.start <= item < self.stop


interval = Interval(1, 5)
print(3 in interval)      # True
print(7 in interval)      # False
print(7 not in interval)  # True
print("a" in interval)    # False
```

Параметр `item` аннотирован как `object`, потому что этот метод принимает
значение любого типа. Для строки проверка `isinstance` возвращает `False`, и
сравнение с границами не выполняется. Так поступают не все контейнеры. Например,
выражение `1 in "abc"` вызывает `TypeError`.

`Interval` не хранит ни одного элемента. Протокол не требует, чтобы
элементы существовали физически: достаточно уметь ответить на вопрос,
принадлежит ли значение объекту. Так устроен и встроенный `range`.

Метод `__contains__` — специальный метод. Его вызывает интерпретатор при
выполнении оператора `in`. Вызывать этот метод явно допустимо, но на практике
так делать не следует. Вместо `obj.__contains__(value)` записывают
`value in obj`.

---

## 3. Протокол Container

Протокол контейнера в стандартной библиотеке описан классом `Container` из
модуля `collections.abc`. Он содержит единственный метод `__contains__`.
Допустим, функции нужно проверить значение на принадлежность разрешенным:

```python
from collections.abc import Container


def is_allowed(value: int, allowed: Container[int]) -> bool:
    return value in allowed


print(is_allowed(3, [1, 2, 3]))        # True
print(is_allowed(3, {1, 2}))           # False
print(is_allowed(3, range(5)))         # True
print(is_allowed(3, Interval(1, 5)))   # True
```

Запись `Container[int]` означает контейнер, проверяющий принадлежность целых
чисел. Функция принимает список, множество, диапазон и `Interval`. Ни один из
этих классов не наследуется от `Container`: достаточно наличия метода
`__contains__`. Это протокол в смысле предыдущего конспекта.

Соответствие объекта протоколу контейнера можно проверить явно с помощью
`isinstance`:

```python
from collections.abc import Container

print(isinstance(Interval(1, 5), Container))  # True
print(isinstance([1, 2], Container))          # True
print(isinstance(42, Container))              # False
```

Анализатор типов `mypy` также принимает любой класс с методом
`__contains__`, имеющим подходящую сигнатуру.

---

## Вывод

- Оператор `in` вызывает метод `__contains__`. Результат преобразуется к
  `bool`, а `not in` возвращает противоположное значение.
- **Протокол контейнера** — единственный метод `__contains__(self, item)`.
- Контейнер не обязан хранить элементы: достаточно определять принадлежность
  значения объекту.
- Контейнер сам определяет, значения каких типов он проверяет. Для остальных
  значений он может вернуть `False` или вызвать исключение.
- Протокол описан в `collections.abc.Container`. Наследоваться от него не
  нужно.

---

## Источники

- [Python documentation. Data model — object.\_\_contains\_\_](https://docs.python.org/3/reference/datamodel.html#object.__contains__).
- [Python documentation. Expressions — Membership test operations](https://docs.python.org/3/reference/expressions.html#membership-test-operations).
- [Python documentation. collections.abc — Container](https://docs.python.org/3/library/collections.abc.html#collections.abc.Container).
