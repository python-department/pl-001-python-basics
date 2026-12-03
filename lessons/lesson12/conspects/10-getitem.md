# Метод __getitem__

> **Главная мысль.** Выражение `obj[key]` вызывает метод
> `type(obj).__getitem__(obj, key)`. Ключом может быть любой объект, в том
> числе `None`, список или функция. Какие ключи поддерживать, решает класс.
> Если ключа с указанным значением нет, методу следует возбуждать `IndexError`
> (последовательности) или `KeyError` (отображения). Класс, в котором есть
> `__getitem__`, но нет `__iter__`, поддерживает итерирование по устаревшему
> протоколу: `__getitem__` вызывается с индексами 0, 1, 2 и так далее до
> `IndexError`. Поэтому класс, в котором ключи не являются последовательными
> целыми числами, для реализации итерируемости должен определять `__iter__`
> явно.

---

## 1. Чтение элемента

Рассмотрим `Playlist`, который является коллекцией. Получить песню по ее
индексу в списке можно только через специально написанный метод `get_song`:

```python
from collections.abc import Iterator


class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __contains__(self, item: object) -> bool:
        return item in self._songs

    def __iter__(self) -> Iterator[str]:
        return iter(self._songs)

    def __len__(self) -> int:
        return len(self._songs)

    def get_song(self, index: int) -> str:
        return self._songs[index]


playlist = Playlist(["Intro", "Verse", "Chorus"])
print(playlist.get_song(1))  # Verse
print(playlist[1])
# TypeError: 'Playlist' object is not subscriptable
```

Квадратные скобки у списков, словарей, строк и кортежей работают единообразно.
Для собственного класса нужно определить метод `__getitem__`. Выражение
`obj[key]` вызывает `type(obj).__getitem__(obj, key)`:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __getitem__(self, index: int) -> str:
        return self._songs[index]


playlist = Playlist(["Intro", "Verse", "Chorus"])
print(playlist[1])   # Verse
print(playlist[-1])  # Chorus
```

Метод передает индекс списку `_songs`, поэтому отрицательные индексы
работают так же, как у списка. Если индекс выходит за границы, список
возбуждает `IndexError`, и метод `__getitem__` не обрабатывает это исключение:

```python
print(playlist[10])
# IndexError: list index out of range
```

### Что передается в метод

Квадратные скобки принимают любое выражение. Метод получает его значение
как параметр `key`:

```python
class Probe:
    def __getitem__(self, key: object) -> None:
        print(key)


probe = Probe()
probe[5]       # 5
probe["name"]  # name
probe[1:3]     # slice(1, 3, None)
probe[1, 2]    # (1, 2)
probe[None]    # None
probe[[1, 2]]  # [1, 2]
probe[print]   # <built-in function print>
```

Запись `1:3` преобразуется в объект типа `slice`, а запись `1, 2` — в
кортеж. Класс сам решает, какие ключи он поддерживает. Например, `dict` не
принимает список в качестве ключа, так как список не является хешируемым, а
`Probe` принимает.

### Исключения

По соглашению классы сообщают об отсутствии элемента так:

| Исключение | Когда возбуждается | Примеры |
|---|---|---|
| `IndexError` | Индекс вне диапазона | `list`, `tuple`, `str`, `range` |
| `KeyError` | Ключ отсутствует | `dict` |

---

## 2. Перебор через __getitem__

Если в классе нет `__iter__`, но есть `__getitem__`, функция `iter` все равно
создает итератор. Этот итератор вызывает `__getitem__` с индексами 0, 1, 2 и
так далее. Когда возникает исключение `IndexError`, оно трактуется как конец
последовательности:

```python
class Letters:
    def __getitem__(self, index: int) -> str:
        print(f"index {index}")

        if index >= 3:
            raise IndexError
        return "abc"[index]


letters_iterator = iter(Letters())
print(next(letters_iterator))
# index 0
# a
print(next(letters_iterator))
# index 1
# b
print(next(letters_iterator))
# index 2
# c
print(next(letters_iterator))
# index 3
# StopIteration
```

Цикл `for` получает итератор вызовом `iter`, поэтому перебирает такой объект
описанным способом:

```python
for letter in Letters():
    print(letter)
# index 0
# a
# index 1
# b
# index 2
# c
# index 3
```

Это устаревший способ. Класс, у которого есть только `__getitem__`, не
соответствует протоколу `Iterable`, и `mypy` его отвергает:

```python
from collections.abc import Iterable

print(isinstance(Letters(), Iterable))  # False
```

Надежнее определить `__iter__` явно.

---

## 3. KeyError и итерируемость

Для отображений описанный выше механизм не подходит. Рассмотрим класс
настроек, в котором ключи — строки:

```python
class Settings:
    def __init__(self) -> None:
        self._values = {"theme": "dark", "language": "en"}

    def __getitem__(self, key: str) -> str:
        return self._values[key]


settings = Settings()
print(settings["theme"])  # dark
print(settings["color"])
# KeyError: 'color'
```

Метод `__getitem__` определен, поэтому `iter(settings)` создает итератор без
ошибки. Однако при переборе итератор вызывает `settings[0]`, затем
`settings[1]` и так далее:

```python
for key in settings:
    print(key)
# KeyError: 0
```

В словаре нет ключа `0`, поэтому `self._values[0]` возбуждает `KeyError`.
Перебор по устаревшему протоколу завершается только на `IndexError`.
`KeyError` он не обрабатывает: исключение распространяется в вызывающий
код, и перебор прерывается ошибкой.

Если бы среди ключей оказались целые числа `0`, `1`, `2`, перебор вернул бы
не ключи, а значения, и закончился бы ошибкой на первом отсутствующем числе.

| Исключение из `__getitem__` | Результат при переборе |
|---|---|
| `IndexError` | Конец перебора |
| `KeyError` | Исключение прерывает перебор |

Поэтому класс, в котором `__getitem__` принимает ключи, а не последовательные
индексы, для реализации итерируемости должен определять `__iter__` явно. По
соглашению отображения перебирают ключи:

```python
class Settings:
    def __init__(self) -> None:
        self._values = {"theme": "dark", "language": "en"}

    def __getitem__(self, key: str) -> str:
        return self._values[key]

    def __iter__(self) -> Iterator[str]:
        return iter(self._values)


settings = Settings()

for key in settings:
    print(key, settings[key])
# theme dark
# language en
```

Теперь функция `iter` вызывает `__iter__`, поэтому цикл `for` перебирает ключи.

---

## Вывод

- `obj[key]` вызывает `type(obj).__getitem__(obj, key)`. В качестве `key`
  передается любой объект, в том числе `slice` и кортеж.
- Об отсутствии элемента следует сообщать исключением: `IndexError` для
  индексов, `KeyError` для ключей.
- Если нет `__iter__`, но есть `__getitem__`, функция `iter` создает итератор,
  который вызывает `__getitem__` с индексами 0, 1, 2 и так далее до
  `IndexError`. Это устаревший протокол итерирования. Если класс должен быть
  итерируемым, в нем стоит определять `__iter__`.
- При итерировании по устаревшему протоколу исключение `KeyError` не считается
  концом перебора и распространяется в вызывающий код. Классы с ключами, не
  являющимися последовательными индексами, для реализации итерируемости должны
  определять `__iter__` явно.
- Наличие `__getitem__` не делает класс соответствующим протоколу
  `Iterable`.

---

## Источники

- [Python documentation. Data model — object.\_\_getitem\_\_](https://docs.python.org/3/reference/datamodel.html#object.__getitem__).
- [Python documentation. Built-in Functions — iter](https://docs.python.org/3/library/functions.html#iter).
- [Python documentation. Built-in Exceptions — IndexError and KeyError](https://docs.python.org/3/library/exceptions.html#IndexError).
