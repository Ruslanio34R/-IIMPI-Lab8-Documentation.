# Матрица трассировки
Статус «тест» означает наличие теста в исходниках, не подтверждение его запуска.

| ID | Требование | Реализация | Документ | Проверка |
|---|---|---|---|---|
| R01 | Вес 0.1–50 | validate | user-guide | test_validate_weight_too_small (частично) |
| R02 | Расстояние 1–1000 | validate | user-guide | test_validate_distance_too_big (частично) |
| R03 | Запрет bool | validate | architecture | test_validate_rejects_bool |
| R04 | Допустимый ввод | validate | api | test_validate_ok |
| R05 | База 200 ₽ | base_cost | api | test_base_cost_min_weight |
| R06 | 50 ₽ за начатый кг | base_cost | api | test_base_cost_2_1_kg |
| R07 | 10 км включены | distance_cost | api | test_distance_cost_within_included |
| R08 | 20 ₽ за начатый км | distance_cost | api | test_distance_cost_15_5_km |
| R09 | Экспресс +30% | calculate | api | test_calculate_express |
| R10 | Страхование +5% | calculate | api | test_calculate_insurance |
| R11 | Аддитивные надбавки | calculate | api | test_calculate_both_markups_additive |
| R12 | Базовый итог | calculate | api | test_calculate_basic |
| R13 | Округление до 2 знаков | calculate | api | отдельный тест отсутствует |
| R14 | Ошибка ввода, код 1 | cli.main | api | ручная проверка запланирована |
| R15 | Ошибка конфигурации, код 2 | config.load_config | runbook | ручная проверка запланирована |
| R16 | Лог в файл и stderr | setup_logger | runbook | ручная проверка запланирована |
| R17 | Ошибка расчёта, код 3 | cli.main | api | ручная проверка запланирована |
| R18 | Поддержка альтернативной конфигурации | cli.main, config.load_config | runbook | Запуск с параметром --config |
| R19 | Вывод справочной информации | cli.build_parser | api | Запуск с параметром --help |
| R20 | Вывод стоимости в рублях с двумя знаками | cli.main | user-guide | Проверка формата stdout |
## Анализ полноты трассировки
Матрица содержит 20 требований, связанных с реализацией
и соответствующими разделами документации.
Для основных вычислительных функций предусмотрены
модульные тесты. Проверка интерфейса командной строки,
конфигурации и журналирования требует дополнительных
интеграционных или ручных проверок.
Матрица позволяет выявить требования, для которых
автоматизированные проверки пока отсутствуют.
