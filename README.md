# Отчёт кафе — Python CLI

Учебное консольное приложение для формирования отчета по выручке кафе за смену. Оно читает CSV-файл с заказами, суммирует выручку по официантам и печатает таблицу с итогом.

## Что демонстрирует проект

- Разделение предметной области, прикладных сервисов и интерфейса.
- Работа с CSV и корректное суммирование денег в целых копейках.
- Валидация и форматирование данных; формирование отчета.
- Unit-тесты pytest, проверка типов mypy и Ruff с Google-style docstrings.
- Документация Sphinx; GitHub Actions для сборки и публикации документации.

## Быстрый старт

```bash
git clone https://github.com/Vegas30/otchet-kafe-start.git
cd otchet-kafe-start
python -m venv .venv
```

Активируйте окружение (PowerShell: `.venv\Scripts\Activate.ps1`; Linux/macOS: `source .venv/bin/activate`), затем выполните:

```bash
python -m pip install -r requirements.txt
python main.py
```

Программа использует учебный файл `data/smena.csv`. На демонстрационных данных ожидается отчёт по трём официантам с общим итогом 4 937,50 ₽.

## Проверки

```bash
python -m pytest -v
mypy app
ruff check app
```

Тесты находятся в `tests/`: расчет, форматирование, импорт и группировка заказов. Результат конкретного запуска следует проверять в своем окружении — приведенные команды не являются отчетом о прохождении тестов.

## Документация

```bash
python -m pip install -r docs/requirements.txt
python -m sphinx -b html docs/source docs/build/html
```

Откройте `docs/build/html/index.html`. Исходники: [руководство по использованию](docs/source/usage.rst) и [API-документация](docs/source/api/modules.rst).

## Структура

```text
app/domain/     модели заказа и смены
app/services/   импорт, расчеты, отчеты
app/utils/      дата и форматирование
app/ui/         консольное представление
data/           учебные данные
tests/          модульные тесты
docs/           документация Sphinx
```

Статус: учебный проект по документированию и проверке качества Python-кода.
