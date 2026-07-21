# Kredly Architecture Scheme

Главная логика: Kredly делится на глобальный слой и локальные рынки.

## Files

```text
index.html   легкий HTML-набросок главной страницы
README.md    архитектурная схема и правила
```

```mermaid
flowchart TB
  home["Kredly /<br/>Главная-диспетчер"]

  global["GLOBAL LAYER<br/>Глобальный слой"]
  markets["MARKET LAYER<br/>Локальные рынки"]

  home --> global
  home --> markets

  global --> glocales["Global locales<br/>/en/ English (английский)<br/>/es/ Spanish (испанский)<br/>/pt/ Portuguese (португальский)"]
  global --> transfers["Money transfers (денежные переводы)<br/>/en/money-transfers/united-states-to-mexico/"]
  global --> currencies["Currency converter (валютный конвертер)<br/>/en/currency-converter/usd-to-mxn/"]
  global --> countries["Countries (страны)<br/>/en/countries/mexico/"]
  global --> companies["Companies (компании)<br/>/en/companies/bbva/"]
  global --> global_guides["Calculators + Guides<br/>калькуляторы + гайды"]

  markets --> mexico["Mexico market (рынок Мексики)<br/>/es-mx/ Spanish (испанский)<br/>/en-mx/ English (английский)"]
  markets --> brazil["Brazil market (рынок Бразилии)<br/>/pt-br/ Portuguese (португальский)<br/>/en-br/ English (английский)"]
  markets --> usa["United States market (рынок США)<br/>/en-us/ English (английский)<br/>/es-us/ Spanish (испанский)"]

  mexico --> mx_products["Loans, cards, accounts, deposits,<br/>mortgages, insurance, investments<br/>кредиты, карты, счета, вклады,<br/>ипотека, страхование, инвестиции"]
  mexico --> mx_companies["Local companies (локальные компании)<br/>/es-mx/empresas/bbva/"]
  mexico --> mx_transfers["Transfer entrances (входы в переводы)<br/>/es-mx/transferencias/desde-estados-unidos/"]
  mx_transfers -. canonical .-> transfers

  brazil --> br_products["Loans (кредиты): personal, negativado,<br/>consignado, FGTS, MEI, Pix"]
  brazil --> br_other["Cards, digital accounts, investments,<br/>companies, calculators, guides<br/>карты, цифровые счета, инвестиции,<br/>компании, калькуляторы, гайды"]

  companies --> mx_companies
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

/es-mx/ и /en-mx/            один рынок Мексики, два языка
/pt-br/ и /en-br/            один рынок Бразилии, два языка
/en-us/ и /es-us/            один рынок США, два языка

/en/money-transfers/...      канон денежных переводов
/es-mx/transferencias/...    локальный вход, не отдельный дубль
```
