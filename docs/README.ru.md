# Документация

[English](README.md)

Основной язык репозитория — английский. Актуальные инструкции без языкового суффикса содержат
английские инструкции; русские переводы используют `.ru.md` или `README.ru.md`.

| Тема | Английская версия | Русский перевод |
| --- | --- | --- |
| Проект, проверенное состояние, структура и лицензии | [Overview](../README.md) | [Обзор](../README.ru.md) |
| Области лицензий, коммерческое использование и сторонние исключения | [Licensing](licensing.md) | [Лицензирование](licensing.ru.md) |
| Права на вклады, согласие и порядок PR | [Contributing](../CONTRIBUTING.md) | [Участие в проекте](../CONTRIBUTING.ru.md) |
| Авторство собственного материала и сторонние авторы | [Authorship](../AUTHORS.md) | [Авторство](../AUTHORS.ru.md) |
| Временные метки снимка и независимая проверка · 4 декабря 2026 | [Evidence](provenance/2026-12-04/README.md) | [Подтверждения](provenance/2026-12-04/README.ru.md) |
| Временные метки снимка и независимая проверка · 15 октября 2026 | [Evidence](provenance/2026-10-15/README.md) | [Подтверждения](provenance/2026-10-15/README.ru.md) |
| SDK, сборка, обновление и возврат | [Firmware](../aliro-esp32/README.md) | [Прошивка](../aliro-esp32/README.ru.md) |
| Пины, NFC SPI, дисплей и кнопки | [Wiring](wiring.md) | [Подключение](wiring.ru.md) |
| Подключение реле, пример GPIO4 и уведомления Telegram | [Setup guide](access-integrations.md) | [Настройка](access-integrations.ru.md) |
| Фотографии демо-стенда и примечания к ретуши | [Photos](demo-stand.md) | [Фотографии](demo-stand.ru.md) |
| Локальный запуск, отладка и галерея веб-панели | [English](controller-ui-debug.md) | [Руководство](controller-ui-debug.ru.md) |
| Права по документам, отзыв и сохранение | [Policy](aliro-access-policy-2026-10-14.md) | [Политика](aliro-access-policy-2026-10-14.ru.md) |
| Тесты на компьютере и проверка на аппаратуре | [Tests](../aliro-esp32/tests/README.md) | [Тесты](../aliro-esp32/tests/README.ru.md) |
| Выдача Samsung и порядок стендовой проверки | [Bench](samsung-bench-preparation-2026-10-14.md) | [Стенд](samsung-bench-preparation-2026-10-14.ru.md) |
| Конкуренты, SDK и реализации | [Review](aliro-competitors-2026-10-13.md) | [Обзор](aliro-competitors-2026-10-13.ru.md) |
| Готовность репозитория и оставшиеся задачи | [Status](repository-status-2026-10-14.md) | [Статус](repository-status-2026-10-14.ru.md) |

Основные инструкции и их переводы описывают одинаковые возможности и ограничения.
Полнота относится к **реализованной части**, а не всему Aliro или проверенной
совместимости со всеми кошельками. Действуют оригинальные юридические тексты;
их переводы здесь не предоставляются.

## Исходники и происхождение

- [Версия DigitalDoorKey и исправления](../aliro-esp32/components/DigitalDoorKey/UPSTREAM.md).
- [Импорт CBOR из UltraWideLock](../aliro-esp32/components/DigitalDoorKey/src/aliro/document_cbor/UPSTREAM.md).
- [Области лицензий и уведомления](../THIRD_PARTY_NOTICES.md).
- [Проверенные публичные тестовые данные](public-source-review-2026-10-13.json).
- [Манифест исходников](../SOURCE_MANIFEST.json) включает все отслеживаемые файлы,
  кроме самого манифеста; хэши относятся к этой ветке, а не старым тегам.

## Исторические материалы

Исторические и сторонние документы сохранены на исходном языке и не переведены
целиком. Старые статусы и хэши сборок относятся к указанным датам.

| Материал | Язык | Область |
| --- | --- | --- |
| [Обновление DDK, 13 октября](ddk-update-2026-10-13.md) | RU | Первое обновление до документной политики |
| [Первый перенос валидатора](aliro-porting-2026-10-13.md) | RU | Начальный этап валидатора |
| [Прежний wire contract](../PROTOCOL-aliro.md) | EN | Ранний запуск; старые утверждения о политике |
| [История проекта](../README.history.md), [TODO](../TODO.md) | EN | Прежний план |
| [Анализ пробелов](project-gap-analysis.md), [план](execution-plan.md), [cold-tap roadmap](aliro-stdauth-finishing-roadmap.md) | EN | Апрельские исследования |
| [Справочник аппаратуры](hardware-reference.md) | EN | Варианты плат и исторический контекст |
| [История документации](documentation-changelog.md) | EN | Прежние обновления |

Документы HomeKey и сторонних компонентов остаются на языке upstream.
Android HCE, SmartKey patches, Matter controller и сайт имеют собственные README.

## Стандарт Aliro

Используйте официальный [CSA Aliro 1.0](https://csa-iot.org/wp-content/uploads/2026/02/26-42802-001_Aliro_1.0_specification.pdf).
PDF и полный русский перевод не включены. Наша политика доступа объясняет
реализованную часть и не заменяет стандарт.
