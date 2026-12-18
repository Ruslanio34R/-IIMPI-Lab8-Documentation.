# Руководство пользователя
Python 3.10+, терминал UTF-8, права записи в каталог запуска. Из корня репозитория:
```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.cli --help
```
Windows: вместо source используйте .venv\Scripts\activate.

| Команда (после python -m src.cli) | Ожидаемый stdout |
|---|---|
| --weight 1 --distance 10 | Стоимость: 200.00 ₽ |
| --weight 2.5 --distance 15 --express | Стоимость: 520.00 ₽ |
| --weight 2.1 --distance 15.5 | Стоимость: 420.00 ₽ |
| --weight 1 --distance 10 --express --insurance | Стоимость: 270.00 ₽ |

Вес 0.1–50 кг, расстояние 1–1000 км. Дробные числа вводятся через точку. Флаги необязательны. При ошибке проверьте диапазоны, наличие обязательных аргументов и путь к конфигурации. Подробнее: [CLI](api.md).