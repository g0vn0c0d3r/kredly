# Kredly Micro Strategy

Финальная рабочая логика: язык стоит первым, страна стоит вторым, все локальные продукты живут внутри страны.

```text
/{language}/{country}/{section}/
```

Пример:

```text
/en/india/loans/
/en/india/credit-cards/
/en/india/money-transfers/
/en/india/money-transfers/to-germany/
```

## Global Structure

```text
KREDLY
│
├── GLOBAL LANGUAGE LAYER
│   глобальный языковой слой: то, что не зависит от страны проживания
│
│   ├── /
│   │   └── главная как навигационный вход
│   │
│   ├── /en/                       English (английский)
│   ├── /es/                       Spanish (испанский)
│   ├── /fr/                       French (французский)
│   ├── /pt/                       Portuguese (португальский)
│   │
│   ├── /en/countries/             страны
│   ├── /en/money-transfers/       общий каталог переводов
│   ├── /en/currency-converter/    валютный конвертер
│   ├── /en/exchange-rates/        курсы валют
│   ├── /en/companies/             глобальные бренды
│   ├── /en/calculators/           универсальные калькуляторы
│   └── /en/guides/                общие гайды
│
└── COUNTRY LAYER
    локальный слой: все, что зависит от страны

    └── /en/india/
        ├── loans/                 кредиты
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
        └── money-transfers/       переводы из этой страны
            ├── to-germany/        India → Germany
            ├── to-uae/            India → UAE
            ├── to-uk/             India → UK
            └── to-canada/         India → Canada
```

## Page Type Table

| Тип страницы | URL pattern | Пример | Индексация | Что делает |
| --- | --- | --- | --- | --- |
| Homepage (главная) | `/` | `/` | Да | Ведет в языки, страны, продукты и глобальные инструменты. |
| Language home (языковая главная) | `/{language}/` | `/en/` | Да | Глобальный вход на выбранном языке. |
| Global catalog (глобальный каталог) | `/{language}/{global-section}/` | `/en/countries/` | Да | Каталог стран, брендов, гайдов, валют или переводов. |
| Country home (страна) | `/{language}/{country}/` | `/en/india/` | Да | Главная страница страны со всеми локальными направлениями. |
| Country product (продукт страны) | `/{language}/{country}/{product}/` | `/en/india/loans/` | Да | Коммерческий раздел страны: кредиты, карты, счета, страховки. |
| Country company catalog (компании страны) | `/{language}/{country}/companies/` | `/en/india/companies/` | Да | Все банки, кредиторы, страховщики, fintech-компании страны. |
| Local company page (локальная компания) | `/{language}/{country}/companies/{brand}/` | `/en/india/companies/hdfc-bank/` | Да | Описание, продукты, рейтинг, отзывы, альтернативы компании в стране. |
| Money transfer hub (переводы страны) | `/{language}/{country}/money-transfers/` | `/en/india/money-transfers/` | Да | Разводящая страница переводов страны: исходящие, входящие, провайдеры. |
| Transfer corridor (коридор перевода) | `/{language}/{from-country}/money-transfers/to-{destination}/` | `/en/india/money-transfers/to-germany/` | Только сильные | Точная страница маршрута: India → Germany. |
| Rare corridor (редкий коридор) | tool state / query | `/en/money-transfers/?from=india&to=laos` | Нет | Работает в инструменте, но не идет в sitemap. |
| Global company (глобальный бренд) | `/{language}/companies/{brand}/` | `/en/companies/wise/` | Да | Общая страница международного бренда без привязки к одной стране. |

## Why This Structure

1. **Язык отдельно, страна отдельно.**
   `/en/india/` читается проще, чем `/en-in/`. В URL сразу видно: страница на English (английский), страна India (Индия).

2. **Страна становится главным контейнером.**
   Все продукты страны лежат рядом:

   ```text
   /en/india/loans/
   /en/india/credit-cards/
   /en/india/insurance/
   /en/india/companies/
   /en/india/money-transfers/
   ```

3. **Переводы не надо держать отдельным верхним слоем в URL.**
   Логически переводы остаются cross-border (международные), но физически они живут внутри страны-отправителя:

   ```text
   /en/india/money-transfers/to-germany/
   ```

   Это значит:

   ```text
   language: English (английский)
   from: India (Индия)
   to: Germany (Германия)
   ```

4. **Обратное направление не дублируется.**
   India → Germany и Germany → India это разные страницы:

   ```text
   /en/india/money-transfers/to-germany/
   /en/germany/money-transfers/to-india/
   ```

   У них разные отправители, провайдеры, условия, способы оплаты и поисковый интент.

5. **Country transfer hub закрывает широкий спрос.**
   Страница:

   ```text
   /en/india/money-transfers/
   ```

   должна закрывать запросы типа:

   ```text
   India money transfers
   send money to India
   money transfer India
   transfer providers India
   ```

   На ней должны быть:

   ```text
   /en/india/money-transfers/
   ├── send money to India
   ├── send money from India
   ├── popular outgoing routes
   ├── popular incoming routes
   ├── providers
   ├── ratings
   ├── reviews
   ├── fees / speed overview
   └── FAQ
   ```

6. **Коридоры индексируются только по спросу.**
   Не надо сразу создавать все пары стран. Редкие комбинации должны работать в инструменте, но не попадать в индекс.

## Money Transfers

```text
MONEY TRANSFERS
│
├── /en/money-transfers/
│   общий каталог переводов
│
├── /en/india/money-transfers/
│   страна-хаб
│
├── /en/india/money-transfers/to-germany/
│   India → Germany
│
└── /en/germany/money-transfers/to-india/
    Germany → India
```

### Country Transfer Hub

```text
/en/india/money-transfers/
│
├── Main intent
│   └── Send money to India
│
├── Popular outgoing routes
│   ├── India → UAE
│   ├── India → Germany
│   ├── India → UK
│   └── India → Canada
│
├── Popular incoming routes
│   ├── UAE → India
│   ├── Germany → India
│   ├── UK → India
│   └── Canada → India
│
├── Providers
├── Provider ratings
├── Reviews
├── Fees and speed overview
├── How to compare providers
└── FAQ
```

### Corridor Page

```text
/en/india/money-transfers/to-germany/
│
├── India → Germany
├── amount selector
├── provider comparison
├── fees
├── speed
├── payment methods
├── payout methods
├── provider ratings
├── reviews
├── FAQ
└── methodology
```

## Language Versions

Для сильных страниц можно делать языковые версии. Но язык не должен ломать структуру страны.

```text
India → Germany
│
├── /en/india/money-transfers/to-germany/
│   English (английский)
│
├── /hi/india/money-transfers/to-germany/
│   Hindi (хинди), язык страны отправления
│
└── /de/india/money-transfers/to-germany/
    German (немецкий), язык страны назначения
```

Стартовое правило по языкам:

```text
Для country hubs:
├── English (английский)
├── основной язык страны
└── дополнительные топ-языки только по спросу

Для corridor pages:
├── English (английский)
├── язык страны отправления
└── язык страны назначения
```

Если языки совпадают, дубль не делаем.

```text
Spain → Mexico
├── /en/spain/money-transfers/to-mexico/
└── /es/spain/money-transfers/to-mexico/
```

## Indexing Rules

Для старта можно взять 50 стран.

```text
50 countries
│
├── English country pages
│   └── 50 pages
│
├── English country transfer hubs
│   └── 50 pages
│
└── English corridor pages
    └── max 50 × 49 = 2450 pages
```

Но все 2450 коридоров сразу индексировать не надо.

```text
Start index:
├── 50 country homes
├── 50 money transfer hubs
├── core product categories by country
└── 300-700 strong corridor pages

Noindex:
└── rare corridor combinations inside the tool
```

## What Not To Do

```text
Не использовать /en-mx/ как базовую модель.
Не смешивать language и country в одном префиксе.
Не делать /en-us/ и /en-de/ для переводов.
Не создавать все 150 × 149 × languages коридоры в индекс.
Не делать reviews отдельным дублем сайта.
Не использовать underscores в URL.
```

Лучше:

```text
/en/india/credit-cards/
не /en/india/credit_cards/

/en/india/money-transfers/to-germany/
не /en-in/money-transfers/to-germany/
```

## Sources

```text
sources/pro-gpt-architecture-recommendation.txt
сырой внешний черновик от Pro GPT, сохранен как reference, не как финальная схема
```
