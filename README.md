# ergoms / .github

Репозиторий сообщества организации [ergoms](https://github.com/ergoms): профиль организации, общие шаблоны issues/PR и политики для репозиториев ERGO MS.

| Путь | Назначение |
|------|------------|
| [`profile/README.md`](profile/README.md) | Текст на странице организации |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Как участвовать в разработке |
| [`SECURITY.md`](SECURITY.md) | Сообщение об уязвимостях |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Нормы общения |
| [`SUPPORT.md`](SUPPORT.md) | Куда писать за поддержкой |
| [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/) | Шаблоны issues |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Шаблон pull request |

В мета-репозитории системы этот каталог подключён как submodule: `core/.github`. Его инициализируют `setup-full` / `ergoms setup` и обновляют через `ergoms update-submodules` вместе с submodule ядра.

Краткие тексты здесь должны оставаться согласованы с документацией мета-репозитория (`.docs/`, корневой README): при смене онбординга, политики безопасности или каналов поддержки обновляйте соответствующие файлы в этом репозитории, не дублируя полные руководства.
