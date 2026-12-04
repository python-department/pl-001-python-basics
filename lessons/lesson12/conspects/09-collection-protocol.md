# Протокол коллекции

> **Главная мысль.** **Протокол коллекции** — это объединение трех протоколов:
> контейнера (`__contains__`), итерируемого объекта (`__iter__`) и объекта с
> размером (`__len__`). Протокол описан в `collections.abc.Collection`. Он
> гарантирует три возможности: проверку принадлежности оператором `in`,
> перебор элементов и получение их количества. Доступа к элементу по индексу
> или ключу и изменения элементов протокол коллекции не требует.

---

## 1. Три протокола вместе

В предыдущих конспектах рассмотрены три протокола. Каждый из них требует один
метод:

| Протокол | Метод | Возможность |
|---|---|---|
| Контейнер (`Container`) | `__contains__` | Проверка принадлежности: оператор `in` |
| Итерируемый объект (`Iterable`) | `__iter__` | Перебор элементов: цикл `for`, `list`, `sorted` |
| Объект с размером (`Sized`) | `__len__` | Получение размера: функция `len`, проверка истинности |

**Коллекция (collection)** — объект, который поддерживает все три протокола.
Протокол описан классом `Collection` из модуля `collections.abc`.

Все встроенные структуры данных, которые хранят элементы, являются
коллекциями:

```python
from collections.abc import Collection

values = [[1, 2], (1, 2), {1, 2}, {1: 2}, "ab", range(2)]

for value in values:
    print(type(value).__name__, isinstance(value, Collection))
# list True
# tuple True
# set True
# dict True
# str True
# range True
```

Итератор коллекцией не является: протокол итератора не требует методов
`__len__` и `__contains__`. Оператор `in` с итератором работает: он получает
элементы по одному, пока не найдет искомый. Из-за особенностей итераторов
невозможно повторно проитерироваться по элементам, итерация по которым была
произведена во время поиска нужного элемента с помощью оператора `in`:

```python
numbers = iter([1, 2, 3])
print(isinstance(numbers, Collection))  # False
print(2 in numbers)                     # True
print(list(numbers))                    # [3]
```

---

## 2. Пользовательская коллекция

Определим в `Playlist` все три метода:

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


playlist = Playlist(["Intro", "Verse", "Chorus"])
print("Verse" in playlist)               # True
print(list(playlist))                    # ['Intro', 'Verse', 'Chorus']
print(len(playlist))                     # 3
print(isinstance(playlist, Collection))  # True
```

Класс не наследуется от `Collection`: наличия методов достаточно.

Если функция одновременно должна проверять принадлежность, перебирать элементы
и получать их количество, ее параметр аннотируют типом `Collection`:

```python
def describe(items: Collection[str], required: str) -> str:
    has_required = required in items
    return f"{len(items)} items, has {required}: {has_required}, sorted: {sorted(items)}"


print(describe(["b", "a"], "a"))     # 2 items, has a: True, sorted: ['a', 'b']
print(describe({"b", "a"}, "c"))     # 2 items, has c: False, sorted: ['a', 'b']
print(describe(playlist, "Verse"))   # 3 items, has Verse: True, sorted: ['Chorus', 'Intro', 'Verse']
```

Функция работает со списком, множеством и `Playlist`. Анализатор типов
`mypy` отвергает объект, у которого не хватает хотя бы одного из трех методов:

```python
class Interval:
    def __init__(self, start: int, stop: int) -> None:
        self.start = start
        self.stop = stop

    def __contains__(self, item: object) -> bool:
        return isinstance(item, int) and self.start <= item < self.stop


describe(Interval(1, 5), "a")
```

```
$ mypy example.py
example.py:18: error: Argument 1 to "describe" has incompatible type "Interval"; expected "Collection[str]"  [arg-type]
example.py:18: note: "Interval" is missing following "Collection" protocol members:
example.py:18: note:     __iter__, __len__
```

---

## 3. Чего протокол коллекции не требует

Протокол коллекции не включает доступ к элементу по индексу или ключу.
Множество — коллекция, но получить его элемент по индексу нельзя:

```python
numbers = {10, 20, 30}
print(len(numbers))   # 3
print(20 in numbers)  # True
print(numbers[0])
# TypeError: 'set' object is not subscriptable
```

Протокол также не включает изменение элементов: в нем нет методов добавления,
удаления и замены.

---

## Вывод

- **Протокол коллекции** объединяет протоколы контейнера, итерируемого
  объекта и объекта с размером: методы `__contains__`, `__iter__` и `__len__`.
- Протокол описан в `collections.abc.Collection`. Наследоваться от него не
  нужно.
- Все встроенные структуры данных, которые хранят элементы, — коллекции.
- Итератор коллекцией не является.
- Протокол коллекции не требует доступа к элементам по индексу или ключу и
  не предполагает изменения.

---

## Источники

- [Python documentation. collections.abc — Collection](https://docs.python.org/3/library/collections.abc.html#collections.abc.Collection).
- [Python documentation. collections.abc — Collections Abstract Base Classes](https://docs.python.org/3/library/collections.abc.html#collections-abstract-base-classes).
- [Python documentation. Built-in Types](https://docs.python.org/3/library/stdtypes.html).
