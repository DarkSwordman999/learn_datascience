# Bank Marketing — Machine Learning Project

**Учебный проект по Machine Learning | Binary Classification**

## О проекте

Цель проекта — разработать ML-модель, которая будет предсказывать вероятность согласия клиента банка на оформление срочного депозита в рамках маркетинговой кампании.

Проект выполняется в образовательных целях с постепенным освоением основных этапов разработки моделей машинного обучения.

Основной акцент — не только на построении модели, но и на понимании данных, выборе алгоритмов, оценке качества и интерпретации результатов.

## Dataset

**Источник:** [UCI Machine Learning Repository — Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)

**Используемый файл:** `bank-full.csv`

Основные характеристики:

- Количество записей: 45 211
- Количество столбцов: 17 (включая целевую переменную)
- Количество признаков: 16
- Целевая переменная: `y`
- Тип задачи: Binary Classification

Целевая переменная `y` показывает, согласился ли клиент оформить срочный депозит (`yes` / `no`).

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Roadmap

### 1. Data Acquisition & Understanding

- [x] Загрузка датасета
- [x] Изучение структуры данных
- [x] Определение типов признаков
- [x] Первичная проверка пропусков
- [x] Первичная проверка дубликатов
- [ ] Анализ значений `unknown`
- [ ] Анализ распределения целевой переменной
- [ ] Формирование Initial Observations

### 2. Exploratory Data Analysis (EDA)

- [ ] Анализ распределений признаков
- [ ] Исследование категориальных переменных
- [ ] Исследование числовых переменных
- [ ] Анализ взаимосвязей признаков
- [ ] Анализ дисбаланса классов
- [ ] Выявление аномалий и выбросов

### 3. Data Preprocessing

- [ ] Обработка пропущенных и неизвестных значений
- [ ] Обработка дубликатов
- [ ] Кодирование категориальных признаков
- [ ] Подготовка числовых признаков
- [ ] Разделение данных на обучающую и тестовую выборки

### 4. Feature Engineering

- [ ] Анализ полезности признаков
- [ ] Создание новых признаков
- [ ] Проверка Data Leakage
- [ ] Отбор признаков

### 5. Baseline Model

- [ ] Создание простого baseline
- [ ] Обучение Logistic Regression
- [ ] Первичная оценка качества

### 6. Model Training

- [ ] Decision Tree
- [ ] Random Forest
- [ ] Gradient Boosting
- [ ] Сравнение моделей

### 7. Model Evaluation

- [ ] Accuracy
- [ ] Precision
- [ ] Recall
- [ ] F1-score
- [ ] ROC-AUC
- [ ] Confusion Matrix
- [ ] Анализ ошибок модели

### 8. Hyperparameter Optimization

- [ ] Grid Search / Random Search
- [ ] Оптимизация параметров
- [ ] Повторная оценка качества

### 9. Model Explainability

- [ ] Анализ Feature Importance
- [ ] Интерпретация предсказаний
- [ ] SHAP

### 10. Deployment

- [ ] Сохранение обученной модели
- [ ] Создание API или веб-интерфейса
- [ ] Демонстрация предсказаний

## Important Considerations

Особое внимание будет уделено проблеме Data Leakage.

В частности, признак `duration` (продолжительность последнего телефонного разговора) требует отдельного анализа: его использование может привести к утечке информации, если задача заключается в прогнозировании до начала разговора.

Также будет исследован дисбаланс целевой переменной и его влияние на выбор метрик качества.

## Project Structure

```text
bank-marketing-ml/
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── 01_data_acquisition.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_preprocessing.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_baseline_model.ipynb
│   ├── 06_model_training.ipynb
│   ├── 07_model_evaluation.ipynb
│   └── 08_model_optimization.ipynb
│
├── models/
│
├── reports/
│
├── src/
│
├── README.md
└── requirements.txt
