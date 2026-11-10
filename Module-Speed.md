# VIP_Speed

Faster movement. **Kind: feature** — key `vip.speed`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.speed": {
            "Speed": 1.2
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Speed` | `1.0` | Speed multiplier: `1.2` = 20% faster. `0` = unchanged |

Set on spawn, and again each time the player is hurt.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| A `Speed` below `1` does nothing | The group also has [VIP_Endurance](Module-Endurance), which undoes slowdowns | Don't give both to one group |
