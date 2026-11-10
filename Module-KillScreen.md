# VIP_KillScreen

A healthshot screen effect after each kill. **Kind: feature** — key `vip.killscreen`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.killscreen": {
            "Duration": 2
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Duration` | `1.0` | Seconds the effect lasts. `0` = `1.0` |

Suicides don't count.
