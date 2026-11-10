# VIP_SmokeColor

Coloured smokes. **Kind: feature** — key `vip.smokecolor`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups). The value is the colour, `[red, green, blue]`, each `0`–`255`; `-1` rolls that part at random for each smoke:

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.smokecolor": [ 255, 0, 0 ]
        }
      }
    }
  }
}
```

| Setup | Smoke |
|-------|-------|
| `[ 255, 0, 0 ]` | Red |
| `[ 0, 255, 255 ]` | Cyan |
| `[ -1, -1, -1 ]`, or a plain value such as `1` | A random colour for each smoke |

Its name in the menu, *Smoke Color*, has no translation key.
