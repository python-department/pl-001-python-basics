# Протокол итератора

> **Главная мысль.** **Итератор** — объект, который выдает элементы по одному.
> **Протокол итератора** состоит из двух методов: `__next__` возвращает
> следующий элемент или возбуждает `StopIteration`, а `__iter__` возвращает
> сам итератор. Встроенные функции `iter` и `next` вызывают эти методы. Цикл
> `for` получает итератор через `iter` и вызывает `next`, пока не возникнет
> `StopIteration`. Итератор одноразовый: после исчерпания он больше не выдает
> элементов.

---

## 1. Что делает цикл for

Цикл `for` можно записать с помощью `while` и блока `try-except`, используя
функции `iter` и `next`:

```python
songs = ["Intro", "Verse"]
iterator = iter(songs)

while True:
    try:
        song = next(iterator)

    except StopIteration:
        break
    print(song)
```

Выполняются следующие шаги:

1. Вызов `iter(songs)` создает итератор.
2. Каждый вызов `next(iterator)` возвращает следующий элемент.
3. Когда элементы закончились, `next` возбуждает исключение `StopIteration`.
4. Цикл `for` перехватывает это исключение и завершается без ошибки.

`StopIteration` служит сигналом окончания последовательности и не
считается ошибкой.

---

## 2. Функции iter и next

Функция `iter(obj)` возвращает итератор для итерируемого объекта.
Функция `next(iterator)` возвращает очередной элемент:

```python
iterator = iter([10, 20])
print(next(iterator))  # 10
print(next(iterator))  # 20
print(next(iterator))
# StopIteration
```

Вторым аргументом `next` принимает значение по умолчанию. Если элементов
больше нет, функция возвращает его вместо исключения:

```python
iterator = iter([10])
print(next(iterator, "no more items"))  # 10
print(next(iterator, "no more items"))  # no more items
```

Исчерпанный итератор остается исчерпанным. Каждый следующий вызов `next`
снова возбуждает `StopIteration`. Чтобы перебрать элементы заново, нужно
получить новый итератор вызовом `iter`.

Функции вызывают специальные методы: `iter(obj)` вызывает
`obj.__iter__()`, а `next(iterator)` вызывает `iterator.__next__()`.

---

## 3. Протокол итератора

Итератор — объект с двумя методами:

- `__next__` возвращает следующий элемент. Если элементов нет, метод
  возбуждает `StopIteration`.
- `__iter__` возвращает сам итератор: `return self`.

Метод `__iter__` нужен, чтобы итератор можно было использовать везде, где
ожидается итерируемый объект: в цикле `for`, в `list` и так далее. Итератор
сам является итерируемым объектом:

```python
numbers = [1, 2, 3]
iterator = iter(numbers)
print(iter(iterator) is iterator)  # True
print(iter(numbers) is numbers)    # False
```

Реализуем итератор, который отсчитывает числа от `start` до 1:

```python
from collections.abc import Iterator


class Countdown:
    def __init__(self, start: int) -> None:
        self._current = start

    def __iter__(self) -> Iterator[int]:
        return self

    def __next__(self) -> int:
        if self._current <= 0:
            raise StopIteration
        value = self._current
        self._current -= 1
        return value


countdown = Countdown(3)
print(next(countdown))  # 3
print(list(countdown))  # [2, 1]
print(list(countdown))  # []
```

Объект хранит текущее положение в атрибуте `_current`. Каждый вызов
`__next__` возвращает значение и сдвигает положение. Когда `_current`
достигает нуля, метод возбуждает `StopIteration`. Второй вызов `list`
возвращает пустой список: итератор уже исчерпан.

---

## 4. Итерируемый объект и итератор — разные объекты

Протокол итератора позволяет только получить следующий элемент. Метода для
возврата к началу перебора в нем нет. Поэтому итератор нельзя перебрать
повторно. Несколько циклов по одному итератору тоже не будут независимыми:
элемент, полученный в одном цикле, другому уже не достанется.

Рассмотрим вложенные циклы по одному итератору:

```python
countdown = Countdown(2)

for first in countdown:
    for second in countdown:
        print(first, second)
# 2 1
```

Внутренний цикл исчерпывает итератор, поэтому внешний цикл тоже завершается
после первой итерации. Для итерируемого объекта вложенные циклы работают:
каждый `for` вызывает `iter(obj)` и получает **новый** итератор.

Чтобы `Playlist` из предыдущего конспекта вел себя так же, его перебор нужно
вынести в отдельный класс итератора:

```python
class PlaylistIterator:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs
        self._position = 0

    def __iter__(self) -> Iterator[str]:
        return self

    def __next__(self) -> str:
        if self._position >= len(self._songs):
            raise StopIteration
        song = self._songs[self._position]
        self._position += 1
        return song


class Playlist:
    def __init__(self, songs: list[str]) -> None:
        self._songs = songs

    def __iter__(self) -> Iterator[str]:
        return PlaylistIterator(self._songs)


playlist = Playlist(["Intro", "Verse"])

for first in playlist:
    for second in playlist:
        print(first, second)
# Intro Intro
# Intro Verse
# Verse Intro
# Verse Verse
```

Различия сведены в таблицу:

| | Итерируемый объект | Итератор |
|---|---|---|
| Методы | `__iter__` | `__iter__` и `__next__` |
| Что возвращает `__iter__` | Новый итератор | Сам объект |
| Хранит состояние перебора | Нет | Да |
| Можно перебрать повторно | Да | Нет |

Список, кортеж, словарь, строка и `Playlist` — итерируемые объекты, а не
итераторы. Результат `iter` для них — итератор:

```python
print(type([1, 2]))            # <class 'list'>
print(type(iter([1, 2])))      # <class 'list_iterator'>
```

---

## 5. Протокол Iterator

Протокол итератора описан классом `Iterator` из модуля `collections.abc`. Он
требует методы `__next__` и `__iter__`. Каждый итератор является
итерируемым объектом, но не наоборот:

```python
from collections.abc import Iterable, Iterator

print(isinstance(Countdown(3), Iterator))         # True
print(isinstance(Countdown(3), Iterable))         # True
print(isinstance(Playlist(["Intro"]), Iterator))  # False
print(isinstance(Playlist(["Intro"]), Iterable))  # True
```

Функция, которая вызывает `next`, должна принимать итератор. Список для нее
не подходит:

```python
def take_first(iterator: Iterator[str]) -> str:
    return next(iterator)


print(take_first(iter(["Intro", "Verse"])))  # Intro
print(take_first(["Intro", "Verse"]))
# TypeError: 'list' object is not an iterator
```

`mypy` сообщает об этой ошибке до запуска программы.

---

## Вывод

- **Итератор** выдает элементы по одному. Его протокол — методы `__next__` и
  `__iter__`, причем `__iter__` возвращает `self`.
- `next(iterator)` вызывает `__next__`. Когда элементов нет, возбуждается
  `StopIteration`. Вторым аргументом `next` можно задать значение по
  умолчанию.
- Цикл `for` вызывает `iter` один раз, а затем вызывает `next` до
  `StopIteration`.
- Итератор хранит состояние перебора и является одноразовым. Итерируемый
  объект при каждом вызове `iter` создает новый итератор.
- Любой итератор является итерируемым объектом. Обратное неверно.
- Протоколы описаны в `collections.abc.Iterator` и `collections.abc.Iterable`.

---

## Источники

- [Python documentation. Built-in Functions — next](https://docs.python.org/3/library/functions.html#next).
- [Python documentation. Built-in Functions — iter](https://docs.python.org/3/library/functions.html#iter).
- [Python documentation. Built-in Types — Iterator Types](https://docs.python.org/3/library/stdtypes.html#iterator-types).
- [Python documentation. Built-in Exceptions — StopIteration](https://docs.python.org/3/library/exceptions.html#StopIteration).
- [Python documentation. Glossary — iterator](https://docs.python.org/3/glossary.html#term-iterator).
