# Микро-стратегия Kredly

Финальная рабочая логика: язык стоит первым, страна стоит вторым, все локальные продукты живут внутри страны.

```text
/{language}/{country}/{section}/
```

Пример:

```text
/en/mexico/loans/
/en/mexico/loans/personal-loans/
/en/mexico/loans/personal-loans/mexico-city/
/en/mexico/credit-cards/
/en/mexico/money-transfers/
/en/mexico/money-transfers/to-canada/
```

## Общая структура

```text
KREDLY
│
├── ГЛОБАЛЬНЫЙ ЯЗЫКОВОЙ СЛОЙ
│   глобальный языковой слой: то, что не зависит от страны проживания
│
│   ├── /
│   │   └── главная как навигационный вход
│   │
│   ├── /en/                       English (английский)
│   ├── /es/                       Spanish (испанский)
│   │
│   ├── /en/countries/             страны
│   │   ├── popular countries      популярные страны
│   │   │   ├── Mexico (Мексика)       /en/mexico/
│   │   │   ├── Colombia (Колумбия)    /en/colombia/
│   │   │   ├── Peru (Перу)            /en/peru/
│   │   │   ├── Philippines (Филиппины)
│   │   │   │   /en/philippines/
│   │   │   └── UAE (ОАЭ)              /en/uae/
│   │   ├── by region              по регионам
│   │   └── all countries          все страны
│   │
│   ├── /en/products/              продукты
│   │   ├── loans/                 кредиты
│   │   │   ├── personal-loans/    потребительские кредиты
│   │   │   ├── student-loans/     студенческие кредиты
│   │   │   ├── business-loans/    кредиты для бизнеса
│   │   │   ├── car-loans/         автокредиты
│   │   │   └── no-interest-loans/ кредиты без процентов
│   │   ├── credit-cards/          кредитные карты
│   │   ├── bank-accounts/         банковские счета
│   │   ├── insurance/             страхование
│   │   └── mortgages/             ипотека
│   │
│   ├── /en/money-transfers/       общий каталог переводов
│   │   ├── popular destinations   популярные страны назначения
│   │   │   ├── to Mexico (в Мексику)
│   │   │   │   /en/mexico/money-transfers/
│   │   │   ├── to Philippines (на Филиппины)
│   │   │   │   /en/philippines/money-transfers/
│   │   │   └── to Colombia (в Колумбию)
│   │   │       /en/colombia/money-transfers/
│   │   ├── popular corridors      популярные коридоры
│   │   │   ├── Canada → Mexico (Канада → Мексика)
│   │   │   │   /en/canada/money-transfers/to-mexico/
│   │   │   ├── Spain → Mexico (Испания → Мексика)
│   │   │   │   /en/spain/money-transfers/to-mexico/
│   │   │   └── Mexico → Canada (Мексика → Канада)
│   │   │       /en/mexico/money-transfers/to-canada/
│   │   └── all transfer routes    все направления через инструмент
│   │
│   ├── /en/currency-converter/    валютный конвертер
│   │   ├── popular currencies     популярные валюты
│   │   │   ├── USD
│   │   │   ├── EUR
│   │   │   ├── GBP
│   │   │   └── MXN
│   │   ├── popular pairs          популярные пары
│   │   │   ├── USD to MXN
│   │   │   ├── EUR to INR
│   │   │   └── GBP to PHP
│   │   └── all currencies         все валюты
│   │
│   ├── /en/exchange-rates/        курсы валют
│   ├── /en/companies/             глобальные бренды
│   ├── /en/calculators/           универсальные калькуляторы
│   └── /en/guides/                общие гайды
│
└── СТРАНОВОЙ СЛОЙ
    локальный слой: все, что зависит от страны

    └── /en/mexico/
        ├── loans/                 кредиты
        │   ├── personal-loans/    потребительские кредиты
        │   │   ├── mexico-city/   Мехико
        │   │   ├── guadalajara/   Гвадалахара
        │   │   └── monterrey/     Монтеррей
        │   ├── student-loans/     студенческие кредиты
        │   ├── business-loans/    кредиты для бизнеса
        │   ├── car-loans/         автокредиты
        │   └── no-interest-loans/ кредиты без процентов
        ├── credit-cards/          кредитные карты
        ├── bank-accounts/         банковские счета
        ├── deposits/              вклады
        ├── mortgages/             ипотека
        ├── insurance/             страхование
        ├── investments/           инвестиции
        ├── payments/              платежи и кошельки
        ├── companies/             компании в стране
        ├── calculators/           локальные калькуляторы
        ├── guides/                локальные гайды
        └── money-transfers/       хаб переводов Мексики
            ├── входящие направления
            │   ├── United States → Mexico (США → Мексика)
            │   │   /en/united-states/money-transfers/to-mexico/
            │   ├── Canada → Mexico (Канада → Мексика)
            │   │   /en/canada/money-transfers/to-mexico/
            │   └── Spain → Mexico (Испания → Мексика)
            │       /en/spain/money-transfers/to-mexico/
            │
            └── исходящие направления
                ├── to-united-states/
                │   Mexico → United States (Мексика → США)
                ├── to-canada/     Mexico → Canada (Мексика → Канада)
                └── to-spain/      Mexico → Spain (Мексика → Испания)
```

## Таблица типов страниц

| Тип страницы | URL-шаблон | Пример | Индексация | Что делает |
| --- | --- | --- | --- | --- |
| Главная | `/` | `/` | Да | Ведет в языки, страны, продукты и глобальные инструменты. |
| Языковая главная | `/{language}/` | `/en/` | Да | Глобальный вход на выбранном языке. |
| Глобальный каталог | `/{language}/{global-section}/` | `/en/countries/` | Да | Каталог стран, продуктов, брендов, гайдов, валют или переводов. |
| Глобальный продуктовый каталог | `/{language}/products/{product}/` | `/en/products/loans/` | Да | Объясняет продукт как категорию и ведет в страны, где этот продукт сравнивается. |
| Главная страны | `/{language}/{country}/` | `/en/mexico/` | Да | Главная страница страны со всеми локальными направлениями. |
| Продукт страны | `/{language}/{country}/{product}/` | `/en/mexico/loans/` | Да | Коммерческий раздел страны: кредиты, карты, счета, страховки. |
| Подтип продукта в стране | `/{language}/{country}/{product}/{subtype}/` | `/en/mexico/loans/personal-loans/` | Да | Более точная коммерческая страница: потребительские, студенческие, бизнес, авто, без процентов. |
| Продукт в городе | `/{language}/{country}/{product}/{subtype}/{city}/` | `/en/mexico/loans/personal-loans/mexico-city/` | Только сильные | Городская страница под локальный спрос: офферы могут пересекаться, но нужен локальный слой. |
| Компании страны | `/{language}/{country}/companies/` | `/en/mexico/companies/` | Да | Все банки, кредиторы, страховщики и fintech-компании страны. |
| Страница компании в стране | `/{language}/{country}/companies/{brand}/` | `/en/mexico/companies/bbva/` | Да | Описание, продукты, рейтинг, отзывы, альтернативы компании в стране. |
| Хаб переводов страны | `/{language}/{country}/money-transfers/` | `/en/mexico/money-transfers/` | Да | Разводящая страница переводов страны: исходящие, входящие, провайдеры. |
| Коридор перевода | `/{language}/{from-country}/money-transfers/to-{destination}/` | `/en/mexico/money-transfers/to-canada/` | Только сильные | Точная страница маршрута: Mexico → Canada (Мексика → Канада). |
| Редкий коридор | состояние инструмента / параметры | `/en/money-transfers/?from=mexico&to=laos` | Нет | Работает в инструменте, но не идет в sitemap. |
| Глобальный бренд | `/{language}/companies/{brand}/` | `/en/companies/wise/` | Да | Общая страница международного бренда без привязки к одной стране. |

## Почему такая структура

1. **Язык отдельно, страна отдельно.**
   `/en/mexico/` читается проще, чем `/en-mx/`. В URL сразу видно: страница на English (английский), страна Mexico (Мексика).

2. **Глобальные продукты нужны как навигация, а не как коммерческий дубль.**
   Верхний раздел:

   ```text
   /en/products/
   /en/products/loans/
   /en/products/credit-cards/
   ```

   отвечает на вопрос “что это за продукт и в каких странах его смотреть”. Он не должен дублировать локальные рейтинги банков и предложений.

3. **Страна становится главным контейнером для коммерческих страниц.**
   Все продукты страны лежат рядом:

   ```text
   /en/mexico/loans/
   /en/mexico/loans/personal-loans/
   /en/mexico/loans/personal-loans/mexico-city/
   /en/mexico/credit-cards/
   /en/mexico/insurance/
   /en/mexico/companies/
   /en/mexico/money-transfers/
   ```

   То есть:

   ```text
   /en/products/loans/    каталог категории
   /en/mexico/loans/      сравнение кредитов в Мексике
   ```

4. **Кредиты можно раскрывать глубже: продукт → подтип → город.**
   Для кредитов нормальная вложенность такая:

   ```text
   /en/mexico/loans/
   ├── personal-loans/             потребительские кредиты
   │   ├── mexico-city/            Мехико
   │   ├── guadalajara/            Гвадалахара
   │   └── monterrey/              Монтеррей
   ├── student-loans/              студенческие кредиты
   ├── business-loans/             кредиты для бизнеса
   ├── car-loans/                  автокредиты
   └── no-interest-loans/          кредиты без процентов
   ```

   Городская страница нужна не потому, что офферы полностью уникальные. Часто предложения будут сильно пересекаться. Городская ценность должна быть в другом: локальный интент, городские отзывы, офисы/адреса, локальные провайдеры, соседние города, региональные FAQ.

5. **Города индексируются выборочно.**
   На старте не надо делать страницы под каждый город страны. Правило:

   ```text
   Индексировать:
   ├── столица и крупнейшие города
   ├── города-миллионники, если они есть в стране
   ├── города с поисковым спросом по продукту
   └── города, где есть локальные офферы, офисы, отзывы или отличия

   Не индексировать:
   └── города без спроса и без локальной добавленной ценности
   ```

   Для Мексики пример стартового набора:

   ```text
   mexico-city/
   guadalajara/
   monterrey/
   puebla/
   tijuana/
   leon/
   ```

6. **Страны, переводы и валюты в верхнем слое раскрываются через популярные входы.**
   В глобальной навигации не надо показывать все страны, все валюты и все пары направлений. Там должны быть:

   ```text
   /en/countries/            популярные страны + регионы + все страны
   /en/money-transfers/      популярные страны назначения + сильные коридоры + инструмент
   /en/currency-converter/   популярные валюты + популярные пары + все валюты
   ```

   Так главная структура остается понятной, но пользователь сразу видит живые входы в самые важные разделы.

7. **Сначала идет страновой хаб переводов.**
   Страница:

   ```text
   /en/mexico/money-transfers/
   ```

   закрывает широкий спрос вокруг Мексики:

   ```text
   Mexico money transfers (денежные переводы Мексика)
   send money to Mexico (отправить деньги в Мексику)
   send money from Mexico (отправить деньги из Мексики)
   money transfer Mexico (денежный перевод Мексика)
   transfer providers Mexico (провайдеры переводов Мексика)
   ```

   На ней должны быть:

   ```text
   /en/mexico/money-transfers/
   ├── отправить деньги в Мексику
   ├── отправить деньги из Мексики
   ├── популярные входящие направления
   ├── популярные исходящие направления
   ├── провайдеры
   ├── рейтинги
   ├── отзывы
   ├── комиссии и скорость
   └── FAQ
   ```

8. **Потом идут коридоры переводов.**
   Переводы не надо держать отдельным верхним слоем в URL. Логически они международные, но физически живут внутри страны-отправителя:

   ```text
   /en/mexico/money-transfers/to-canada/
   ```

   Это значит:

   ```text
   язык: English (английский)
   from: Mexico (Мексика)
   to: Canada (Канада)
   ```

9. **Обратное направление не дублируется.**
   Mexico → Canada и Canada → Mexico это разные страницы:

   ```text
   /en/mexico/money-transfers/to-canada/
   /en/canada/money-transfers/to-mexico/
   ```

   У них разные отправители, провайдеры, условия, способы оплаты и поисковый интент.

10. **Коридоры индексируются только по спросу.**
   Не надо сразу создавать все пары стран. Редкие комбинации должны работать в инструменте, но не попадать в индекс.

## Денежные переводы

```text
ДЕНЕЖНЫЕ ПЕРЕВОДЫ
│
├── /en/mexico/money-transfers/
│   страновой хаб переводов Мексики
│   │
│   ├── входящие направления
│   │   ├── United States → Mexico (США → Мексика)
│   │   │   /en/united-states/money-transfers/to-mexico/
│   │   ├── Canada → Mexico (Канада → Мексика)
│   │   │   /en/canada/money-transfers/to-mexico/
│   │   └── Spain → Mexico (Испания → Мексика)
│   │       /en/spain/money-transfers/to-mexico/
│   │
│   └── исходящие направления
│       ├── /en/mexico/money-transfers/to-united-states/
│       │   Mexico → United States (Мексика → США)
│       ├── /en/mexico/money-transfers/to-canada/
│       │   Mexico → Canada (Мексика → Канада)
│       └── /en/mexico/money-transfers/to-spain/
│           Mexico → Spain (Мексика → Испания)
│
└── /en/money-transfers/
    общий каталог и инструмент всех направлений
```

### Страновой хаб переводов

```text
/en/mexico/money-transfers/
│
├── главный интент
│   └── send money to Mexico (отправить деньги в Мексику)
│
├── популярные входящие направления
│   ├── United States → Mexico (США → Мексика)
│   ├── Canada → Mexico (Канада → Мексика)
│   └── Spain → Mexico (Испания → Мексика)
│
├── популярные исходящие направления
│   ├── Mexico → United States (Мексика → США)
│   ├── Mexico → Canada (Мексика → Канада)
│   └── Mexico → Spain (Мексика → Испания)
│
├── провайдеры
├── рейтинги провайдеров
├── отзывы
├── комиссии и скорость
├── как сравнивать провайдеров
└── FAQ
```

### Страница коридора

```text
/en/mexico/money-transfers/to-canada/
│
├── Mexico → Canada (Мексика → Канада)
├── выбор суммы
├── сравнение провайдеров
├── комиссии
├── скорость
├── способы оплаты
├── способы получения
├── рейтинги провайдеров
├── отзывы
├── FAQ
└── методология
```

## Языковые версии

Для сильных страниц можно делать языковые версии. Но язык не должен ломать структуру страны.

```text
Mexico → Canada
│
├── /en/mexico/money-transfers/to-canada/
│   English (английский)
│
└── /es/mexico/money-transfers/to-canada/
    Spanish (испанский)
```

Стартовое правило по языкам:

```text
Для country hubs:
├── English (английский)
└── Spanish (испанский), если страна или аудитория связана с испанским

Для corridor pages:
├── English (английский)
└── Spanish (испанский), если есть спрос на испанском
```

Если языки совпадают, дубль не делаем.

```text
Spain → Mexico
├── /en/spain/money-transfers/to-mexico/
└── /es/spain/money-transfers/to-mexico/
```

## Правила индексации

Для старта можно взять 50 стран.

```text
50 стран
│
├── страницы стран на English (английском)
│   └── 50 страниц
│
├── хабы переводов стран на English (английском)
│   └── 50 страниц
│
└── коридорные страницы на English (английском)
    └── максимум 50 × 49 = 2450 страниц
```

Но все 2450 коридоров сразу индексировать не надо.

```text
Стартовый индекс:
├── 50 главных страниц стран
├── 50 хабов денежных переводов
├── основные продуктовые категории по странам
├── сильные подтипы продуктов по странам
├── городские страницы только для крупнейших городов и спроса
└── 300-700 сильных коридорных страниц

Noindex:
├── редкие комбинации коридоров внутри инструмента
└── городские страницы без спроса и локальной ценности
```

## Что не делать

```text
Не использовать /en-mx/ как базовую модель.
Не смешивать язык и страну в одном префиксе.
Не делать /en-us/ и /en-de/ для переводов.
Не создавать все 150 × 149 × языков коридоры в индекс.
Не создавать все города страны под каждый продукт автоматически.
Не делать отзывы отдельным дублем сайта.
Не использовать underscores в URL.
Не использовать students-loans вместо student-loans.
```

Лучше:

```text
/en/mexico/credit-cards/
не /en/mexico/credit_cards/

/en/mexico/money-transfers/to-canada/
не /en-mx/money-transfers/to-canada/

/en/mexico/loans/student-loans/
не /en/mexico/loans/students-loans/
```

## Источники

```text
sources/pro-gpt-architecture-recommendation.txt
сырой внешний черновик от Pro GPT, сохранен как справочный источник, не как финальная схема

https://bankiros.ru/zaymy/bez-procentov/novosibirsk
конкурентный пример: категория + подтип + город; офферы могут пересекаться, но городская страница должна добавлять локальную ценность
```
