# Anomaly Cinema Universe

**Русский** · [English](#english)

Лаунчер для S.T.A.L.K.E.R. Anomaly, готовых сборок на ней и Киностудии — инструмента для съемки видео внутри игры (таймлайн, камеры, актеры, погода).

![Anomaly Cinema Universe](images/launcher_ru.png)

## Что умеет

- **Anomaly 1.5.3 с нуля.** Архив игры скачивается в браузере с ModDB (сайт не пускает программы): лаунчер сам откроет страницу, найдет скачанный файл, проверит его по SHA256 и распакует.
- **S.T.A.L.K.E.R. G.A.M.M.A. с нуля** — по [официальной инструкции](https://github.com/Grokitach/Stalker_GAMMA/wiki/Installing-GAMMA) и только из официальных источников. Лаунчер проверит компоненты Windows, дождется архивов Anomaly и GAMMA из браузера, распакует их и запустит официальный G.A.M.M.A. Launcher, нажимая в нем кнопки установки за вас. Моды GAMMA качает ее собственный лаунчер.
- **Киностудия на уже установленную игру.** Укажите папку Anomaly или GAMMA — лаунчер поставит, обновит или удалит студию. На GAMMA студия встает отдельным модом в Mod Organizer, файлы GAMMA не трогаются, а при удалении список модов возвращается как был.
- **Бережет ваши файлы.** Родные exe игры уходят в резервную копию и возвращаются при удалении студии. Прежняя версия студии перед переустановкой сохраняется копией. Сцены не трогаются, если не отметить «Удалить файлы сцен».
- **Кнопка «Играть»** и **ссылки на официальные ресурсы** каждой сборки.
- **Обновляется сам.** Когда выходит новая версия, внизу слева появляется «Доступно обновление лаунчера» — нажмите «Обновить».
- **Другие сборки** — скоро.

![GAMMA](images/gamma_ru.png)

## Требования

- Windows 10/11, 64 бит
- Интернет
- Место на диске для установки с нуля: Anomaly — около 20 ГБ, GAMMA — около 150 ГБ
- Для установки GAMMA — права администратора (их требует официальный лаунчер GAMMA)

## Как запустить

1. Скачайте `AnomalyCinemaUniverse-1.2.zip` из [Releases](../../releases/latest) и распакуйте в любую папку (не в Program Files).
2. Запустите `AnomalyCinemaUniverse.exe`.
3. Windows может показать окно «Windows защитила ваш компьютер»: программа новая и пока без цифровой подписи. Нажмите «Подробнее» → «Выполнить в любом случае».

Настройки и журнал (`launcher.log`) лаунчер хранит рядом с собой, в папке `AnomalyCinemaUniverse_data`.

## Как открыть студию в игре

- Anomaly: нажмите «Играть», запустите игру на DX11.
- GAMMA: нажмите «Играть» — откроется Mod Organizer, запустите в нем Anomaly (DX11).

Загрузите сохранение, откройте оверлей (клавиша «Редактор», по умолчанию F11) → Mods → Cinema Studio.

## Совместимость с модами

Киностудия разрабатывается для ванильной S.T.A.L.K.E.R. Anomaly 1.5.3 и затем адаптируется под конкретные готовые сборки. Вместе с другими модами и аддонами она не проверяется. Если у вас свой набор аддонов, особенно кооп-моды или моды, которые меняют спавн NPC, студия может работать неправильно.

Киностудия — неофициальный аддон. С вопросами по ней — к нам, а не в поддержку сборок.

## Скорая помощь

По всем багам и вопросам Киностудии — в наш [Discord](https://discord.gg/udUQqDyWf7). Пришлите журнал лаунчера `AnomalyCinemaUniverse_data\launcher.log` и опишите, что делали.

---

<a id="english"></a>
# Anomaly Cinema Universe (English)

A launcher for S.T.A.L.K.E.R. Anomaly, ready-made modpacks built on it, and Cinema Studio, a tool for making videos inside the game (timeline, cameras, actors, weather).

![Anomaly Cinema Universe](images/launcher_en.png)

## What it does

- **Anomaly 1.5.3 from scratch.** The game archive is downloaded in your browser from ModDB (the site blocks programs): the launcher opens the page, finds the downloaded file, checks it by SHA256 and unpacks it.
- **S.T.A.L.K.E.R. G.A.M.M.A. from scratch**, by the [official guide](https://github.com/Grokitach/Stalker_GAMMA/wiki/Installing-GAMMA) and from official sources only. The launcher checks Windows components, waits for the Anomaly and GAMMA archives from your browser, unpacks them and starts the official G.A.M.M.A. Launcher, pressing its install buttons for you. GAMMA's mods are downloaded by its own launcher.
- **Cinema Studio on a game you already have.** Pick the Anomaly or GAMMA folder and the launcher installs, updates or removes the studio. On GAMMA the studio is added as a separate mod in Mod Organizer, GAMMA files are not touched, and removing it puts the mod list back as it was.
- **Keeps your files safe.** The stock game exes go to a backup and come back when the studio is removed. The previous studio version is saved as a copy before a reinstall. Scenes are never touched unless you tick «Delete scene files».
- **A «Play» button** and **links to each modpack's official resources**.
- **Updates itself.** When a new version is out, «Launcher update is available» appears in the bottom left — press «Update».
- **More modpacks** — coming soon.

![GAMMA](images/gamma_en.png)

## Requirements

- Windows 10/11, 64-bit
- Internet
- Disk space for a fresh install: Anomaly about 20 GB, GAMMA about 150 GB
- Administrator rights to install GAMMA (the official GAMMA launcher requires them)

## How to start

1. Download `AnomalyCinemaUniverse-1.2.zip` from [Releases](../../releases/latest) and unpack it into any folder (not Program Files).
2. Run `AnomalyCinemaUniverse.exe`.
3. Windows may show «Windows protected your PC»: the program is new and not digitally signed yet. Click «More info» → «Run anyway».

The launcher keeps its settings and log (`launcher.log`) next to itself, in the `AnomalyCinemaUniverse_data` folder.

## Opening the studio in game

- Anomaly: press «Play» and start the game on DX11.
- GAMMA: press «Play» — Mod Organizer opens; run Anomaly (DX11) from it.

Load a save, open the overlay (the «Editor» key, F11 by default) → Mods → Cinema Studio.

## Compatibility with mods

Cinema Studio is developed for vanilla S.T.A.L.K.E.R. Anomaly 1.5.3 and then adapted to specific ready-made modpacks. It is not tested together with other mods and addons. With your own set of addons, especially co-op mods or mods that change NPC spawning, the studio may not work correctly.

Cinema Studio is an unofficial addon. Questions about it go to us, not to the modpacks' support.

## First aid

Any Cinema Studio bugs and questions — to our [Discord](https://discord.gg/udUQqDyWf7). Send the launcher log `AnomalyCinemaUniverse_data\launcher.log` and describe what you did.
