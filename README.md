# Kredly Homepage and Site Structure

Главная идея: Kredly должен сразу объяснять пользователю три вещи:

```text
1. Выбери страну.
2. Выбери финансовую задачу.
3. Если задача глобальная, используй глобальный инструмент.
```

## Files

```text
index.html   легкий HTML-набросок главной страницы
README.md    структура главной, страны, компании и глобальных разделов
```

## Homepage Structure

```text
HOME PAGE /
│
├── HEADER
│   ├── logo: Kredly
│   ├── Countries                  страны
│   ├── Products                   продукты
│   ├── Money transfers            денежные переводы
│   ├── Currencies                 валюты
│   ├── Companies                  компании
│   ├── Guides                     гайды
│   ├── Search                     поиск
│   └── Language                   EN / ES / FR
│
├── HERO
│   ├── banner                     позиционирующий баннер
│   ├── headline                   Global financial products, local markets
│   ├── short text                 что такое Kredly
│   └── popular links              несколько популярных входов без форм
│
├── COUNTRIES / MARKETS
│   ├── Mexico                     /es-mx/ + /en-mx/
│   ├── Colombia                   /es-co/ + /en-co/
│   ├── Peru                       /es-pe/ + /en-pe/
│   ├── United States              /en-us/ + /es-us/
│   └── Canada                     /en-ca/ + /fr-ca/
│
├── PRODUCTS
│   ├── Loans                      кредиты
│   ├── Credit cards               кредитные карты
│   ├── Personal loans             займы
│   ├── Bank accounts              банковские счета
│   ├── Deposits                   вклады
│   ├── Mortgages                  ипотека
│   ├── Insurance                  страхование
│   └── Investments                инвестиции
│
├── GLOBAL TOOLS
│   ├── Currency converter         валютный конвертер
│   ├── Exchange rates             курсы валют
│   ├── Money transfers            денежные переводы
│   ├── USD to BYN                 сколько USD в BYN
│   └── Transfer fee calculator    калькулятор комиссии перевода
│
├── COMPANIES
│   ├── Banks                      банки
│   ├── Lenders                    кредиторы
│   ├── MFO / microfinance         МФО
│   ├── Insurance companies        страховые компании
│   ├── Money transfer providers   сервисы переводов
│   └── Exchange services          обменники
│
├── GUIDES
│   ├── How to choose a loan       как выбрать кредит
│   ├── How credit cards work      как работают кредитные карты
│   ├── How money transfers work   как работают переводы
│   └── How exchange rates work    как работают курсы валют
│
└── FOOTER
    ├── Countries
    ├── Products
    ├── Global tools
    ├── Companies
    ├── Guides
    ├── About Kredly
    ├── Methodology
    ├── Affiliate disclosure
    ├── Privacy / Terms
    └── Languages                  EN / ES / FR
```

## What Each Block Does

```text
HEADER
Главная навигация. Должна вести не только в страны, но и в продукты,
компании, переводы, валюты и гайды.

HERO
Позиционирующий баннер. Без форм, калькуляторов и селекторов. Он объясняет,
что Kredly соединяет страны, продукты, компании, валюты и денежные переводы.

COUNTRIES / MARKETS
Входы в локальные рынки. Один рынок может иметь несколько языковых версий.

PRODUCTS
Коммерческие категории, которые зависят от страны: кредиты, карты, счета,
страхование, ипотека и прочее.

GLOBAL TOOLS
Инструменты, которые не принадлежат одной стране: курсы валют, конвертеры,
денежные переводы, валютные пары.

COMPANIES
Каталог брендов и локальных компаний: банки, МФО, страховые, обменники,
провайдеры денежных переводов.

GUIDES
Объясняющий слой: как выбрать продукт, как сравнивать условия, как работают
ставки, переводы и валютные курсы.

FOOTER
Полная навигация, юридические страницы, методология, disclosure, языки.
```

## Country Example

```text
/es-mx/  Mexico market
│
├── local header
│   ├── Mexico
│   ├── loans
│   ├── credit cards
│   ├── personal loans
│   ├── accounts
│   ├── insurance
│   ├── companies
│   └── calculators
│
├── market homepage
│   ├── top products
│   ├── popular categories
│   ├── top companies
│   ├── calculators
│   └── local guides
│
├── products
│   ├── loans/
│   ├── credit-cards/
│   ├── personal-loans/
│   ├── accounts/
│   ├── deposits/
│   ├── mortgages/
│   └── insurance/
│
├── companies/
│   ├── bbva/
│   ├── nu/
│   └── klar/
│
├── calculators/
│   ├── loan-calculator/
│   ├── mortgage-calculator/
│   └── credit-card-calculator/
│
├── money-transfers/
│   └── receive-from-united-states/
│       └── canonical -> /es/money-transfers/us-to-mx/
│
└── guides/
```

## Company Page Example

```text
/es-mx/companies/bbva/
│
├── company overview              описание компании
├── reviews                       отзывы
├── products in this country      продукты BBVA в Мексике
├── loans                         кредиты
├── cards                         карты
├── accounts                      счета
├── pros and cons                 плюсы / минусы
├── requirements                  требования
├── similar companies             похожие компании
└── FAQ
```

## Global vs Local URLs

```text
GLOBAL BRAND
/en/companies/bbva/

LOCAL BRAND PRESENCE
/es-mx/companies/bbva/
/es-co/companies/bbva/

GLOBAL MONEY TRANSFER CORRIDOR
/en/money-transfers/us-to-mx/

LOCAL TRANSFER ENTRY
/es-mx/money-transfers/receive-from-united-states/
canonical -> /es/money-transfers/us-to-mx/

GLOBAL CURRENCY PAIR
/en/currency-converter/usd-to-byn/

LOCAL PRODUCT CATEGORY
/es-mx/loans/
/es-mx/credit-cards/
/es-mx/insurance/
```

## Core Rules

```text
GLOBAL = между странами или над странами.
MARKET = внутри конкретной страны.
LANGUAGE = версия рынка, а не отдельный рынок.
COMPANY = один глобальный бренд + локальные страницы присутствия.
MONEY TRANSFER = один канонический коридор + локальные входы из стран.
```
