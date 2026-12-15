# Zapzatron (Alexander Klochay)

Разрабатываю настольные приложения на Python, бэкенд-API и утилиты для автоматизации.
Работаю над проектами от проектирования и тестирования до развёртывания и сопровождения.

## Избранные проекты

Исходный код этих проектов не опубликован.  

- [Настольное приложение для обучения и работы со справочными материалами](https://github.com/Zapzatron/Zapzatron/blob/main/projects.md#Настольное-приложение-для-обучения-и-работы-со-справочными-материалами) (2026) — локальная база с поиском и фильтрами, отдельными правами на просмотр и редактирование.
- [Настольное приложение для расшифровки аудио](https://github.com/Zapzatron/Zapzatron/blob/main/projects.md#Настольное-приложение-для-расшифровки-аудио) (2026) — одиночная и пакетная расшифровка с помощью faster-whisper. Дообучил Whisper `large-v3-turbo` на открытых датасетах и собственных размеченных записях.
- **Backup_Maker** (с 2023) — Python-утилита для ежедневного резервного копирования выбранных папок. Переход с автоматических полных ZIP-копий на restic сократил время ежедневного бэкапа на личном ПК примерно с часа до 10 минут.
- **Build_Maker** (с 2026) — утилита для сборки Python-приложений: создаёт исполняемый файл и установщик.
- **Video_Downloader** (с 2026) — консольная утилита для архивирования личных видео и плейлистов с YouTube, VK Видео, Rutube и других сайтов, поддерживаемых [yt-dlp](https://github.com/yt-dlp/yt-dlp).
- [Шлюз к AI-моделям](https://github.com/Zapzatron/Zapzatron/blob/main/projects.md#Шлюз-к-AI-моделям) (2022-2025) — единый доступ к языковым моделям и распознаванию речи через REST API, Telegram и веб-интерфейс. При сбоях запросы переключаются на резервных провайдеров.
- [HR-бот по базе знаний](https://github.com/Zapzatron/Zapzatron/blob/main/projects.md#HR-бот-по-базе-знаний) (2023-2025) — бот для ответов на вопросы сотрудников: находит подходящие фрагменты корпоративных документов и передаёт их языковой модели для формирования ответа.

## Публичный код

- [audio_markup](https://github.com/Zapzatron/audio_markup) (2026) — инструмент для разметки аудио.
- [Robocopy_GUI](https://github.com/Zapzatron/Robocopy_GUI) (с 2026) — графический интерфейс для Windows Robocopy.

## Основной стек

- **Desktop и backend:** Python, PySide6 / Qt, FastAPI, asyncio
- **Данные:** SQLAlchemy, PostgreSQL, SQLite / SQLCipher
- **Распознавание речи и LLM:** faster-whisper, PyTorch, Transformers, RAG
- **Тестирование и развёртывание:** pytest, Docker Compose, Linux, Windows, Nuitka, Inno Setup

## Контакты
Email: [klochay.a.work@gmail.com](mailto:klochay.a.work@gmail.com)
