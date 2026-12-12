# Economy System

I keep four project value types separate in this overview. The project materials do not establish a complete set of exchange paths between them, so I do not imply that one balance can be converted into another.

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