# Спецификация CLI
`python -m src.cli --weight WEIGHT --distance DISTANCE [--express] [--insurance] [--config CONFIG]`

| Аргумент | Тип | Обязательный | Значение |
|---|---|---|---|
| --weight | float | да | 0.1–50 кг |
| --distance | float | да | 1–1000 км |
| --express | флаг | нет | false |
| --insurance | флаг | нет | false |
| --config | путь | нет | configs/default.yaml |
| --help | флаг | нет | справка |

| Код | Смысл |
|---|---|
| 0 | Успех или справка |
| 1 | Ошибка диапазона/валидации |
| 2 | Ошибка аргументов argparse или конфигурации ConfigError |
| 3 | Исключение внутри calculate |

stdout: Стоимость: <сумма> ₽ (два знака). stderr: диагностика и лог. Необработанные исключения вне calculate не гарантируют код 3.

Формула: S = 200 + 50 × ceil(max(0,w−1)) + 20 × ceil(max(0,d−10)); итог = round(S × (1 + 0.30×express + 0.05×insurance), 2). Тарифы по умолчанию, могут меняться в YAML.