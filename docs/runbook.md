# Эксплуатация
## Установка и проверка
Создайте venv и установите requirements.txt (см. [руководство](user-guide.md)). Выполните `python -m pytest -q` и контрольный расчёт 1 кг / 10 км (200.00 ₽).
## Конфигурация
| Ключ | По умолчанию |
|---|---|
| tariffs.base_cost | 200 |
| tariffs.weight_included_kg | 1 |
| tariffs.weight_per_extra_kg | 50 |
| tariffs.distance_included_km | 10 |
| tariffs.distance_per_extra_km | 20 |
| tariffs.express_markup | 0.30 |
| tariffs.insurance_markup | 0.05 |
| limits.weight_min / weight_max | 0.1 / 50 |
| limits.distance_min / distance_max | 1 / 1000 |
| logging.file / level | delivery.log / INFO |

Перед изменением сохраните копию YAML; проверяйте все ключи и числовые типы вручную: загрузчик проверяет только корневой словарь и наличие tariffs/limits. Для альтернативной настройки используйте --config.
## Диагностика
| Симптом | Действие |
|---|---|
| ModuleNotFoundError | Активировать venv, установить зависимости |
| Код 1 | Исправить диапазоны |
| Код 2 | Проверить аргументы, YAML и путь |
| Код 3 | Проверить тарифы и traceback в журнале |
| PermissionError | Проверить права на файл журнала |
| KeyError | Восстановить отсутствующие ключи YAML |

Откат: вернуть сохранённый YAML или переключиться на предыдущий проверенный коммит; повторить тесты и контрольный расчёт. Журнал не содержит полноценной истории заказов; архивируйте его при необходимости.