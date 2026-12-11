# Служебные объекты модуля и from ... import *

> **Главная мысль.** Имя с префиксом `_` объявляет объект модуля **служебным**.
> Это соглашение: явный импорт такого имени работает. Конструкция
> `from mod import *` по умолчанию пропускает служебные имена. Список
> `__all__` явно задает, какие имена она импортирует. Использовать
> `from mod import *` в программах не следует: по коду нельзя определить, какие
> имена появились и откуда.

---

## 1. Служебные объекты модуля

[Соглашения об именовании](../../lesson11/conspects/02-encapsulation.md)
действуют и для модулей. Имя с одним подчеркиванием относится к деталям
реализации модуля. Объекты, определенные в модуле без такого префикса,
образуют его публичный интерфейс.

```python
# report.py
import math

DEFAULT_TITLE = "Report"
_SEPARATOR = "-"


def build_report(total: float) -> str:
    return f"{DEFAULT_TITLE}\n{_make_line()}\n{math.ceil(total)}"


def _make_line() -> str:
    return _SEPARATOR * len(DEFAULT_TITLE)
```

Публичный интерфейс модуля `report` состоит из `DEFAULT_TITLE` и
`build_report`. Имя `math` не начинается с подчеркивания, но в интерфейс не
входит. По PEP8 имена, которые модуль импортировал для своей работы, относятся
к деталям реализации.

Интерпретатор не запрещает обращаться к служебным объектам:

```python
# main.py
import report
from report import _make_line

print(report._SEPARATOR)  # -
print(_make_line())       # ------
```

Такой код нарушает соглашение. Автор модуля может переименовать или удалить
служебный объект в любой версии.

---

## 2. from ... import *

Конструкция `from mod import *` связывает в текущем пространстве имен сразу
несколько имен модуля. Если в модуле не определен список `__all__`,
импортируются все имена, **не начинающиеся с `_`**:

```python
# main.py
from report import *

print(DEFAULT_TITLE)             # Report
print(build_report(9.5).upper())
print(math.pi)                   # 3.141592653589793
print(_make_line())
# NameError: name '_make_line' is not defined
```

Служебные имена `_SEPARATOR` и `_make_line` не импортированы. Имя `math`
импортировано, хотя не входит в интерфейс модуля `report`. Конструкция
`from mod import *` проверяет только первый символ имени. Она не отличает
объекты, определенные в модуле, от имен, которые модуль импортировал сам.

Конструкция допустима только на верхнем уровне модуля:

```python
def load_report() -> None:
    from report import *
# SyntaxError: import * only allowed at module level
```

---

## 3. Атрибут __all__

**`__all__`** — это список строк с именами, которые импортирует
`from mod import *`. Добавим его в модуль `report`:

```python
# report.py
import math

__all__ = ["DEFAULT_TITLE", "build_report"]

DEFAULT_TITLE = "Report"
_SEPARATOR = "-"


def build_report(total: float) -> str:
    return f"{DEFAULT_TITLE}\n{_make_line()}\n{math.ceil(total)}"


def _make_line() -> str:
    return _SEPARATOR * len(DEFAULT_TITLE)
```

```python
# main.py
from report import *

print(DEFAULT_TITLE)  # Report
print(math.pi)
# NameError: name 'math' is not defined
```

Если `__all__` определен, правило с подчеркиванием не применяется.
Импортируются ровно перечисленные имена:

- Публичное имя, не указанное в списке, не импортируется.
- Служебное имя, указанное в списке, импортируется.
- Имя из списка, которого нет в модуле, приводит к `AttributeError`.

`__all__` влияет **только** на `from mod import *`. Обращение `report.math` и
явный импорт `from report import _make_line` по-прежнему работают.

Список `__all__` также документирует публичный интерфейс модуля. Редакторы и
статические анализаторы учитывают его.

---

## 4. Проблемы from ... import *

### Имена перезаписываются без сообщений

Если два модуля содержат одинаковые имена, остается объект из последнего
импорта:

```python
from domestic_prices import *
from export_prices import *

print(get_final_price(100))  # 100.0
```

Изменение порядка строк изменяет результат программы.

Так же заменяются встроенные функции. В модуле `math` есть функция `pow`,
которая всегда возвращает `float` и принимает ровно два аргумента:

```python
print(pow(2, 3))     # 8
print(pow(2, 3, 5))  # 3

from math import *

print(pow(2, 3))     # 8.0
print(pow(2, 3, 5))
# TypeError: pow expected 2 arguments, got 3
```

### Происхождение имени неизвестно

```python
from domestic_prices import *
from report import *

print(build_report(get_final_price(100)))
```

По этому коду нельзя определить, в каком модуле определена каждая функция.
Читателю приходится открывать все импортированные модули.

### Набор имен не фиксирован

Новая версия модуля может добавить имя, которое совпадет с именем в вашей
программе. Поведение программы изменится, хотя ее код не менялся.

### Инструменты анализа не могут проверить имена

Редактор и статический анализатор не всегда могут определить, какие имена
появились после `*`. Поэтому они хуже находят опечатки и неопределенные имена.

### Что использовать вместо *

```python
# Явный список имен
from math import ceil, sqrt

# Импорт модуля
import math
```

PEP8 не рекомендует конструкцию `from mod import *`. Ее применяют в
интерактивном режиме, когда код не сохраняется.

---

## Вывод

- Префикс `_` объявляет объект модуля служебным, но не ограничивает доступ к
  нему.
- Без `__all__` конструкция `from mod import *` импортирует все имена, не
  начинающиеся с `_`, включая модули, импортированные в `mod`.
- Если `__all__` определен, `from mod import *` импортирует только
  перечисленные в нем имена.
- `from mod import *` делает поведение программы зависимым от полного набора
  имен чужого модуля, поэтому в программах следует импортировать модуль или
  перечислять имена явно.

---

## Источники

- [Python documentation. The Python Tutorial — Importing * From a Package](https://docs.python.org/3/tutorial/modules.html#importing-from-a-package).
- [Python documentation. The Python Language Reference — The import statement](https://docs.python.org/3/reference/simple_stmts.html#the-import-statement).
- [PEP 8 — Style Guide for Python Code. Public and Internal Interfaces](https://peps.python.org/pep-0008/#public-and-internal-interfaces).
