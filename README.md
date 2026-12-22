# rate me, JIRI.

**[Скачать для Mac · Download for Mac](https://github.com/georgisman/JIRI/releases/latest)**　 /　 Apple Silicon · macOS 14+ · RU / EN

**[Windows x64 · Setup.exe](https://github.com/georgisman/JIRI/releases/download/win-v0.4.1/JIRI-0.4.1-Windows-x64-Setup.exe)**　 /　 [Portable EXE](https://github.com/georgisman/JIRI/releases/download/win-v0.4.1/JIRI-0.4.1-Windows-x64-Portable.exe)　 /　 [Примечания · Release notes](https://github.com/georgisman/JIRI/releases/tag/win-v0.4.1)　 /　 Preview · RU / EN

![JIRI 0.5.1 на Mac. Над цветной волной расположена компактная панель с Карми](welcome.png?v=0.5.1)

## Windows x64

Запусти **Setup.exe** или открой **Portable.exe**. Портативная версия оставляет рядом один файл настроек. Системный кэш .NET хранится во временной папке. В установщик включены .NET и LibRaw. Версия для Windows пока без подписи Authenticode. Windows может предупредить о неизвестном издателе. Проверяй ссылку и контрольные суммы в релизе.

Версия 0.4.1 поддерживает сжатые ARW Sony α7 V и оценки камеры. По правому клику доступны действия с файлами. **Ctrl+C** и **Ctrl+V** копируют выбранные фото вместе с XMP в другую папку. В сетке цифры 0–5 и звёзды внизу действуют на всё выделение.

Открой папку через **Ctrl+O**. Пробел открывает фото, **1–5** ставят звёзды, **0** снимает оценку. **Ctrl+Ъ** поворачивает выделение на 90°, **S** проверяет резкость, **D** помогает оценить света и тени, **B** включает диафильм. **F1** открывает справку. Подсказки по глазам работают локально и могут ошибаться. Рейтинги и повороты сохраняются в XMP. Для знакомства с пакетными операциями используй копии файлов.

## Быстрый старт на Mac

1. В [последнем выпуске](https://github.com/georgisman/JIRI/releases/latest) скачай ZIP с **arm64** в имени. Распакуй и перенеси **JIRI.app** в «Программы».
2. Сборка подписана локально без нотариального заверения Apple. Если macOS не узнаёт разработчика, убедись, что файл получен из этого репозитория и ты ему доверяешь. После попытки запуска открой «Системные настройки → Конфиденциальность и безопасность» и следуй [инструкции Apple](https://support.apple.com/ru-ru/102445). Для обычной установки терминал не нужен.
3. Открой папку через **⌘O**. Пробел открывает кадр. **←** и **→** листают. Цифры **1–5** ставят звёзды, **0** снимает оценку. **Esc** возвращает в сетку.
4. Двойной клик по кадру или нажатие двумя пальцами открывает меню. **⌘C** и **⌘V** копируют выбранные снимки вместе с XMP в другую папку. В сетке 0–5 и звёзды внизу действуют на всё выделение.
5. В меню **…** выбери кадры с нужной оценкой и скопируй их в новую подпапку. Перед переносом или переименованием проверь выборку и сделай резервную копию. Каждый файл получает свой номер, в том числе в паре RAW и JPEG.

### Новое на Mac в 0.5.1

Вкладки, путь и инструменты занимают одну строку. Нажми на имя активной папки, чтобы перейти выше или скопировать путь. Если все вкладки не помещаются, открой список кнопкой с двумя квадратами.

- **↑ и ↓** в сетке перемещают по рядам. Удерживай **Shift**, чтобы выделить диапазон. В крупном просмотре **↑** по умолчанию ставит одну звезду, **↓** снимает оценку.
- **★** оставляет кадры с 1–5 звёздами. **⌘A** и массовая оценка в этом режиме действуют только на видимые кадры. Нажми **★** ещё раз, чтобы вернуть всю съёмку.
- При быстром листании JIRI использует превью, которые уже загружаются. Сохранение сессии идёт в фоне.
- Нажми на Карми, чтобы она подпрыгнула с сердечками, или погладь её курсором. В перерыве она охотится за хвостом и спит на спине.

### Папки и вкладки

В «Файлах» можно открыть карту памяти и рабочий диск рядом, переключать список и плитки, менять размер превью и искать по имени. **Tab** меняет активную панель. Перетащи выделение или нажми **F5** для копирования. **F6** перемещает файлы. Папки можно копировать целиком. JIRI заново читает каждую копию и сравнивает SHA-256. При перемещении исходники отправляются в Корзину только после проверки всей очереди. Если Корзина недоступна, проверь обе папки. Для карт памяти выбирай копирование.

Кнопка с фотографией в панели открывает текущую папку в сетке. Можно держать до пяти вкладок. При запуске выбери продолжение сессии, чтобы вернуться к прежним кадрам. Если внешний диск отключён, подключи его и повтори открытие.

### Во время отбора

| Клавиши | Действие |
| --- | --- |
| ⌘T / ⌘F | Новая вкладка / файловые панели |
| ⌥] | Закрепить правую панель рядом с отбором |
| ⇧P / ⇧H | Подсветить контуры / показать карту резкости |
| K | Рамка камеры по данным поддерживаемых ARW или DNG. По умолчанию выключена |
| ⇧O | Статистика текущей вкладки |
| S / D | Проверить резкость / посмотреть детали в светах и тенях |
| C / F | Приблизить / скрыть панели |
| P / E | Метка фокуса / предупреждения о закрытых глазах |
| B | Показать или скрыть диафильм. Выбери сторону на кнопке с киноплёнкой |
| ⌘Ъ или ⌘] | Повернуть текущий кадр или выделение на 90° по часовой стрелке |
| ⌘, | Подложка, язык, сочетания клавиш, помощник и обновления |
| ? | Справка и список изменений |

**Папки и файлы.** Нажми на путь сверху, чтобы перейти выше, или выбери подпапку над сеткой. Перетаскивание меняет порядок в JIRI. Сортировка по месту использует GPS из файла. Меню «…» позволяет выбрать по рейтингу, переименовать, переместить или скопировать файлы вместе с XMP.

**Оригиналы и XMP.** Режимы проверки меняют только отображение. Для поддерживаемых камер используется RAW, иначе превью. Утраченные детали восстановить нельзя. Поворот и звёзды записываются рядом с фото в XMP. Для JPEG с одноимённым RAW используется отдельный .JPG.xmp, который могут игнорировать другие программы. Дождись завершения записи перед отключением диска.

**Подсказки.** Метка фокуса показывает координаты из файла. Она не гарантирует резкость. Распознавание лиц, морганий и сходства с отбором работает локально и может ошибаться. Личное обучение на Mac работает автоматически. Нужны как минимум пять отобранных кадров и пять явных нулей с читаемыми превью. До обработки JIRI хранит путь к файлу локально, затем сохраняет численные признаки и решение. Примеры остаются на этом Mac между запусками. Их можно удалить в «Настройки → Помощник → Забыть примеры». Подсказки не меняют оценки. Кнопка «Скопировать сводку» помещает в буфер четыре счётчика решений без имён и путей. Фотографии и история отбора не передаются разработчику.

**Обновления.** В версии 0.4.0 и новее открой «Настройки → Обновить…». JIRI проверит подписанный выпуск с GitHub и предложит установку. Список изменений доступен через «Справка → Что нового».

## English

**Windows x64 preview.** Run the Setup.exe above or open the standalone Portable.exe. Right-click for file actions. Use Ctrl+C and Ctrl+V to copy photos to another folder. This preview is unsigned. Verify the release source and the published checksums. Press Ctrl+O to open a folder, Space to review, Ctrl+] to rotate and F1 for the quick guide. Use a copy of your photos when first trying batch operations.

**macOS.** Download the **arm64 ZIP** from [Releases](https://github.com/georgisman/JIRI/releases/latest). Unzip and move **JIRI.app** to Applications. This build is ad hoc signed and has not been notarized by Apple. Only open a download you trust. If macOS blocks first launch, follow [Apple’s instructions](https://support.apple.com/en-us/102445).

Double-click a photo on Mac for the file menu. Use ⌘C and ⌘V to copy photos with sidecars. On both platforms 0–5 rate the entire grid selection.

**New in Mac 0.5.1.** Tabs, the active path and controls fit in one row. Click the folder name to navigate up or copy its path. In the grid, ↑ and ↓ move between rows. Hold Shift to select a range. In Review, ↑ sets one star and ↓ clears the rating by default. Click ★ to show only photos rated 1–5. With this filter on, ⌘A and batch ratings affect visible photos only. Click ★ again to see the full folder.

JIRI reuses previews that are already loading and saves your session in the background. Click Karmi for hearts or pet her with your pointer. When idle, she may chase her tail or nap on her back.

**Files and tabs.** Open up to five tabs with ⌘T. Use ⌘F for two file panes and ⌥] to pin the right pane. Tab switches panes. Drag or press F5 to copy. F6 moves files to the destination and sends the originals to Trash after verifying all copies with SHA-256. Use copy for memory cards and folders. Press ⇧P for focus peaking, ⇧H for the detail map, K for optional crop guides on supported ARW or DNG files, and ⇧O for tab statistics.

Personal learning runs automatically on this Mac after at least five picks and five explicit zeros with readable previews. Local training examples persist across sessions. Clear them in Settings → Assistant → Forget examples. JIRI does not send your photos or decisions to the developer.

Choose **EN** in the quick guide. Use **⌘O** to open a folder, **Space** to review, **←** and **→** to browse, **1–5** to rate, **0** to clear and **Esc** to return. Use **S** for focus, **D** for tonal range, **B** for the filmstrip and **⌘]** to rotate. Drag thumbnails to reorder. The **…** menu selects by rating, renames, copies or moves files with sidecars. Keep backups before batch operations. Files are numbered individually.

The viewer switches to the preview when RAW rendering is unavailable. Focus coordinates and on-device face suggestions can be inaccurate. Viewing modes leave photos untouched. Ratings and rotation are saved in sidecar XMP. Other apps may ignore the separate JPEG sidecar in RAW/JPEG pairs. Use **Settings → Update…** from 0.4.0 onwards. See **Help → What's New** for changes.

© [@georgisman](https://github.com/georgisman)
