# WibeCoder

![WibeCoder: редактор, агент и терминал. Windows, macOS и Linux.](assets/cover.svg)

Настольная среда для кода. Агент читает проект, предлагает правки и запускает команды. Модели идут через AITUNNEL или через локальный шлюз на этом компьютере.

Правка не попадает на диск молча: сначала diff. Перед сообщением снимается снимок Git, его можно вернуть.

## Скачать

Версия **1.0.0**

| | | |
|---|---|---|
| Windows | [Без установки, около 153 МБ](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder.1.0.0.exe) | [Установщик](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder-Setup-1.0.0.exe) |
| macOS | [Apple Silicon](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder-1.0.0-arm64.dmg) | [Intel](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder-1.0.0-x64.dmg) |
| Linux | [AppImage](https://github.com/vvigode/WibeCoder-download/releases/download/1.0.0/WibeCoder-1.0.0.AppImage) | x64 |

Zip для macOS лежит на [странице релиза](https://github.com/vvigode/WibeCoder-download/releases/tag/1.0.0). Пакет deb пока не публикуется.

На Mac откройте файл правым кликом и выберите «Открыть»: сборка без подписи Apple. На Windows может появиться предупреждение SmartScreen.

[Получить ключ AITUNNEL](https://aitunnel.ru/?r=62737). Локально подходят Ollama и LM Studio на `127.0.0.1` или `localhost`.

## Что делает агент

Четыре режима: **Агент**, **Вопрос**, **План**, **Отладка**. В вопросе и плане файлы не меняются.

| | |
|---|---|
| Файлы | читает, ищет, пишет, удаляет, показывает diff |
| Терминал | запускает команды отдельно от вашего окна терминала |
| Проверка | тесты, сборка, `tsc`, линтер |
| Браузер | открывает страницу, читает ее, нажимает |
| Git | статус, коммит, ветки, stash, worktree, клон |
| Память | короткие факты между чатами |

Несколько субагентов в одном ходе идут параллельно. У каждого свой диалог. Субагент не запускает следующего.

Долгая задача может уйти в отдельную копию: ветка `wibecoder/...` и worktree в `.wibecoder-worktrees` рядом с проектом. Чат не ждет. Итог приходит следующим сообщением. Для папки по SSH такая копия не создается.

## Редактор

Текстовое поле - Monaco. Оболочка и агент свои. Это не форк VS Code.

Tab дописывает код через модель. Языковой сервер подключается, если он установлен: `pyright-langserver`, `gopls`, `rust-analyzer`, `typescript-language-server`. Свой список лежит в `~/.wibecoder/lsp.json` или `.wibecoder/lsp.json` проекта. Для TypeScript и JavaScript без сервера остается диагностика Monaco.

Отладка говорит на Debug Adapter Protocol, если расширение отдало адаптер: точки останова, пауза, стек, переменные. Если адаптера нет, F5 просто запускает файл.

Терминал - настоящий PTY. На Windows это ConPTY.

## Проект и модели

Поиск по коду складывает слова (BM25) и векторы. Фрагменты по 40 строк.

| Режим | Куда уходит код для поиска |
|---|---|
| AITUNNEL | векторы считает `voyage-code-4` |
| На этом компьютере | `Qwen3-Embedding-0.6B`, около 600 МБ один раз |
| Только слова | векторов нет |

Реранк `rerank-4-pro` можно выключить. `.env`, ключи и `pem` в индекс не попадают.

Чат по умолчанию ходит на `api.aitunnel.ru`, при сбое на `ru-api.aitunnel.ru`. Чужие облака выключены. Режим «Без сети» оставляет только localhost.

Локальный индекс не делает локальным сам чат. Для работы без облака нужна еще и локальная модель.

## Еще в программе

- Git в интерфейсе: индекс, коммит, amend, ветки, pull, push, merge, rebase, stash, теги, worktree.
- Команды git у агента только из белого списка.
- WSL, SSH (`ssh://user@host/path`) и Dev Container с основными командами жизненного цикла.
- Расширения из Open VSX: темы, языки, панели, webview и часть отладки. Это не весь API VS Code.
- MCP по локальной команде или HTTP. Правила из `AGENTS.md`, `.wibecoder` и `.aether`.
- Память в `~/.wibecoder/memory.md`.
- Отдельное окно агентов. Палитра команд: `F1` или `Ctrl+Shift+P`.

## Границы версии 1.0.0

- Хост расширений покрывает часть API VS Code.
- Стек отладки есть, когда расширение дало адаптер.
- Dev Container без features и compose.
- Сборки macOS в этом релизе без подписи Apple.
- Пакет deb не опубликован.

Исходники и проверки: [WibeCoder](https://github.com/vvigode/WibeCoder). Скачивание: [релиз 1.0.0](https://github.com/vvigode/WibeCoder-download/releases/tag/1.0.0).
