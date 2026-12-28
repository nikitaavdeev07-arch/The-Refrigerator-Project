# Холодильник

Финальный проект спринта «Основы Python» в Яндекс Практикуме.

«Холодильник» ведёт учёт продуктов по партиям. Если купить молоко дважды, у каждой партии будет своё количество и свой срок годности. Программа умеет находить продукты по части названия, суммировать остатки и показывать, у каких партий подходит срок годности.

## Как хранятся продукты

Холодильник представлен словарём `goods`. Ключ — название продукта, значение — список его партий. В каждой партии количество хранится как `Decimal`, а срок годности — как `datetime.date` или `None`. При добавлении партии дата передаётся строкой в формате `ГГГГ-ММ-ДД`.

## Функции

| Функция | Что делает |
| --- | --- |
| `add(items, title, amount, expiration_date=None)` | Добавляет партию по названию, количеству и необязательной дате. |
| `add_by_note(items, note)` | Добавляет партию из строки, например `Овсяное молоко 1.5`. |
| `find(items, needle)` | Возвращает названия продуктов, содержащие заданный текст, без учёта регистра. |
| `get_amount(items, needle)` | Суммирует количество по всем партиям найденных продуктов. |
| `get_expired(items, in_advance_days=0)` | Возвращает пары «название, количество» для партий со сроком годности до сегодняшнего дня включительно. Параметр `in_advance_days` сдвигает дату проверки вперёд. |

## Пример из Яндекс Практикума

```python
from datetime import datetime, timedelta, date
from decimal import Decimal
from collections import defaultdict

DATE_FORMAT = '%Y-%m-%d'

def add(items, title, amount, expiration_date=None):
    if title not in items:
        items[title] = []

    exp_date = None
    if isinstance(expiration_date, str):
        exp_date = datetime.strptime(expiration_date, DATE_FORMAT).date()
    elif isinstance(expiration_date, date):
        exp_date = expiration_date

    items[title].append({
        'amount': amount,
        'expiration_date': exp_date
    })


def add_by_note(items, note):
    parts = note.strip().split()
    if len(parts) < 2:
        raise ValueError("Некорректная заметка: должно быть хотя бы название и количество")

    last = parts[-1]
    expiration_date = None

    try:
        expiration_date = datetime.strptime(last, DATE_FORMAT).date()
        amount_str = parts[-2]
        title_parts = parts[:-2]
    except ValueError:
        amount_str = last
        title_parts = parts[:-1]

    if not title_parts:
        raise ValueError("Название продукта не найдено")

    title = " ".join(title_parts)
    amount = Decimal(amount_str)

    add(items, title, amount, expiration_date)


def find(items, needle):
    needle_lower = needle.lower()
    result = []
    for title in items.keys():
        if needle_lower in title.lower():
            result.append(title)
    return result


def get_amount(items, needle):
    titles = find(items, needle)
    total = Decimal(0)
    for title in titles:
        for batch in items[title]:
            total += batch['amount']
    return total


def get_expired(items, in_advance_days=0):
    """
    Возвращает список кортежей (title, total_amount) для товаров,
    срок годности которых истёк или истекает в указанный горизонт.

    Логика:
      - Если in_advance_days == 0: просрочено, если expiration_date <= today
      - Если in_advance_days > 0: «почти просрочено», если expiration_date <= today + in_advance_days

    Результат: список кортежей из 2 элементов: (название, суммарное количество).
    """
    today = date.today()
    threshold = today + timedelta(days=in_advance_days)

    amounts_by_title = defaultdict(Decimal)

    for title, batches in items.items():
        for batch in batches:
            exp_date = batch['expiration_date']
            if exp_date is None:
                continue

            if exp_date <= threshold:
                amounts_by_title[title] += batch['amount']

    return [(title, amount) for title, amount in amounts_by_title.items()]
```
![Скриншот выполнения спринта](yandex.PNG)

*Скриншот выполнения спринта «Основы Python».*

