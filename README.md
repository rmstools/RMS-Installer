# RMS Installer

**ComfyUI + Multinode, ready to set up on Windows.**

[Download EXE](https://github.com/rmstools/RMS-Installer/releases/latest) · [Installation](#installation) · [Русский](#русский) · [License](LICENSE.txt)

Choose a folder and let the installer download ComfyUI and Multinode, install the required Python libraries and create a desktop shortcut. No manual Git or pip commands are needed.

![RMS Installer — installation screen](assets/installer-en.png)

*Interface example. Versions and available actions depend on the current releases and your computer.*

- **New or existing setup.** Install into a new folder or select an existing ComfyUI installation.
- **Current releases.** Downloads stable ComfyUI and the latest stable Multinode release.
- **Checks before installation.** Detects the GPU, driver and available disk space; verifies downloaded archives.
- **Progress in the background.** The taskbar icon shows activity even when the window is minimized.
- **English and Russian.** Switch languages directly in the app.

## Installation

1. Download **RMS-Installer-0.1.29-Windows.exe** from [Releases](https://github.com/rmstools/RMS-Installer/releases/latest).
2. Close ComfyUI if you are updating an existing installation. Run the EXE and choose the destination folder.
3. Review the proposed actions and click **Install**. If a driver update is required, follow the NVIDIA instructions shown in the app.
4. Wait for completion, close the installer and start ComfyUI using the desktop shortcut it created.

The app needs internet access for downloads. Python libraries are installed automatically; **model weights and LoRAs are a separate step below**.

## First launch

1. Add **Multinode** to a new workflow. Open **Settings → Dependencies → Install all** to download the missing models and LoRAs into their folders.
2. **RMBG is installed manually:** obtain access on the [RMBG-2.0 model page](https://huggingface.co/briaai/RMBG-2.0), download `model.safetensors` and put it in `ComfyUI/models/RMBG/RMBG-2.0/`. The folder button next to RMBG in Dependencies opens this location. RMBG is used for background removal.
3. Open **Info** inside the node for the quick start, editor maps and shortcuts. Models are selected automatically; choose a different default once in **Generation settings** if needed.

More about the node: [Multinode — FLUX.2 Klein for ComfyUI](https://github.com/rmstools/Multinode-Flux2-Klein-for-ComfyUI).

## Before downloading

| Item | Guide |
| --- | --- |
| System | Windows x64; a supported NVIDIA GPU and driver. The installer checks compatibility. |
| RAM | 32 GB or more for comfortable work; 64 GB preferred. |
| Disk | Allow about 70 GB free for installation and the full model set. |

ComfyUI, Python, libraries and all listed models/LoRAs take approximately **45–50 GB** after installation, including RMBG. The larger free-space recommendation allows for downloads and unpacking. Results, backups and additional models need extra space. See the node's [memory and GPU guide](https://github.com/rmstools/Multinode-Flux2-Klein-for-ComfyUI#requirements).

## Updates and help

Use the update controls inside Multinode for later node and ComfyUI updates. Installer releases and their notes are listed under [Releases](https://github.com/rmstools/RMS-Installer/releases).

If setup fails, use **Save diagnostic report** in the installer and share the report with a description of what happened. Review its contents before posting it publicly.

[Telegram](https://t.me/rmstools_group) · [Issues](https://github.com/rmstools/RMS-Installer/issues) · [YouTube](https://www.youtube.com/@rmstools_official) · [Hugging Face](https://huggingface.co/rmstools) · [Civitai](https://civitai.com/user/RMS_Tools) · [Reddit](https://reddit.com/user/rmstools)

## License

Free to use for personal and commercial purposes under the [RMS Installer Freeware License](LICENSE.txt). This repository provides the Windows application and documentation; the installer's development sources are not published. Unmodified copies may be shared free of charge with the license and third-party notices.

[Third-party components](THIRD_PARTY_NOTICES.md), ComfyUI, Multinode and models retain their own licenses.

---

## Русский

**ComfyUI и Multinode — установка на Windows без ручной настройки.**

[Скачать EXE](https://github.com/rmstools/RMS-Installer/releases/latest) · [Установка](#установка) · [English](#rms-installer) · [Лицензия](LICENSE.txt)

Выбери папку: инсталлер скачает ComfyUI и Multinode, установит необходимые Python-библиотеки и создаст ярлык на рабочем столе. Вводить команды Git или pip вручную не нужно.

![RMS Installer — экран установки](assets/installer-ru.png)

*Пример интерфейса. Версии и доступные действия зависят от актуальных выпусков и вашего компьютера.*

- **Новая или существующая установка.** Можно выбрать новую папку либо уже установленный ComfyUI.
- **Актуальные выпуски.** Скачиваются стабильный ComfyUI и последний стабильный Multinode.
- **Проверки перед установкой.** Определяются видеокарта, драйвер и свободное место; скачанные архивы проверяются.
- **Прогресс в фоне.** Значок на панели задач показывает активность даже со свёрнутым окном.
- **Русский и английский.** Язык переключается прямо в приложении.

## Установка

1. Скачай **RMS-Installer-0.1.29-Windows.exe** со страницы [Releases](https://github.com/rmstools/RMS-Installer/releases/latest).
2. Закрой ComfyUI, если обновляешь существующую установку. Запусти EXE и выбери папку.
3. Проверь предложенные действия и нажми **Установить**. Если потребуется обновить драйвер, следуй инструкции NVIDIA в приложении.
4. Дождись завершения, закрой инсталлер и запусти ComfyUI через созданный ярлык на рабочем столе.

Для скачивания нужен интернет. Python-библиотеки устанавливаются автоматически; **модели и LoRA скачиваются отдельно — следующим шагом**.

## Первый запуск

1. Добавь **Multinode** в новый workflow. Открой **Настройки → Зависимости → Установить всё**, чтобы скачать недостающие модели и LoRA в нужные папки.
2. **RMBG добавляется вручную:** получи доступ на [странице RMBG-2.0](https://huggingface.co/briaai/RMBG-2.0), скачай `model.safetensors` и положи в `ComfyUI/models/RMBG/RMBG-2.0/`. Кнопка папки рядом с RMBG в Зависимостях открывает это место. Модель нужна для удаления фона.
3. Загляни в **Инфо** внутри нода: там есть быстрый старт, навигация по редакторам и хоткеи. Нужные модели выбираются автоматически; другую модель по умолчанию достаточно один раз выбрать в **Generation settings / Настройках генерации**.

Подробнее о ноде: [Multinode — FLUX.2 Klein для ComfyUI](https://github.com/rmstools/Multinode-Flux2-Klein-for-ComfyUI#русский).

## Перед скачиванием

| Что нужно | Ориентир |
| --- | --- |
| Система | Windows x64, поддерживаемые видеокарта NVIDIA и драйвер. Совместимость проверяет инсталлер. |
| ОЗУ | От 32 ГБ для комфортной работы, предпочтительно 64 ГБ. |
| Диск | Около 70 ГБ свободно для установки с полным комплектом моделей. |

ComfyUI, Python, библиотеки и все модели/LoRA из списка займут примерно **45–50 ГБ**, включая RMBG. Больший запас нужен на скачивание и распаковку. Для результатов, резервных копий и дополнительных моделей потребуется отдельное место. Ориентиры по видеопамяти — в [описании Multinode](https://github.com/rmstools/Multinode-Flux2-Klein-for-ComfyUI#память-и-место-на-диске).

## Обновления и помощь

Дальше обновляй нод и ComfyUI через кнопки обновления внутри Multinode. Выпуски самого инсталлера и история изменений доступны в [Releases](https://github.com/rmstools/RMS-Installer/releases).

Если установка прервалась, нажми **Сохранить отчёт диагностики** в инсталлере и приложи его к описанию проблемы. Перед публичной отправкой проверь содержимое отчёта.

[Telegram](https://t.me/rmstools_group) · [Обратная связь на GitHub](https://github.com/rmstools/RMS-Installer/issues) · [YouTube](https://www.youtube.com/@rmstools_official) · [Hugging Face](https://huggingface.co/rmstools) · [Civitai](https://civitai.com/user/RMS_Tools) · [Reddit](https://reddit.com/user/rmstools)

## Лицензия

Бесплатное использование в личных и коммерческих целях по [RMS Installer Freeware License](LICENSE.txt). Здесь публикуются приложение для Windows и документация; рабочие исходники инсталлера остаются закрытыми. Неизменённый EXE можно бесплатно передавать вместе с лицензией и уведомлениями о сторонних компонентах.

[Сторонние компоненты](THIRD_PARTY_NOTICES.md), ComfyUI, Multinode и модели сохраняют собственные лицензии.
