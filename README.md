# Лабораторная работа №12: Docker для Data Science

## Описание
Создание Docker-образов для задач Data Science с Jupyter Notebook, библиотеками анализа данных и возможностью монтирования локальных данных.

## Автор
[Ваше имя]

## Структура проекта
- `lab12-task2/` - Базовый образ с Jupyter
- `lab12-task3/` - Оптимизированный образ (alpine)
- `lab12-task4/` - Обучение и сохранение модели
- `lab12-task5/` - GPU поддержка (теория)

## Быстрый старт

### Установка Docker
Следуйте инструкции для вашей ОС:
- [Windows/Mac](https://docs.docker.com/desktop/)
- [Linux](https://docs.docker.com/engine/install/)

### Запуск Jupyter (Задание 2)
```bash
cd lab12-task2
docker build -t ds_lab:v1 .
docker run -p 8888:8888 -v $(pwd)/notebooks:/app/notebooks ds_lab:v1
