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

    ├── /en-us/money-transfers/to-mexico/
    │   USA to Mexico (США → Мексика)
    │
    ├── /es-us/envios-de-dinero/a-mexico/
    │   USA to Mexico, Spanish (США → Мексика, испанский)
    │
    ├── /es-mx/envios-de-dinero/a-estados-unidos/
    │   Mexico to USA (Мексика → США)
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
/en-us/money-transfers/to-mexico/
/es-us/envios-de-dinero/a-mexico/
/es-mx/envios-de-dinero/a-estados-unidos/

GLOBAL COMPANY
/en/companies/bbva/

LOCAL COMPANY
/es-mx/empresas/bbva/
/es-mx/empresas/bbva/prestamo-personal/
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
