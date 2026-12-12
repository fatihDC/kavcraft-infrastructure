# Economy System

## Distinct value types

Reviewed files reference four separate value types. They are kept distinct because their complete storage and exchange relationships are not known.

| Value type | What the reviewed project indicates | Confidence |
|---|---|---|
| Primary money | Used through an economy API by configured market/sales features | Partially Verified |
| Island Öz | A spawner-related island balance and configured market are present | Partially Verified |
| Maden Öz | Mining progression interface references it as a cost | Partially Verified |
| KavCoin | Appears as a configured reward type | Partially Verified |

```mermaid
flowchart LR
  Main["Primary money"] --> Market[Configured markets]
  Main --> Progress[Progression costs/rewards]
  Activity["Spawner activity"] --> Island["Island Öz"]
  Island --> Shop[Configured island market]
  Mining[Mining progression] --> Maden["Maden Öz reference"]
  Fishing["Fishing rewards"] --> Coin[KavCoin]
```

## Limits of the audit

No balance or player data was inspected. The underlying ledgers, complete earning/spending rules, conversion paths, and combined economic effect remain unknown. This portfolio does not publish detailed prices or balancing formulas and makes no claim about inflation outcomes.
