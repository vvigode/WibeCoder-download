# WibeCoder

![WibeCoder: бесплатный аналог Cursor. Редактор, терминал и агент.](assets/hero.svg)

Бесплатный аналог Cursor для Windows и macOS. Файл запускается без аккаунта и без подписки. Облачные модели оплачиваются рублями.

## Скачать

**Windows:** [WibeCoder 1.0.0.exe](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder.1.0.0.exe) (около 158 МБ, без установки)

**macOS Apple Silicon:** [WibeCoder-1.0.0-arm64.dmg](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder-1.0.0-arm64.dmg)

**macOS Intel:** [WibeCoder-1.0.0-x64.dmg](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder-1.0.0-x64.dmg)

Все файлы также лежат на странице [релиза 1.0.0](https://github.com/vvigode/WibeCoder-download/releases/tag/1.0.0).

## Что внутри

- Редактор, проводник, поиск, Git и терминал.
- Агент, который читает проект и предлагает правки.
- Расширения с Open VSX: панели и команды.
- Локальные модели через `localhost`.
- Облачные модели через AITUNNEL, оплата в рублях.

## Как начать

1. Запусти файл для своей системы.
2. Открой папку проекта.
3. Для облака возьми ключ на [aitunnel.ru](https://aitunnel.ru/?r=62737). Шлюз на `127.0.0.1` работает без этого ключа.

На Mac при первом запуске открой файл правым кликом и выбери «Открыть»: сборка без подписи Apple. На Windows может появиться предупреждение SmartScreen.

## Ограничения

Языковые серверы, отладчик и webview, которым нужен полный протокол VS Code, работают не полностью. Панели и команды расширений запускаются.
