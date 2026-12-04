# Протокол итерируемого объекта

> **Главная мысль.** **Итерируемый объект** — это объект, у которого реализован
> специальный метод `__iter__`. Поэтому его можно использовать в цикле `for` и
> получать элементы по одному. **Протокол итерируемого объекта** состоит из
> метода `__iter__`, который возвращает итератор. Функция `iter(obj)` вызывает
> этот метод. Если в классе нет `__contains__`, оператор `in` перебирает
> элементы через `__iter__`. Поэтому итерируемый объект поддерживает `in`, но
> объект с `__contains__` не обязан быть итерируемым.

---

## 1. Перебор элементов пользовательского класса

Цикл `for` перебирает элементы списков, строк, словарей, множеств и
других объектов. Рассмотрим собственный класс, хранящий список песен:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def get_songs(self) -> list[str]:
        return self._songs


playlist = Playlist(["Intro", "Verse", "Chorus"])

for song in playlist.get_songs():
    print(song)

for song in playlist:
    print(song)
# TypeError: 'Playlist' object is not iterable
```

Перебрать песни можно только через метод `get_songs`. Это имеет два
недостатка:

- Имя метода выбирает автор класса. В другом классе он будет называться
  иначе, поэтому функция, перебирающая элементы, не может работать с обоими
  классами одинаково.
- Метод возвращает внутренний список, и вызывающий код может его изменить.

---

## 2. Метод __iter__

Когда интерпретатор встречает конструкцию `for item in obj`, он вызывает
функцию `iter(obj)`. Функция `iter` вызывает метод `type(obj).__iter__(obj)`.
Этот метод должен вернуть **итератор** — объект, который выдает элементы по
одному. С помощью `iter` итератор можно получить для любого объекта, который
реализует протокол итерируемого объекта, то есть имеет метод `__iter__`. Такие
объекты называются **итерируемыми**. Например, список является итерируемым
объектом:

```python
iterator = iter([10, 20, 30])
print(type(iterator))  # <class 'list_iterator'>
```

Добавим в `Playlist` метод `__iter__`. Он возвращает итератор по внутреннему
списку:

```python
from collections.abc import Iterator


class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __iter__(self) -> Iterator[str]:
        return iter(self._songs)


playlist = Playlist(["Intro", "Verse", "Chorus"])

for song in playlist:
    print(song)
# Intro
# Verse
# Chorus
```

Если у объекта нет метода `__iter__`, вызов `iter` завершается ошибкой:

```python
iter(42)
# TypeError: 'int' object is not iterable
```

Метод `__iter__` должен возвращать именно итератор. Список итератором не
является, поэтому такая реализация неверна:

```python
class BrokenPlaylist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __iter__(self) -> list[str]:
        return self._songs


for song in BrokenPlaylist(["Intro", "Verse"]):
    print(song)
# TypeError: BrokenPlaylist.__iter__() must return an iterator, not list
```

Список можно перебирать, но сам он не является итератором. Итератор
получается из списка вызовом `iter`.

Метод `__iter__` используют не только циклы `for`. Все следующие операции
перебирают элементы через один и тот же метод:

```python
print(list(playlist))            # ['Intro', 'Verse', 'Chorus']
print(sorted(playlist))          # ['Chorus', 'Intro', 'Verse']
print(", ".join(playlist))       # Intro, Verse, Chorus
print(max(playlist))             # Verse
first, second, third = playlist
print(second)                    # Verse
```

Один метод `__iter__` обеспечивает работу со всеми встроенными функциями и
конструкциями, которые принимают итерируемые объекты.

---

## 3. Протокол Iterable

Протокол итерируемого объекта описан классом `Iterable` из модуля
`collections.abc`. Он содержит метод `__iter__`. Функция, которой нужно
только перебрать элементы, принимает любой итерируемый объект:

```python
from collections.abc import Iterable


def print_all(items: Iterable[str]) -> None:
    for item in items:
        print(item)


print_all(["a", "b"])        # список
print_all(("a", "b"))        # кортеж
print_all({"a": 1, "b": 2})  # словарь: перебираются ключи
print_all("ab")              # строка: перебираются символы
print_all(playlist)          # Playlist
```

Параметр `items` аннотирован как `Iterable[str]`, а не как `list[str]`. Функция
использует только перебор, и это требование записано в аннотации. Любой
класс с подходящим методом `__iter__` соответствует протоколу без
наследования:

```python
print(isinstance(playlist, Iterable))  # True
```

---

## 4. Связь __iter__ и __contains__

В классе `Playlist` метод `__contains__` не определен. Тем не менее оператор
`in` работает:

```python
print("Verse" in playlist)   # True
print("Bridge" in playlist)  # False
```

Правило таково: если у объекта нет метода `__contains__`, оператор `in`
перебирает его элементы через `__iter__` и сравнивает каждый с искомым
значением. Это равносильно функции:

```python
def contains_by_iteration(items: Iterable[object], value: object) -> bool:
    for item in items:
        if item is value or item == value:
            return True
    return False


print(contains_by_iteration(playlist, "Verse"))  # True
```

Если в классе определены оба метода, оператор `in` использует `__contains__`:

```python
class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __iter__(self) -> Iterator[str]:
        return iter(self._songs)

    def __contains__(self, item: object) -> bool:
        print("__contains__ is called")
        return item in self._songs


playlist = Playlist(["Intro", "Verse", "Chorus"])
print("Verse" in playlist)
# __contains__ is called
# True
```

Определять `__contains__` при наличии `__iter__` нужно, когда проверку
можно выполнить быстрее перебора. Например, множество и словарь находят
элемент по хешу, а `range` вычисляет ответ по границам, не перебирая числа.

Обратная связь не работает: наличие `__contains__` не делает объект
итерируемым. Класс `Interval` из [конспекта о протоколе контейнера](05-container-protocol.md)
поддерживает `in`, но не поддерживает перебор:

```python
interval = Interval(1, 5)
print(3 in interval)  # True

for value in interval:
    print(value)
# TypeError: 'Interval' object is not iterable
```

Сводка:

| Определено | `in` | `for` |
|---|---|---|
| Только `__contains__` | Работает через `__contains__` | Не работает |
| Только `__iter__` | Работает через перебор | Работает |
| `__contains__` и `__iter__` | Работает через `__contains__` | Работает |

Протокол `Container` требует именно метода `__contains__`. Поэтому для
объекта, у которого есть только `__iter__`, `isinstance(obj, Container)`
возвращает `False`, хотя оператор `in` для него работает.

---

## Вывод

- Цикл `for`, а также `list`, `sorted`, `max`, `join` и распаковка получают
  элементы через функцию `iter`. Функция `iter(obj)` вызывает метод
  `__iter__`.
- **Протокол итерируемого объекта** — метод `__iter__`, возвращающий
  итератор. Протокол описан в `collections.abc.Iterable`.
- Функции, которым нужен только перебор, следует аннотировать как
  `Iterable[T]`, а не как конкретный тип.
- Если нет `__contains__`, оператор `in` перебирает элементы через
  `__iter__`. Если есть, используется `__contains__`.
- Наличие `__contains__` не делает объект итерируемым.

---

## Источники

- [Python documentation. Built-in Functions — iter](https://docs.python.org/3/library/functions.html#iter).
- [Python documentation. Data model — object.\_\_iter\_\_](https://docs.python.org/3/reference/datamodel.html#object.__iter__).
- [Python documentation. Glossary — iterable](https://docs.python.org/3/glossary.html#term-iterable).
- [Python documentation. Expressions — Membership test operations](https://docs.python.org/3/reference/expressions.html#membership-test-operations).
