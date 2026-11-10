# VIP_FastPlant

Faster bomb planting. **Kind: feature** — key `vip.fastplant`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.fastplant": {
            "Multiplier": 0.25
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Multiplier` | `0.5` | Plant time multiplier, above `0` and up to `1`: `0.5` = half the time. Any other value = `0.5` |
| `Duration` | `0` | Fixed plant time in whole seconds, in place of `Multiplier`. `0` = use `Multiplier` |
| `PlantTimeSeconds` | `3.0` | The normal plant time `Multiplier` applies to. Change it only if your server changes the plant time |

`"vip.fastplant": 1` plants twice as fast.

Its name in the menu, *Fast Plant*, has no translation key.
