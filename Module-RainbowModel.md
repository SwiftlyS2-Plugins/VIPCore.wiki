# VIP_RainbowModel

The player model changes to a random colour at a steady pace while alive. **Kind: feature** — key `vip.rainbowmodel`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.rainbowmodel": {
            "IntervalSeconds": 0.5
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | `false` turns it off for this group |
| `IntervalSeconds` | `1.4` | Seconds between colour changes. `0` = `1.4` |

The model turns back to normal on death or when the perk is switched off, and starts again on the next spawn.

Its name in the menu, *Rainbow Model*, has no translation key.
