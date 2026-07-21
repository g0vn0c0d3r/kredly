# Kredly Architecture Scheme

Главная логика: Kredly делится на глобальный слой и локальные рынки.

## Files

```text
index.html   легкий HTML-набросок главной страницы
README.md    архитектурная схема и правила
```

```text
KREDLY
│
├── HOME /
│   ├── выбрать страну
│   ├── выбрать язык
│   ├── выбрать финансовую задачу
│   └── перейти в глобальный инструмент
│
├── GLOBAL
│   ├── /en/                         English (английский)
│   ├── /es/                         Spanish (испанский)
│   ├── /pt/                         Portuguese (португальский)
│   ├── /fr/                         French (французский)
│   ├── money-transfers/             денежные переводы
│   ├── currency-converter/          валютный конвертер
│   ├── countries/                   страны
│   ├── companies/                   глобальные компании
│   ├── calculators/                 универсальные калькуляторы
│   └── guides/                      глобальные гайды
│
└── WORLD MARKETS
    ├── Latin America                Латинская Америка
    │   ├── Mexico                   /es-mx/ + /en-mx/
    │   ├── Colombia                 /es-co/ + /en-co/
    │   ├── Peru                     /es-pe/ + /en-pe/
    │   ├── Chile                    /es-cl/ + /en-cl/
    │   └── Argentina                /es-ar/ + /en-ar/
    │
    ├── North America                Северная Америка
    │   ├── United States            /en-us/ + /es-us/
    │   └── Canada                   /en-ca/ + /fr-ca/
    │
    ├── Europe                       Европа
    ├── Asia-Pacific                 Азиатско-Тихоокеанский регион
    ├── Middle East                  Ближний Восток
    └── Africa                       Африка
```

## Правила

```text
GLOBAL = между странами или над странами.
MARKET = локальные финансовые продукты внутри одной страны.
LANGUAGE = версия одного рынка, а не отдельный рынок.
```

## Главные решения

```text
/en/                         глобальный английский
/es/                         глобальный испанский
/pt/                         глобальный португальский
/fr/                         глобальный французский

/es-mx/ и /en-mx/            один рынок Мексики, два языка
/es-co/ и /en-co/            один рынок Колумбии, два языка
/es-pe/ и /en-pe/            один рынок Перу, два языка
/en-us/ и /es-us/            один рынок США, два языка

/en/money-transfers/...      канон денежных переводов
/es-mx/transferencias/...    локальный вход, не отдельный дубль
```
