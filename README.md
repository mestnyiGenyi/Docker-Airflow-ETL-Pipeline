# Docker-Airflow ETL Pipeline для данных о погоде

## 📌 Описание проекта
Готовый ETL-процесс на Apache Airflow, который:
- **Извлекает** данные об облачности с API World Weather Online (WWO)
- **Трансформирует** их с учетом временных зон (местное время точки, московское время)
- **Загружает** результаты в PostgreSQL (таблица `clouds_value`)

Проект предназначен для регулярного сбора прогнозов облачности (каждую минуту) с горизонтом 48 часов.

## 🏗 Структура проекта
docker-airflow/
├── dags/
│ └── load_weather_wwo.py # Основной DAG с ETL-логикой
├── config/
├── script/
├── docker-compose-CeleryExecutor.yml # Конфигурация с Celery
├── docker-compose-LocalExecutor.yml # Конфигурация с LocalExecutor
├── Dockerfile
└── database.env # Переменные для PostgreSQL

## 🔄 ETL Pipeline

### 1. Extract (`extract_data`)
- Запрос к API World Weather Online
- Параметры: координаты (47.939, 46.681), почасовой прогноз на 2 дня
- Сохранение JSON-ответа в XCom

### 2. Transform (`transform_data`)
- Фильтрация данных на 48 часов вперед
- Корректировка временных зон:
  - UTC → местное время точки (+4)
  - UTC → московское время (+3)
- Создание DataFrame с колонками:
  - `cloud_cover` - облачность (%)
  - `date_to` - время прогноза (по Москве)
  - `date_from` - время запроса (по Москве)
  - `processing_date` - время обработки

### 3. Load
- `create_clouds_value_table` - создание таблицы в PostgreSQL
- `insert_clouds_table` - вставка 5 строк с данными
  
## 📊 Схема данных PostgreSQL
CREATE TABLE clouds_value (
    clouds FLOAT NOT NULL,
    date_to TIMESTAMP NOT NULL,
    date_from TIMESTAMP NOT NULL,
    processing_date TIMESTAMP NOT NULL
);

## ⚙️ Конфигурация

### Ключевые параметры в DAG

1) lat = 47.939, lng = 46.681 - координаты точки
2) horizont_hours = 48 - горизонт прогноза
3) schedule_interval = '*/1 * * * *' - запуск каждую минуту
4) Временные зоны: московская +3, местная +4

## Переменные Airflow

KEY_API_WWO - API ключ для World Weather Online

## 🐳 Особенности Docker-развертывания

Используется CeleryExecutor для распределенного выполнения задач
PostgreSQL как метастора и для хранения результатов
Все компоненты оркестрируются через Docker Compose
