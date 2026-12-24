# Хліб по областях — дашборд на Streamlit

[![tests](https://github.com/NikoriakViktor/streamlit-bread-dashboard/actions/workflows/tests.yml/badge.svg)](https://github.com/NikoriakViktor/streamlit-bread-dashboard/actions/workflows/tests.yml)

Де в Україні продукти подорожчали найбільше? Фонд вирішує, куди везти допомогу першою. Три сторінки: зміна ціни за областями, динаміка по місяцях, таблиця з CSV для звіту.

![Дашборд «Хліб по областях»](docs/screenshot.png)

📖 Як зібрати його крок за кроком — розділ книги [«Streamlit: дашборд для Марти Петрівни»](https://nikoriak.dev/data-science-visualization/dashboards/streamlit/).

## Запуск

```bash
git clone https://github.com/NikoriakViktor/streamlit-bread-dashboard.git
cd streamlit-bread-dashboard
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run streamlit_app.py     # фінальний застосунок
streamlit run step_04_filters.py   # або будь-який крок
```

## Що тут

| Файл | Що робить |
|---|---|
| `step_01_hello.py` … `step_09_state.py` | кроки з книги, кожен запускається окремо |
| `streamlit_app.py`, `app_pages/` | фінальний застосунок: фільтри + три сторінки |
| `bread_data.py` | читання й обробка даних, без Streamlit |
| `charts.py` | графіки Plotly |
| `app_data.py` | кеш і фільтри, спільні для сторінок |
| `.streamlit/config.toml` | тема |
| `data/` | ціни WFP |
| `tests/` | `pytest`: логіка й інтерфейс (`AppTest`) |
| `Dockerfile` | образ |

## Тести

```bash
pip install pytest
pytest            # з цієї папки
```

## Docker

```bash
docker build -t bread-dashboard .
docker run --rm -p 8501:8501 bread-dashboard
```

## Розмістити у Streamlit Community Cloud

1. Зроби fork цього репозиторію (або візьми свій).
2. На [share.streamlit.io](https://share.streamlit.io) увійди через GitHub і натисни **Create app**.
3. Вкажи репозиторій `NikoriakViktor/streamlit-bread-dashboard`, гілку `main`, файл `streamlit_app.py`. Python — 3.12.
4. Обери адресу застосунку й натисни **Deploy**.

Секретів і бази даних не потрібно. Після 12 годин без відвідувачів застосунок засинає; будь-хто може розбудити його кнопкою на сторінці. Докладніше — [документація Streamlit](https://docs.streamlit.io/deploy/streamlit-community-cloud).

## Дані, ліцензія, автор

Ціни — [WFP Food Prices for Ukraine](https://data.humdata.org/dataset/wfp-food-prices-for-ukraine), World Food Programme, [CC BY 3.0 IGO](https://creativecommons.org/licenses/by/3.0/igo/); файл `data/wfp_food_prices_ukr.csv` не змінено. Код — [MIT](LICENSE).

[Viktor Nikoriak](https://nikoriak.dev/about/) · книга [«Data Science і візуалізація»](https://nikoriak.dev/data-science-visualization/)
