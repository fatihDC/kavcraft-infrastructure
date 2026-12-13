# Economy system

KavCraft has four separate value systems: primary money, island Öz, Maden Öz, and KavCoin. Each has its own market or trade flow. I keep their balances separate; this page doesn't claim that every value can be exchanged for another.

| Value | What it is used for |
|---|---|
| Primary money | The main currency for configured sales and markets. |
| Island Öz | Spawner output credited to the island balance and spent in the Öz Market. |
| Maden Öz | Used by mining progression costs. |
| KavCoin | Referenced by configured rewards. |

```mermaid
flowchart LR
  KavCraft["KavCraft economy"] --> Money["Primary money"]
  KavCraft --> IslandOz["Island Öz"]
  Spawner["Spawner type"] -->|"Type-specific hourly output"| IslandOz
  IslandOz -->|"Island-owner spending"| Market["Öz Market"]
  KavCraft --> MadenOz["Maden Öz"]
  KavCraft --> KavCoin["KavCoin"]
```

The diagram shows the four values and the Öz flow. It doesn't list live balances, player records, prices, or a conversion table.

## Island Öz

Each spawner type adds Öz to its island's shared balance over time. The island owner can spend it in the Öz Market. I've tested the payout and purchase flow extensively. The gallery shows one example rate; the full rate table and balancing details stay private.

**Screenshots:** [Open the Öz economy gallery](OZ_ECONOMY_GALLERY.md).
