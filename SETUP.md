# Установка GitHub Profile README

## 1. Создай специальный репозиторий

На GitHub создай **публичный** репозиторий с названием, полностью совпадающим с твоим GitHub username. Например, для пользователя `octocat` это репозиторий `octocat/octocat`.

## 2. Загрузи файлы

Скопируй в корень этого репозитория:

- `README.md`
- папку `.github/workflows/` вместе с `update-profile-graphics.yml`

Структура должна получиться такой:

```text
username/
├── .github/
│   └── workflows/
│       └── update-profile-graphics.yml
└── README.md
```

## 3. Разреши Actions записывать сгенерированные файлы

Открой репозиторий → **Settings → Actions → General → Workflow permissions**. Выбери **Read and write permissions**, если эта настройка доступна.

В workflow уже указано `contents: write`, а GitHub автоматически выдаёт `GITHUB_TOKEN`. Создавать Personal Access Token вручную не требуется для публичной активности.

## 4. Запусти генерацию

Открой **Actions → Update profile graphics → Run workflow**.

После успешного запуска workflow добавит в репозиторий папки `dist/` и `profile-3d-contrib/` с графикой. Обнови страницу профиля GitHub.

Далее Snake и 3D-календарь будут обновляться ежедневно по расписанию workflow (02:21 UTC).

## 5. Что можно поменять

- Telegram: замени `aeternaamor` в ссылке и badge в `README.md`, если нужен другой контакт.
- Цвета Snake: поменяй параметры в строках `outputs` в workflow. Поддерживаемые параметры описаны в документации [Platane/snk](https://github.com/Platane/snk).
- Вид 3D-календаря: замени `profile-night-rainbow.svg` в README на любой другой файл из `profile-3d-contrib/`, который создаёт action.
