# Протокол объекта с размером

> **Главная мысль.** **Протокол объекта с размером** состоит из метода
> `__len__`, который возвращает количество элементов. Встроенная функция
> `len` вызывает его. Метод `__len__` участвует и в проверке истинности:
> если в классе нет метода `__bool__`, результат `bool(obj)` определяется
> тем, равен ли `len(obj)` нулю. Протокол описан в `collections.abc.Sized`.

---

## 1. Функция len и метод __len__

Функция `len` работает с разными встроенными типами:

```python
print(len([1, 2, 3]))    # 3
print(len("python"))     # 6
print(len({"a": 1}))     # 1
print(len(range(10)))    # 10
```

Класс `Playlist` из предыдущих конспектов размер сообщить не может:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def count(self) -> int:
        return len(self._songs)


playlist = Playlist(["Intro", "Verse", "Chorus"])
print(playlist.count())  # 3
print(len(playlist))
# TypeError: object of type 'Playlist' has no len()
```

Метод `count` назван автором класса произвольно, поэтому функция, которая
вызывает `len`, с `Playlist` не работает.

Выражение `len(obj)` вызывает метод `type(obj).__len__(obj)`:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __len__(self) -> int:
        return len(self._songs)


playlist = Playlist(["Intro", "Verse", "Chorus"])
print(len(playlist))  # 3
```

Метод `__len__` должен возвращать целое неотрицательное число. Иначе `len`
сообщает об ошибке:

```python
class NegativeSize:
    def __len__(self) -> int:
        return -1


print(len(NegativeSize()))
# ValueError: __len__() should return >= 0
```

```python
class FloatSize:
    def __len__(self) -> float:
        return 2.5


print(len(FloatSize()))
# TypeError: 'float' object cannot be interpreted as an integer
```

Размер не обязан храниться в объекте. Объект может вычислять его на основе
своего состояния при каждом вызове `len`.

---

## 2. Протокол Sized

Протокол объекта с размером описан классом `Sized` из модуля
`collections.abc`. Он содержит метод `__len__`:

```python
from collections.abc import Sized


def is_long(items: Sized, limit: int) -> bool:
    return len(items) > limit


print(is_long([1, 2, 3], 2))        # True
print(is_long("ab", 2))             # False
print(is_long(playlist, 2))         # True
print(isinstance(playlist, Sized))  # True
```

Функция `is_long` не знает, что именно ей передали. Ей нужно, чтобы
переданный объект определял метод `__len__`. Функция вызывает его через `len`
для определения длины, и аннотация `Sized` описывает именно это требование.

---

## 3. Связь __len__ и __bool__

Условные инструкции и операторы `not`, `and`, `or` преобразуют объект к
`bool`. Это называется **проверкой истинности (truth value testing)**.
Для встроенных коллекций результат известен: пустые коллекции ложны, а
непустые истинны.

```python
if []:
    print("not empty")

else:
    print("empty")
# empty
```

Результат `bool(obj)` определяется по следующим правилам:

1. Если в классе определен метод `__bool__`, вызывается он. Метод должен
   возвращать `bool`.
2. Иначе, если определен `__len__`, объект ложен, когда `len(obj)` равно
   нулю, и истинен в остальных случаях.
3. Иначе объект всегда истинен.

Класс `Playlist` без `__len__` и `__bool__` всегда истинен, даже когда пуст:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs


print(bool(Playlist([])))  # True
```

После добавления `__len__` результат выполнения `bool` зависит от результата
выполнения `len`:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __len__(self) -> int:
        return len(self._songs)


print(bool(Playlist([])))         # False
print(bool(Playlist(["Intro"])))  # True
playlist = Playlist([])

if not playlist:
    print("The playlist is empty")
# The playlist is empty
```

Метод `__bool__` определяют, когда истинность объекта не связана с
размером или должна определяться иначе:

```python
class Download:
    def __init__(self, progress: int) -> None:
        self.progress = progress

    def __bool__(self) -> bool:
        return self.progress == 100


print(bool(Download(40)))   # False
print(bool(Download(100)))  # True
```

Если определены оба метода, при проверке истинности используется
`__bool__`, а `len` по-прежнему возвращает результат `__len__`:

```python
class Folder:
    def __len__(self) -> int:
        return 0

    def __bool__(self) -> bool:
        return True


folder = Folder()
print(len(folder))   # 0
print(bool(folder))  # True
```

---

## Вывод

- Функция `len(obj)` вызывает метод `__len__`. Он должен возвращать целое
  неотрицательное число.
- **Протокол объекта с размером** — метод `__len__`. Протокол описан в
  `collections.abc.Sized`. Размер не обязан храниться в объекте.
- Проверка истинности использует `__bool__`. Если его нет, используется
  `__len__`, и объект ложен при нулевом размере. Если нет обоих методов,
  объект всегда истинен.
- Если определены оба метода, проверка истинности использует `__bool__`.

---

## Источники

- [Python documentation. Data model — object.\_\_len\_\_](https://docs.python.org/3/reference/datamodel.html#object.__len__).
- [Python documentation. Data model — object.\_\_bool\_\_](https://docs.python.org/3/reference/datamodel.html#object.__bool__).
- [Python documentation. Built-in Types — Truth Value Testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing).
- [Python documentation. collections.abc — Sized](https://docs.python.org/3/library/collections.abc.html#collections.abc.Sized).
