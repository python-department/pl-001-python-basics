# Метод __setitem__

> **Главная мысль.** Присваивание `obj[key] = value` вызывает метод
> `type(obj).__setitem__(obj, key, value)`. Метод ничего не возвращает и
> изменяет объект на месте. Составное присваивание `obj[key] += value`
> вызывает сначала `__getitem__`, а затем `__setitem__`. Класс без
> `__setitem__` не поддерживает присваивание по индексу или ключу.

---

## 1. Запись элемента

Класс `Playlist` с методом `__getitem__` позволяет читать песни по индексу,
но заменить песню присваиванием нельзя:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __getitem__(self, index: int) -> str:
        return self._songs[index]


playlist = Playlist(["Intro", "Verse", "Chorus"])
playlist[0] = "Overture"
# TypeError: 'Playlist' object does not support item assignment
```

Определим метод `__setitem__`. Инструкция `obj[key] = value` вызывает
`type(obj).__setitem__(obj, key, value)`:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __getitem__(self, index: int) -> str:
        return self._songs[index]

    def __setitem__(self, index: int, song: str) -> None:
        self._songs[index] = song


playlist = Playlist(["Intro", "Verse", "Chorus"])
playlist[0] = "Overture"
print(playlist[0])  # Overture
```

Метод `__setitem__` не возвращает значения: он изменяет объект. Поэтому
присваивание является инструкцией, а не выражением. Как и в `__getitem__`,
параметр с ключом может получать любой объект. Ошибки возбуждает список,
которому метод передает данные:

```python
playlist[10] = "Outro"
# IndexError: list assignment index out of range
```

У отображений присваивание по новому ключу добавляет элемент:

```python
class Settings:
    def __init__(self) -> None:
        self._values: dict[str, str] = {}

    def __getitem__(self, key: str) -> str:
        return self._values[key]

    def __setitem__(self, key: str, value: str) -> None:
        self._values[key] = value


settings = Settings()
settings["theme"] = "dark"
settings["theme"] = "light"
print(settings["theme"])  # light
```

---

## 2. Составное присваивание

Инструкция `obj[key] += value` выполняет два вызова. Сначала `__getitem__`
читает текущее значение, затем `__setitem__` записывает результат
операции. Для этого в классе должны быть определены оба метода:

```python
class Inventory:
    def __init__(self) -> None:
        self._quantities: dict[str, int] = {}

    def __getitem__(self, name: str) -> int:
        print(f"get {name}")
        return self._quantities[name]

    def __setitem__(self, name: str, quantity: int) -> None:
        print(f"set {name} {quantity}")
        self._quantities[name] = quantity


inventory = Inventory()
inventory["apple"] = 5
inventory["apple"] += 2
# set apple 5
# get apple
# set apple 7
```

Если ключа еще нет, `__getitem__` возбуждает `KeyError`, и запись не
происходит:

```python
inventory["pear"] += 1
# get pear
# KeyError: 'pear'
```

---

## 3. Изменяемые и неизменяемые объекты

Наличие `__setitem__` отличает изменяемую коллекцию от неизменяемой. У
`list` и `dict` метод определен, у `tuple` и `str` — нет. Поэтому
присваивание по индексу к ним неприменимо:

```python
coordinates = (1, 2)
coordinates[0] = 5
# TypeError: 'tuple' object does not support item assignment
```

```python
text = "abc"
text[0] = "x"
# TypeError: 'str' object does not support item assignment
```

Класс без `__setitem__` сообщает об этом тем же сообщением, что и в первом
примере этого конспекта.

---

## 4. Протокол записи по ключу

Как любой другой метод, `__setitem__` можно описать протоколом. Допустим,
функции нужно сбросить значения по набору строковых ключей. Ей не важен класс
объекта, но важно, чтобы он поддерживал запись целого числа по ключу типа
`str`:

```python
from typing import Protocol


class SupportsSetItem(Protocol):
    def __setitem__(self, key: str, value: int, /) -> None:
        ...


def reset_values(target: SupportsSetItem, keys: list[str]) -> None:
    for key in keys:
        target[key] = 0


counters = {"clicks": 5, "views": 7}
reset_values(counters, ["clicks", "views"])
print(counters)  # {'clicks': 0, 'views': 0}
```

У встроенных классов параметры метода `__setitem__` только позиционные,
поэтому в протоколе они объявлены так же.

Функция принимает словарь и любой пользовательский класс с подходящим методом
`__setitem__`. Для кортежа `mypy` сообщает об ошибке до запуска программы:

```
$ mypy example.py
example.py:20: error: Argument 1 to "reset_values" has incompatible type "tuple[int, int]"; expected "SupportsSetItem"  [arg-type]
```

---

## Вывод

- `obj[key] = value` вызывает `type(obj).__setitem__(obj, key, value)`.
  Метод изменяет объект и возвращает `None`.
- `obj[key] += value` вызывает `__getitem__`, а затем `__setitem__`.
  Нужны оба метода.
- Объект без `__setitem__` не поддерживает присваивание по индексу или ключу.
  Поэтому элементы `tuple` и `str` нельзя заменить.
- Протокол записи по ключу описывается так же, как и остальные: классом
  с методом `__setitem__`, наследующимся от `Protocol`.

---

## Источники

- [Python documentation. Data model — object.\_\_setitem\_\_](https://docs.python.org/3/reference/datamodel.html#object.__setitem__).
- [Python documentation. Data model — Emulating container types](https://docs.python.org/3/reference/datamodel.html#emulating-container-types).
- [Python documentation. Simple statements — Assignment statements](https://docs.python.org/3/reference/simple_stmts.html#assignment-statements).
