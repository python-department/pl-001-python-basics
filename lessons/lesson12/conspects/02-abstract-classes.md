# Абстрактные классы

> **Главная мысль.** **Абстрактный класс** описывает API без полной реализации.
> Он создается наследованием от `abc.ABC`, а методы без реализации помечаются
> декоратором `abc.abstractmethod`. Экземпляр абстрактного класса создать
> нельзя. Дочерний класс обязан реализовать все абстрактные методы, иначе он
> тоже остается абстрактным. Ожидаемый API записан в коде и проверяется при
> создании объекта.

---

## 1. Абстракция в виде обычного класса

Абстракция геометрической фигуры — это объект с методом `get_area`, который не
принимает параметров и возвращает `float`. Чтобы функция `get_total_area` могла
указать эту абстракцию в аннотации, ее нужно записать в коде в виде типа.

Объявим базовый класс `Figure`, от которого будут наследоваться конкретные
фигуры. Реализации метода `get_area` в нем нет: способ вычисления площади
зависит от фигуры. Поэтому метод вызывает исключение `NotImplementedError`,
которое означает, что метод должен быть переопределен в дочернем классе:

```python
class Figure:
    def get_area(self) -> float:
        raise NotImplementedError("method get_area is not implemented")
```

Такой класс описывает имя метода, его параметры и тип результата. Пусть теперь
автор круга унаследовал класс от `Figure`, но назвал метод вычисления площади по-другому:

```python
import math


class Circle(Figure):
    def __init__(self, radius: float) -> None:
        self.radius = radius

    def calculate_area(self) -> float:
        return math.pi * self.radius ** 2


circle = Circle(2)                # ошибки нет
print(get_total_area([circle]))
# NotImplementedError: method get_area is not implemented
```

Класс `Circle` унаследовал метод `get_area` от `Figure` и не переопределил его.
Объект создается без ошибок, но использование этого объекта в функции
`get_total_area` по-прежнему приводит к исключению. Кроме того, ничто не мешает
создать экземпляр самого класса `Figure`, хотя вызов его метода `get_area`
всегда завершается исключением.

Таким образом, класс `Figure` указывает, что у фигуры должен быть метод
`get_area`, но Python не проверяет, переопределил ли его дочерний класс.
Требуется, чтобы такая проверка выполнялась при создании объекта: если метод
`get_area` не переопределен, объект не должен создаваться.

Также нужно запретить создание экземпляров самого класса `Figure`. Это
абстракция, у которой нет конкретной реализации. Ее экземпляры не имеют смысла,
так как их нельзя полноценно использовать там, где требуется фигура, например в
функции `get_total_area`.

---

## 2. Абстрактный класс и модуль abc

Оба требования выполняются, если запретить создание экземпляров любого класса,
в котором метод `get_area` не реализован. Для этого Python должен отличать
метод, который только описывает API, от метода с реализацией.

Метод, для которого в базовом классе объявлены имя и сигнатура, а реализацию
обязан задать дочерний класс, называется **абстрактным методом (abstract
method)**. Класс, в котором есть хотя бы один нереализованный абстрактный
метод, называется **абстрактным классом (abstract class)**. Создать экземпляр
такого класса нельзя.

В нашем примере `get_area` должен быть абстрактным методом, а `Figure` —
абстрактным классом. Тогда нельзя будет создать ни экземпляр `Figure`, ни
экземпляр дочернего класса, в котором `get_area` не реализован.

Модуль **`abc`** (abstract base classes) содержит средства для объявления
абстрактных классов и методов:

- **`ABC`** — базовый класс, от которого наследуются абстрактные классы.
- **`abstractmethod`** — декоратор, помечающий метод как абстрактный.

Опишем ту же абстракцию фигуры средствами этого модуля:

```python
from abc import ABC, abstractmethod


class Figure(ABC):
    @abstractmethod
    def get_area(self) -> float:
        ...
```

Реализации у абстрактного метода `get_area` нет, поэтому вместо тела
используется многоточие `...`. Класс `Figure` описывает API фигуры:

- Метод называется `get_area`.
- Метод не принимает параметров, кроме `self`.
- Метод возвращает значение типа `float`.

---

## 3. Экземпляр абстрактного класса создать нельзя

Интерпретатор запрещает создавать экземпляры класса, у которого остались
нереализованные абстрактные методы:

```python
figure = Figure()
# TypeError: Can't instantiate abstract class Figure without an implementation for abstract method 'get_area'
```

Абстрактный класс предназначен только для наследования. Он задает API, а
реализуют его дочерние классы.

---

## 4. Реализация в дочерних классах

Чтобы можно было создавать экземпляры дочернего класса, он обязан реализовать
все абстрактные методы родителя:

```python
class Square(Figure):
    def __init__(self, side: float) -> None:
        self.side = side

    def get_area(self) -> float:
        return self.side * self.side


class Triangle(Figure):
    def __init__(self, base: float, height: float) -> None:
        self.base = base
        self.height = height

    def get_area(self) -> float:
        return self.base * self.height / 2


square = Square(3)
print(square.get_area())               # 9
print(isinstance(square, Figure))      # True
print(issubclass(Triangle, Figure))    # True
```

Экземпляры `Square` и `Triangle` создаются обычным образом. Каждый из них
является также экземпляром `Figure`, как при любом наследовании.

---

## 5. Дочерний класс с нереализованным абстрактным методом

Вернемся к классу `Circle` с методом `calculate_area` из раздела 1. Теперь он
наследуется от абстрактного класса `Figure`:

```python
import math


class Circle(Figure):
    def __init__(self, radius: float) -> None:
        self.radius = radius

    def calculate_area(self) -> float:
        return math.pi * self.radius ** 2


circle = Circle(2)
# TypeError: Can't instantiate abstract class Circle without an implementation for abstract method 'get_area'
```

Абстрактный метод `get_area` не реализован, поэтому `Circle` тоже остался
абстрактным. Ошибка возникает **при создании объекта**, в коде автора класса, а
не в глубине стороннего кода. Сообщение содержит имя нереализованного метода.
Читать тело функции `get_total_area` для этого не требуется: достаточно
знать, что `Circle` наследуется от `Figure`.

Переименуем метод:

```python
class Circle(Figure):
    def __init__(self, radius: float) -> None:
        self.radius = radius

    def get_area(self) -> float:
        return math.pi * self.radius ** 2


circle = Circle(2)
print(round(circle.get_area(), 2))  # 12.57
```

Если в абстрактном классе несколько абстрактных методов, дочерний класс
обязан реализовать каждый из них. Достаточно оставить хотя бы один
нереализованным, и экземпляр создать не удастся.

---

## 6. Функция, зависящая от абстракции

Теперь функция может указать в сигнатуре, какие объекты она принимает:

```python
def get_total_area(figures: list[Figure]) -> float:
    total_area = 0.0

    for figure in figures:
        total_area += figure.get_area()
    return total_area


figures: list[Figure] = [Square(3), Triangle(4, 5), Circle(2)]
print(round(get_total_area(figures), 2))  # 31.57
```

Аннотация `list[Figure]` заменила `list[Any]` и описывает ожидаемый API.
Пользователь функции видит, что на вход необходимо передавать объекты,
реализующие интерфейс `Figure`. Анализатор типов, например `mypy`, проверит,
что в функцию передаются именно такие объекты.

Таким образом, абстрактный класс решает проблему из первого конспекта:

- Ожидаемый API записан в коде.
- Автор класса видит API и реализует его.
- Ошибка обнаруживается в момент создания объекта.

---

## 7. Абстрактный класс с реализованными методами

В абстрактном классе могут быть и обычные методы. Они наследуются всеми
дочерними классами и могут пользоваться абстрактными методами:

```python
class Figure(ABC):
    @abstractmethod
    def get_area(self) -> float:
        ...

    def describe(self) -> str:
        return f"{type(self).__name__} with area {self.get_area():.2f}"


class Square(Figure):
    def __init__(self, side: float) -> None:
        self.side = side

    def get_area(self) -> float:
        return self.side * self.side


print(Square(3).describe())  # Square with area 9.00
```

Метод `describe` реализован один раз и работает для любой фигуры. Конкретная
реализация `get_area` определяется дочерним классом.

---

## Вывод

- Обычный базовый класс с `NotImplementedError` описывает API, но не проверяет
  реализацию при создании объекта.
- **Абстрактный класс** описывает API без реализации. Он наследуется от
  `abc.ABC`, а методы без реализации помечаются `@abstractmethod`.
- Экземпляр абстрактного класса создать нельзя: возникает `TypeError`.
- Дочерний класс обязан реализовать **все** абстрактные методы. Иначе он
  остается абстрактным.
- Ошибка возникает при создании объекта и содержит имена нереализованных
  методов.
- Функция может указать абстрактный класс в аннотации и зависеть от
  абстракции, а не от конкретных классов.
- Абстрактный класс может содержать и обычные методы.

---

## Источники

- [Python documentation. abc — Abstract Base Classes](https://docs.python.org/3/library/abc.html).
- [PEP 3119 — Introducing Abstract Base Classes](https://peps.python.org/pep-3119/).
- [Python documentation. Built-in Exceptions — NotImplementedError](https://docs.python.org/3/library/exceptions.html#NotImplementedError).
