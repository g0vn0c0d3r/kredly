# Kredly Short Architecture

Коротко: я бы брал модель из трех слоев. Она проще масштабируется на весь мир и не смешивает разные типы страниц.

```text
KREDLY
│
├── 1. GLOBAL LAYER
│   глобальный слой: то, что не зависит от резидентства
│
│   ├── /
│   │   └── главная как навигационный вход
│   │
│   ├── /en/                       English (английский)
│   ├── /es/                       Spanish (испанский)
│   ├── /fr/                       French (французский)
│   │
│   ├── markets/                   страны и рынки
│   ├── currency-converter/         валютный конвертер
│   ├── exchange-rates/             курсы валют
│   ├── companies/                  глобальные бренды
│   ├── calculators/                универсальные калькуляторы
│   └── guides/                     общие гайды
│
├── 2. LOCAL MARKETS
│   локальные рынки: продукты, которые зависят от страны
│
│   ├── /en-us/                     United States, English (США, английский)
│   ├── /es-us/                     United States, Spanish (США, испанский)
│   ├── /es-mx/                     Mexico, Spanish (Мексика, испанский)
│   ├── /en-mx/                     Mexico, English (Мексика, английский)
│   ├── /en-ca/                     Canada, English (Канада, английский)
│   └── /fr-ca/                     Canada, French (Канада, французский)
│
│   Внутри страны:
│   ├── loans / prestamos           кредиты и займы
│   ├── cards / tarjetas            карты
│   ├── accounts                    счета и вклады
│   ├── mortgages                   ипотека
│   ├── insurance                   страхование
│   ├── investments                 инвестиции
│   ├── payments                    платежи и кошельки
│   ├── companies                   компании в стране
│   ├── calculators                 локальные калькуляторы
│   └── guides                      локальные гайды
│
└── 3. CROSS-BORDER LAYER
    международные коридоры: то, что связывает две страны

    ├── /en/india/money-transfers/
    │   India transfer hub (страница переводов Индии)
    │
    ├── /en/india/money-transfers/to-germany/
    │   India to Germany (Индия → Германия)
    │
    ├── /en/germany/money-transfers/to-india/
    │   Germany to India (Германия → Индия)
    │
    └── international providers
        Wise, Western Union, Remitly, MoneyGram
```

## Главная

```text
HOME /
│
├── HEADER
│   ├── logo
│   ├── Countries                  страны
│   ├── Products                   продукты
│   ├── Money transfers            денежные переводы
│   ├── Currencies                 валюты
│   ├── Companies                  компании
│   ├── Guides                     гайды
│   ├── Search                     поиск
│   └── Language                   язык
│
├── HERO
│   └── баннер: что такое Kredly, без форм и калькуляторов
│
├── COUNTRIES / MARKETS
│   └── входы в страны и языки
│
├── LOCAL PRODUCTS
│   └── кредиты, карты, счета, страховки, ипотека
│
├── GLOBAL TOOLS
│   └── валюты, курсы, калькуляторы, глобальные гайды
│
├── CROSS-BORDER
│   └── популярные направления денежных переводов
│
├── COMPANIES
│   └── глобальные бренды + локальные страницы компаний
│
└── FOOTER
    └── методология, disclosure, политика, языки, страны
```

## Пример Страны

```text
/es-mx/  Mexico, Spanish (Мексика, испанский)
│
├── prestamos/                     кредиты и займы
│   ├── personales/                персональные кредиты
│   ├── en-linea/                  онлайн-займы
│   └── sin-buro/                  без Buró de Crédito
│
├── tarjetas/                      карты
│   ├── credito/                   кредитные карты
│   ├── debito/                    дебетовые карты
│   └── sin-anualidad/             без годовой комиссии
│
├── cuentas-y-ahorro/              счета и накопления
├── hipotecas/                     ипотека
├── seguros/                       страхование
├── inversiones-y-retiro/          инвестиции и пенсия
├── pagos-y-cambio/                платежи и обмен
├── empresas/                      компании
├── calculadoras/                  локальные калькуляторы
├── transferencias/                входы в переводы
└── guias/                         локальные гайды
```

## Примеры URL

```text
GLOBAL LANGUAGE
/en/
/es/
/fr/

LOCAL MARKET
/es-mx/prestamos/
/en-mx/loans/
/en-us/credit-cards/
/fr-ca/cartes-de-credit/

CURRENCY PAIR
/en/currency-converter/usd-to-byn/
/es/conversor-de-divisas/usd-a-mxn/

MONEY TRANSFER CORRIDOR
/en/india/money-transfers/to-germany/
/en/germany/money-transfers/to-india/
/es/mexico/money-transfers/to-guatemala/
/pt/brazil/money-transfers/to-portugal/

GLOBAL COMPANY
/en/companies/bbva/

LOCAL COMPANY
/es-mx/empresas/bbva/
/es-mx/empresas/bbva/prestamo-personal/
```

## Money Transfers Micro Strategy

```text
Для денежных переводов используем отдельную URL-логику.
Не /en-us/ и не /en-de/.

Формула:
/{language}/{from-country}/money-transfers/to-{destination}/

Почему:
├── language                  язык страницы
├── from-country              страна отправления
└── to-destination            страна назначения
```

```text
ENGLISH EXAMPLE

/en/india/money-transfers/
│   разводящая страница страны
│
├── /en/india/money-transfers/to-germany/
│   India → Germany
│
├── /en/india/money-transfers/to-uae/
│   India → UAE
│
└── /en/india/money-transfers/to-uk/
    India → UK

/en/germany/money-transfers/
│   разводящая страница страны
│
└── /en/germany/money-transfers/to-india/
    Germany → India
```

```text
Что есть на country transfer hub:

/en/india/money-transfers/
├── популярные исходящие направления
│   ├── India → UAE
│   ├── India → Germany
│   └── India → UK
│
├── популярные входящие направления
│   ├── UAE → India
│   ├── Germany → India
│   └── UK → India
│
├── провайдеры
├── рейтинги
├── отзывы
├── комиссии / скорость в целом
└── FAQ
```

```text
Языки для сильного коридора:

India → Germany
├── /en/india/money-transfers/to-germany/
│   English (английский)
│
├── /hi/india/money-transfers/to-germany/
│   Hindi (хинди), язык страны отправления
│
└── /de/india/money-transfers/to-germany/
    German (немецкий), язык страны назначения
```

```text
Правило индексации:

50 стран на English:
├── 50 country transfer hubs
└── максимум 50 × 49 = 2450 corridor pages

На старте:
├── все 50 country transfer hubs
└── только 300-700 сильных corridor pages

Редкие пары:
└── доступны в инструменте, но noindex и не в sitemap
```

## Правила

```text
Если продукт зависит от страны проживания:
→ кладем в LOCAL MARKET.

Если страница связывает две страны:
→ кладем в CROSS-BORDER.

Если страница не зависит от страны:
→ кладем в GLOBAL LAYER.

Язык и страна не одно и то же:
→ /es/ это глобальный испанский,
→ /es-mx/ это Мексика на испанском,
→ /en-mx/ это Мексика на английском.

Валютные пары не размножаем по странам:
→ /en/currency-converter/usd-to-mxn/
→ не /en-us/currency-converter/usd-to-mxn/

Отзывы не выносим в отдельный дубль сайта:
→ отзывы живут на странице компании.
```
