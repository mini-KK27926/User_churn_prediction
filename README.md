# User_churn_prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mini-KK27926/User_churn_prediction/blob/main/Предсказание_оттока_пользователей.ipynb)

Учебный ML-проект: предсказание оттока пользователей телеком-компании (бинарная классификация).

## Задача

По историческим данным о клиентах (стаж, тариф, подключённые услуги, способ оплаты)
предсказать, уйдёт ли клиент (`Churn = 1`) или останется (`Churn = 0`).

- **Тип задачи:** бинарная классификация
- **Целевая метрика:** ROC-AUC
- **Целевая переменная:** `Churn`

## Данные

Датасет содержит 5282 объекта и 20 признаков.

| Признак | Тип | Описание |
|---|---|---|
| `ClientPeriod` | числовой | Сколько месяцев клиент пользуется услугами |
| `MonthlySpending` | числовой | Ежемесячные траты |
| `TotalSpent` | числовой | Суммарные траты за всё время |
| `Sex` | категориальный | Пол |
| `IsSeniorCitizen` | бинарный | Пенсионер (0/1) |
| `HasPartner`, `HasChild` | категориальные | Семейное положение / дети |
| `HasPhoneService`, `HasMultiplePhoneNumbers` | категориальные | Телефонные услуги |
| `HasInternetService`, `HasOnlineSecurityService`, ... | категориальные | Интернет и доп. услуги |
| `HasContractPhone` | категориальный | Тип контракта (month-to-month / one year / two year) |
| `IsBillingPaperless` | категориальный | Электронный счёт |
| `PaymentMethod` | категориальный | Способ оплаты |
| `Churn` | бинарный | Целевая переменная |

Файлы:
- `train.csv` — обучающая выборка (с целевой переменной)
- `test.csv` — тестовая выборка (для предсказаний)
- `submission.csv` — шаблон сабмита


## Как запустить

### Локально

```bash
git clone https://github.com/mini-KK27926/User_churn_prediction.git
cd User_churn_prediction
pip install pandas numpy scikit-learn matplotlib gdown jupyter
jupyter notebook Предсказание_оттока_пользователей.ipynb
