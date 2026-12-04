# Anomaly Cinema Universe

**Русский** · [English](#english)

Лаунчер для S.T.A.L.K.E.R. Anomaly и Киностудии — инструмента для съемки видео внутри игры (таймлайн, камеры, актеры, погода).

![Anomaly Cinema Universe](images/launcher.png)

## Что умеет

- **Ставит Anomaly 1.5.3 с нуля.** Архив игры скачивается в браузере с ModDB (сайт не пускает программы): лаунчер сам откроет страницу, найдет скачанный файл в «Загрузках», проверит его по SHA256 и распакует.
- **Ставит, обновляет и удаляет Киностудию** вместе с [Modded Exes](https://github.com/themrdemonized/xray-monolith) (оверлей, на котором работает студия). Последнюю версию лаунчер берет из [релизов на GitHub](https://github.com/TRUESTALKERyt/cinema-studio-vanilla-release/releases/latest) и сверяет по SHA256.
- **Бережет ваши файлы.** Родные exe игры уходят в резервную копию и возвращаются при удалении студии. Файлы студии, измененные после установки, перед переустановкой сохраняются копией. Сцены не трогаются, если не отметить «Удалить файлы сцен».
- **Кнопка «Играть».**
- **Другие сборки** — скоро.

## Требования

- Windows 10/11, 64 бит
- Интернет
- Для установки игры с нуля — около 20 ГБ на диске

## Как запустить

1. Скачайте `AnomalyCinemaUniverse-1.0.zip` из [Releases](../../releases/latest) и распакуйте в любую папку.
2. Запустите `AnomalyCinemaUniverse.exe`.
3. Windows может показать окно «Windows защитила ваш компьютер»: программа новая и пока без цифровой подписи. Нажмите «Подробнее» → «Выполнить в любом случае».

Настройки и журнал (`launcher.log`) лаунчер хранит рядом с собой, в папке `AnomalyCinemaUniverse_data`.

## Как открыть студию в игре

Запустите игру на DX11, загрузите сохранение, откройте оверлей (клавиша «Редактор», по умолчанию F11) → Mods → Cinema Studio.

## Совместимость с модами

Киностудия разрабатывается для ванильной S.T.A.L.K.E.R. Anomaly 1.5.3 и затем адаптируется под конкретные готовые сборки. Вместе с другими модами и аддонами она не проверяется. Если у вас свой набор аддонов, особенно кооп-моды или моды, которые меняют спавн NPC, студия может работать неправильно.

## Если что-то сломалось

Пришлите журнал лаунчера `AnomalyCinemaUniverse_data\launcher.log` и опишите, что делали.

---

<a id="english"></a>
# Anomaly Cinema Universe (English)

A launcher for S.T.A.L.K.E.R. Anomaly and Cinema Studio, a tool for making videos inside the game (timeline, cameras, actors, weather).

## What it does

- **Installs Anomaly 1.5.3 from scratch.** The game archive is downloaded in your browser from ModDB (the site blocks programs): the launcher opens the page, finds the downloaded file in your Downloads, checks it by SHA256 and unpacks it.
- **Installs, updates and removes Cinema Studio** together with [Modded Exes](https://github.com/themrdemonized/xray-monolith) (the overlay the studio runs on). The launcher takes the latest version from the [GitHub releases](https://github.com/TRUESTALKERyt/cinema-studio-vanilla-release/releases/latest) and checks it by SHA256.
- **Keeps your files safe.** The stock game exes go to a backup and come back when the studio is removed. Studio files changed after the install are saved as a copy before a reinstall. Scenes are never touched unless you tick «Delete scene files».
- **A «Play» button.**
- **More modpacks** — coming soon.

## Requirements

- Windows 10/11, 64-bit
- Internet
- About 20 GB of disk space to install the game from scratch

## How to start

1. Download `AnomalyCinemaUniverse-1.0.zip` from [Releases](../../releases/latest) and unpack it into any folder.
2. Run `AnomalyCinemaUniverse.exe`.
3. Windows may show «Windows protected your PC»: the program is new and not digitally signed yet. Click «More info» → «Run anyway».

The launcher keeps its settings and log (`launcher.log`) next to itself, in the `AnomalyCinemaUniverse_data` folder.

## Opening the studio in game

Start the game on DX11, load a save, open the overlay (the «Editor» key, F11 by default) → Mods → Cinema Studio.

## Compatibility with mods

Cinema Studio is developed for vanilla S.T.A.L.K.E.R. Anomaly 1.5.3 and then adapted to specific ready-made modpacks. It is not tested together with other mods and addons. With your own set of addons, especially co-op mods or mods that change NPC spawning, the studio may not work correctly.

## If something breaks

Send the launcher log `AnomalyCinemaUniverse_data\launcher.log` and describe what you did.
