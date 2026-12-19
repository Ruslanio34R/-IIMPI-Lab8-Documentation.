# Лабораторная работа № 8 — Документирование ПО

ДГУ, 2РП-ИС. Магомедов Руслан Шамильевич, Муртазалиев Омар, Омаргаджиев Ислам.

Трек B: ISO/IEC/IEEE + docs-as-code. delivery-cli рассчитывает стоимость доставки одной посылки.

## Быстрый старт
Python 3.10+; из корня проекта:
```sh
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m src.cli --weight 2.5 --distance 15 --express
python -m pytest -q
mkdocs build --strict
mkdocs serve
```
Ожидаемая стоимость: 520.00 ₽. Windows: .venv\Scripts\activate.

## Документы
- [Архитектура](docs/architecture.md)
- [Руководство](docs/user-guide.md)
- [Runbook](docs/runbook.md)
- [CLI](docs/api.md)
- [ADR](docs/adr/001-yaml.md)
- [Матрица](docs/traceability.md)
- [Отчёт](docs/report.md)
- [CHANGELOG](CHANGELOG.md)
- [CONTRIBUTING](CONTRIBUTING.md)

Внешнее ревью исключено из текущего объёма. Результаты CI необходимо подтвердить в Actions.
