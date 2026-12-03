# typing.Protocol

> **Главная мысль.** **Протокол** — это класс, наследующийся от
> `typing.Protocol`, который описывает API. В его теле объявляют методы с
> сигнатурами и атрибуты с типами. Класс считается совместимым с протоколом,
> если в нем есть все объявленные в протоколе методы и атрибуты, а их сигнатуры
> и типы подходят. Наследование при этом не требуется. Такой подход
> называется **структурной типизацией**: совместимость типов определяется их
> методами и атрибутами, а не наследованием. Применительно к протоколам ее
> называют также **статической утиной типизацией**, поскольку совместимость
> проверяет анализатор типов до запуска программы.

---

## 1. Протокол вместо абстрактного класса

В предыдущих конспектах показано, чего недостает абстрактным классам. Нужно
описать API фигуры так, чтобы:

- Классы не были обязаны наследоваться от описания.
- Подходили любые объекты с нужными методами, в том числе чужие.
- Анализатор типов мог проверить совместимость.

Для этого предназначен класс `Protocol` из модуля `typing`:

```python
from typing import Protocol


class Figure(Protocol):
    def get_area(self) -> float:
        ...
```

Классы фигур могут быть определены без наследования и без импорта протокола:

```python
import math


class Square:
    def __init__(self, side: float) -> None:
        self.side = side

    def get_area(self) -> float:
        return self.side * self.side


class Circle:
    def __init__(self, radius: float) -> None:
        self.radius = radius

    def get_area(self) -> float:
        return math.pi * self.radius ** 2
```

Функция зависит от протокола:

```python
def get_total_area(figures: list[Figure]) -> float:
    total_area = 0.0

    for figure in figures:
        total_area += figure.get_area()
    return total_area


figures: list[Figure] = [Square(3), Circle(2)]
print(round(get_total_area(figures), 2))  # 21.57
```

Функция корректно работает с экземплярами обоих классов. Более того, `mypy`
также не обнаруживает ошибок, хотя ни один из этих классов не наследуется от
протокола `Figure`. Это происходит потому, что теперь `mypy` проверяет структуру
объектов, а не иерархию наследования: у `Square` и `Circle` есть метод
`get_area` с нужной сигнатурой.

Если класс не соответствует протоколу, анализатор типов сообщает об этом до запуска:

```python
class Ellipse:
    def __init__(self, major_axis: float, minor_axis: float) -> None:
        self.major_axis = major_axis
        self.minor_axis = minor_axis

    def calculate_area(self) -> float:
        return math.pi * self.major_axis * self.minor_axis


get_total_area([Square(3), Ellipse(2, 1)])
```

```
$ mypy example.py
example.py:12: error: List item 1 has incompatible type "Ellipse"; expected "Figure"  [list-item]
```

---

## 2. Структурная типизация

В конспекте о [полиморфизме](../../lesson11/conspects/04-polymorphism.md)
была определена **утиная типизация**: пригодность объекта определяется набором
его методов и атрибутов, а не его классом. Протокол позволяет записать это
правило в аннотациях.

Совместимость, определяемую набором атрибутов и методов, называют
**структурной типизацией (structural typing)**. Совместимость, определяемую
объявленным наследованием, называют **номинальной (nominal typing)**:

| | Номинальная типизация (`ABC`) | Структурная типизация (`Protocol`) |
|---|---|---|
| Совместимость определяется | Объявленным наследованием | Наличием нужных методов и атрибутов |
| Наследование от описания | Обязательно | Не требуется |
| Аналог во время выполнения | `isinstance` | Утиная типизация |

Протокол ничего не меняет во время выполнения. Интерпретатор, как и раньше,
ищет метод `get_area` в момент вызова. С точки зрения документации кода
протокол позволяет описать API, который требуется от аргументов. На это описание
опираются статические анализаторы типов: они проверяют совместимость аргументов
**до запуска программы**.

---

## 3. Проверка сигнатур

Для совместимости недостаточно одного имени метода. Анализатор сравнивает
сигнатуры: параметры и тип возвращаемого значения.

```python
class Hexagon:
    def __init__(self, side: float) -> None:
        self.side = side

    def get_area(self, precision: int) -> float:
        return round(3 * math.sqrt(3) / 2 * self.side ** 2, precision)


class Blob:
    def get_area(self) -> str:
        return "large"


get_total_area([Square(3), Hexagon(2)])
get_total_area([Square(3), Blob()])
```

```
$ mypy example.py
example.py:20: error: List item 1 has incompatible type "Hexagon"; expected "Figure"  [list-item]
example.py:21: error: List item 1 has incompatible type "Blob"; expected "Figure"  [list-item]
```

`Hexagon` требует дополнительный аргумент, а `Blob` возвращает строку вместо
числа. Оба класса несовместимы с протоколом, хотя метод с именем `get_area` в
них есть.

---

## 4. Протокол и выполнение программы

Аннотации не влияют на выполнение программы, поэтому протокол сам ничего не
проверяет. Если запустить код, для которого `mypy` сообщил об ошибке, она
проявится так же, как и без протокола:

```python
print(get_total_area([Square(3), Ellipse(2, 1)]))
# AttributeError: 'Ellipse' object has no attribute 'get_area'
```

Экземпляр протокола создать нельзя:

```python
figure = Figure()
# TypeError: Protocols cannot be instantiated
```

Протокол нужен для описания API, а не для создания объектов.

Класс может и явно наследоваться от протокола. Это допустимо, но для
совместимости не требуется.

---

## 5. Как протоколы решают недостатки абстрактных классов

| Недостаток `ABC` | Решение в `Protocol` |
|---|---|
| Отказ от динамической типизации | Наследование не нужно. `mypy` проверяет совместимость по структуре, поэтому подходит любой объект с нужными методами и атрибутами. |
| Хрупкость при изменении абстракции | Новый метод протокола не мешает создавать объекты. Анализатор укажет на несоответствие там, где объект передается. |

Протокол принадлежит той стороне, которая использует объекты. Автор функции
описывает только те методы, которые ему нужны, и не предъявляет к авторам
классов лишних требований.

---

## 6. Проверка во время выполнения

Обычный протокол нельзя использовать в `isinstance`:

```python
print(isinstance(Square(3), Figure))
# TypeError: Instance and class checks can only be used with @runtime_checkable protocols
```

Декоратор `typing.runtime_checkable` разрешает такую проверку:

```python
from typing import Protocol, runtime_checkable


@runtime_checkable
class Figure(Protocol):
    def get_area(self) -> float:
        ...


print(isinstance(Square(3), Figure))        # True
print(isinstance(Ellipse(2, 1), Figure))    # False
print(isinstance(Hexagon(2), Figure))       # True
```

Проверка выполняется структурно, наследование не требуется. Однако
`isinstance` проверяет **только наличие** атрибутов с нужными именами и не
сравнивает сигнатуры. Поэтому `Hexagon` проходит проверку, хотя `mypy` его
отвергает. Полную проверку совместимости выполняет анализатор типов.

---

## Вывод

- **Протокол** описывает API классом, наследующимся от `typing.Protocol`.
- Совместимость определяется структурой: наличием методов и атрибутов с
  подходящими сигнатурами. Это **структурная типизация**.
- Наследование от протокола не требуется. Утиная типизация сохраняется.
- Проверку выполняет анализатор типов до запуска. Интерпретатор протокол во
  время выполнения не проверяет.
- Экземпляр протокола создать нельзя.
- Протокол устраняет недостатки абстрактных классов: отказ от динамической
  типизации и хрупкость.
- Для использования в `isinstance` протокол нужно пометить декоратором
  `@runtime_checkable`. Такая проверка устанавливает только факт наличия атрибутов с
  нужными именами. Сигнатуры методов объекта с сигнатурами из протокола она не
  сравнивает.

---

## Источники

- [Python documentation. typing — Protocols](https://docs.python.org/3/library/typing.html#typing.Protocol).
- [PEP 544 — Protocols: Structural subtyping (static duck typing)](https://peps.python.org/pep-0544/).
- [mypy documentation. Protocols and structural subtyping](https://mypy.readthedocs.io/en/stable/protocols.html).
- [Python documentation. Glossary — duck-typing](https://docs.python.org/3/glossary.html#term-duck-typing).
