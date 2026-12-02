# Структура проектов

```mermaid
graph TD
    main((main))
    main -->|Project| ny[NY Love]
    main -->|Project| trade[trade]
    ny --> wife((wife))
    trade --> acc2((2nd acc))
```

```
main/
├── ny-love/        # Project: NY Love
│   └── wife/
└── trade/          # Project: trade
    └── 2nd-acc/
```
