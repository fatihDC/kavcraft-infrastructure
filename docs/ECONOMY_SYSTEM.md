# Economy System

I designed and built the island-scoped Öz system myself, connecting spawner activity with an island balance and its own market. I keep it separate from primary money, Maden Öz, and KavCoin. I do not imply that these values are interchangeable.

| Value type | How I describe it |
|---|---|
| Primary money | The main economy value used by configured sales and market features. |
| Island Öz | An island-scoped value associated with spawner and island-market features. |
| Maden Öz | A value referenced by mining progression costs. |
| KavCoin | A separate value referenced by configured rewards. |

```mermaid
flowchart LR
  KavCraft["KavCraft economy"] --> Money["Primary money"]
  KavCraft --> IslandOz["Island Öz"]
  KavCraft --> MadenOz["Maden Öz"]
  KavCraft --> KavCoin["KavCoin"]
```

I keep detailed balances, player records, prices, and balancing formulas private. The diagram names the value types only; it does not show conversion or exchange relationships.