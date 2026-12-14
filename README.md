# sentiment-project
# Анализ тональности текста

Веб-приложение определяет тональность английского текста:
положительную (`POSITIVE`) или отрицательную (`NEGATIVE`).

## Используемая модель

Проект использует предобученную модель Hugging Face:

`distilbert/distilbert-base-uncased-finetuned-sst-2-english`

Модель не обучалась в рамках проекта.

## Технологии

- Python
- Streamlit
- Transformers
- PyTorch
- Pytest
- GitHub Actions
- Streamlit Community Cloud

## Локальный запуск

1. Установить зависимости:

   `pip install -r requirements.txt`

2. Запустить приложение:

   `streamlit run app.py`

## Запуск тестов

`pytest -v`

## Непрерывная интеграция

При выполнении push и pull request GitHub Actions автоматически
устанавливает зависимости и запускает тесты.

Конфигурация находится в файле:

`.github/workflows/tests.yml`

## Приложение в облаке

Ссылка на приложение: (https://sentiment-project-k94brdknnfxw8ckj83feej.streamlit.app/)

## Ограничения

Модель предназначена для анализа английского текста.
Результат является прогнозом модели и может содержать ошибки.
