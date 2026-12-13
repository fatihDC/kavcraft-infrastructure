# Economy System

I keep four value types distinct in this overview: primary money, island Öz, Maden Öz, and KavCoin. Each has its own market or trade flow. I do not combine them into one balance or imply that every value can be exchanged for another.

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
  Spawner["Spawner type"] -->|"Type-specific hourly output"| IslandOz
  IslandOz -->|"Island-owner spending"| Market["Öz Market"]
  KavCraft --> MadenOz["Maden Öz"]
  KavCraft --> KavCoin["KavCoin"]
```

I keep detailed balances, player records, prices, and balancing formulas private. The diagram names the value types only; it does not show conversion or exchange relationships.

## Island Öz flow

I credit spawner-specific hourly Öz output directly to the shared island balance. The island owner can spend it in the Öz Market. I tested the payout and spending flow extensively. The gallery shows one example spawner's hourly rate; I keep the complete rate table, current balances, and internal calculations private.

**Screenshots:** [Open the Öz economy gallery](OZ_ECONOMY_GALLERY.md).
