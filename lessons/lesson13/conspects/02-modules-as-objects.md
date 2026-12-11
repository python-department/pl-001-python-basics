# Модуль как объект

> **Главная мысль.** Модуль — это обычный объект Python типа `module`. Его
> можно присвоить переменной, сохранить в коллекции, передать в функцию и
> вернуть из функции. Объект модуля создается **во время выполнения
> программы**, в момент выполнения инструкции `import`.

---

## 1. Тип модуля

У модуля, как у любого объекта, есть идентичность и тип:

```python
import math
import types

print(math)                                # <module 'math' (built-in)>
print(type(math))                          # <class 'module'>
print(isinstance(math, types.ModuleType))  # True
```

Тип `module` доступен под именем `ModuleType` в модуле `types` стандартной
библиотеки. Это имя используют в аннотациях типов.

Строковое представление модуля, созданного из файла, содержит путь к файлу:

```text
<module 'prices' from 'C:\\project\\prices.py'>
```

---

## 2. Модуль и переменные

Имя, указанное в `import`, — это обычная переменная, связанная с объектом
модуля. Тот же объект можно связать с другим именем:

```python
import math

geometry = math
print(geometry is math)   # True
print(geometry.sqrt(16))  # 4.0
```

Присваивание не создает копию модуля. Оба имени указывают на один объект.

---

## 3. Модули в коллекциях и аргументах функций

Подготовим два модуля с одинаковым набором имен и разной реализацией:

```python
# domestic_prices.py
TAX_RATE = 0.2


def get_final_price(price: int) -> float:
    return price * (1 + TAX_RATE)
```

```python
# export_prices.py
TAX_RATE = 0.0


def get_final_price(price: int) -> float:
    return price * (1 + TAX_RATE)
```

Модули можно хранить в списке или словаре:

```python
# main.py
import domestic_prices
import export_prices

pricing_modules = {
    "domestic": domestic_prices,
    "export": export_prices,
}

for market, pricing in pricing_modules.items():
    print(f"{market}: {pricing.get_final_price(100)}")
# domestic: 120.0
# export: 100.0
```

Объект модуля можно использовать в качестве аргумента функции:

```python
# main.py
import types

import domestic_prices
import export_prices


def print_price(pricing: types.ModuleType, price: int) -> None:
    print(pricing.get_final_price(price))


print_price(domestic_prices, 100)  # 120.0
print_price(export_prices, 100)    # 100.0
```

Функция `print_price` не зависит от конкретного модуля. Ей нужен объект с
атрибутом `get_final_price`.

---

## 4. Создание модуля во время выполнения

Инструкция `import` — это исполняемая инструкция. Она может находиться не
только в начале файла, но и внутри функции. Тогда модуль создается в момент
вызова, и функция может вернуть его вызывающему коду.

Добавим в начало файлов вывод сообщений, чтобы увидеть момент выполнения
модуля:

```python
# domestic_prices.py
print("Executing domestic_prices")
TAX_RATE = 0.2


def get_final_price(price: int) -> float:
    return price * (1 + TAX_RATE)
```

```python
# export_prices.py
print("Executing export_prices")
TAX_RATE = 0.0


def get_final_price(price: int) -> float:
    return price * (1 + TAX_RATE)
```

```python
# main.py
import types


def load_pricing(is_export: bool) -> types.ModuleType:
    if is_export:
        import export_prices
        return export_prices
    import domestic_prices
    return domestic_prices


print("Start")
pricing = load_pricing(is_export=True)
print(pricing.get_final_price(100))
print(load_pricing(is_export=True) is pricing)
```

```console
$ python main.py
Start
Executing export_prices
100.0
True
```

Из вывода следует:

- До вызова `load_pricing` ни один из модулей не создан.
- Создается только тот модуль, до инструкции `import` которого дошло
  выполнение. Модуль `domestic_prices` не выполнялся.
- Повторный вызов возвращает тот же объект. Код модуля второй раз не
  выполняется.

Имя, связанное инструкцией `import` внутри функции, является локальным. Вне
функции оно недоступно:

```python
def load_math() -> None:
    import math


load_math()
print(math.pi)
# NameError: name 'math' is not defined
```

Импорт внутри функции применяют редко: когда модуль нужен не при каждом
запуске или долго загружается. В остальных случаях все импорты располагают в
начале файла: так зависимости модуля видны сразу.

---

## Вывод

- Модули являются полноправными объектами, поэтому с ними допустимы те же
  действия, что и с другими объектами, например со списками.
- Функция, принимающая модуль, может работать с любым модулем, у которого есть
  нужные атрибуты.
- Объект модуля создается во время выполнения программы, когда выполняется
  инструкция `import`.
- Повторный импорт возвращает уже созданный объект и не выполняет код модуля
  заново.

---

## Источники

- [Python documentation. types — ModuleType](https://docs.python.org/3/library/types.html#types.ModuleType).
- [Python documentation. The Python Language Reference — Data model, Modules](https://docs.python.org/3/reference/datamodel.html#modules).
