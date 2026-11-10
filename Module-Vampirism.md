# VIP_Vampirism

Health back for damage dealt or for kills. **Kind: feature** — key `vip.vampirism`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.vampirism": {
            "Percent": 20
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `GiveHealthMode` | `"OnDamage"` | When it heals: `OnDamage` every hit, `OnKill` every kill |
| `HealthReturnMode` | `"Percent"` | How much: `Percent` or `Flat` |
| `Percent` | `0.0` | Per hit, a share of the damage dealt; per kill, a share of maximum health. In % |
| `Flat` | `0` | Health per hit or per kill |

Healing stops at maximum health. With `OnKill`, chat says *Vampirism: +25 HP for killing &lt;name&gt;*.

| Setup | Heals |
|-------|-------|
| `{ "Percent": 20 }` | 20% of the damage of every hit |
| `{ "GiveHealthMode": "OnKill", "HealthReturnMode": "Flat", "Flat": 25 }` | 25 health per kill |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| No healing | `"vip.vampirism": 1` leaves `Percent` and `Flat` at `0` | Set the one `HealthReturnMode` uses |
