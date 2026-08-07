# ERGO MS

Модульный фреймворк для корпоративных веб-приложений.

Ядро даёт общую инфраструктуру: аутентификация и профиль, роли и права, меню и оболочка клиента, управление контентом, уведомления, журнал действий, файлы, мост между модулями, фоновые задачи и утилита **ergoms** для управления системой. Предметную логику подключают отдельные модули — каждый в своём репозитории.

**Стек:** Django 5 и DRF · Vue 3 и Vite · PostgreSQL · Celery · Poetry и npm. Опционально — Redis и nginx.

## Репозитории ядра

| Репозиторий | Назначение |
|-------------|------------|
| [ergo_ms_core](https://github.com/ergoms/ergo_ms_core) | Мета-репозиторий: сборка системы, `core/deployment`, документация, submodule’ы |
| [ergo_ms_core_api](https://github.com/ergoms/ergo_ms_core_api) | Django API |
| [ergo_ms_core_client](https://github.com/ergoms/ergo_ms_core_client) | Vue-клиент |
| [ergo_ms_core_media_api](https://github.com/ergoms/ergo_ms_core_media_api) | Сервис файлов (media_api) |

## Модули

Модули расширяют ядро без правок его кода: сервер (`api/`), клиент (`client/`) или оба. Связь «модуль ↔ модуль» и сценарии ядра с доменом модуля — только через **ModuleBridge** и platform-контракты.

Шаблон нового модуля: [module_template](https://github.com/ergoms/module_template).

## Быстрый старт

```bash
git clone https://github.com/ergoms/ergo_ms_core.git ergo_ms
cd ergo_ms
git submodule update --init --recursive
```

Дальше — задача **Setup Full System** в редакторе или `ergoms setup` из корня проекта. Подробности — в [README мета-репозитория](https://github.com/ergoms/ergo_ms_core#readme).

## Сообщество

- [Как участвовать](https://github.com/ergoms/.github/blob/main/CONTRIBUTING.md)
- [Безопасность](https://github.com/ergoms/.github/blob/main/SECURITY.md)
- [Поддержка](https://github.com/ergoms/.github/blob/main/SUPPORT.md)
- [Нормы общения](https://github.com/ergoms/.github/blob/main/CODE_OF_CONDUCT.md)
