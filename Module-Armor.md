# VIP_Armor

Armor and a helmet on every spawn, except on pistol rounds. **Kind: feature** — key `vip.armor`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.armor": {
            "Armor": 100
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Armor` | `0` | Armor on spawn, with a helmet. `0` = none |

A pistol round is the first round of each half, counted from `mp_maxrounds`. In warmup, armor comes on every spawn.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| No armor at all | `"vip.armor": 1` leaves `Armor` at `0` | Set `Armor` |
| No armor on the first round of a half | Pistol rounds are skipped | Expected |
