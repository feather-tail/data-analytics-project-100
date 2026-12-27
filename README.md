# Дашборд конверсий

[![hexlet-check](https://github.com/feather-tail/data-analytics-project-100/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/feather-tail/data-analytics-project-100/actions)

Проект показывает, как меняется конверсия из визита в регистрацию на сайте и в мобильных приложениях в дни с рекламой и без неё.

Учебный проект Хекслета: https://ru.hexlet.io/programs/data-analytics

## Стек

Python, Jupyter Notebook, pandas, requests, Matplotlib, python-dotenv.

## Установка

```bash
git clone https://github.com/feather-tail/data-analytics-project-100.git
cd data-analytics-project-100
python -m pip install -r requirements.txt
```

## Использование

В файле `.env` указаны адрес API и даты выгрузки. По умолчанию период охватывает март - август 2023 года.

Запустите ноутбук из корня проекта.

```bash
jupyter execute charts_project.ipynb
```

Ноутбук сохранит расчёты в `conversion.json` и `ads.json`, а графики в папку [charts](charts/). Выводы и рекомендации собраны в [презентации](presentation.pdf).

---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме. Этот репозиторий — один из таких проектов.
