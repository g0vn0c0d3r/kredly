# Kredly Architecture Map

This mini-project contains a single high-level architecture map for Kredly.

## Files

- `kredly-global-architecture.svg` - main visual scheme.
- `index.html` - browser-friendly preview.

## Core Idea

```text
Kredly /
├── Global Layer
│   ├── /en/
│   ├── /es/
│   ├── /pt/
│   ├── money transfers
│   ├── currency converter
│   ├── countries
│   ├── companies
│   ├── calculators
│   └── guides
│
└── Market Layer
    ├── /es-mx/ + /en-mx/  Mexico
    ├── /pt-br/ + /en-br/  Brazil
    └── /en-us/ + /es-us/  United States
```

Rule:

```text
Global = between countries or above countries.
Market = local financial products inside one country.
Language = version of the same market, not a separate market.
```

