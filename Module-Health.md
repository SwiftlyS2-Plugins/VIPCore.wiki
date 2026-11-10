# VIP_Health

More health on every spawn. **Kind: feature** — key `vip.health`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.health": {
            "Health": 120
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Health` | `0` | Health and maximum health on spawn. `0` = unchanged |

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Health unchanged | `"vip.health": 1` leaves `Health` at `0` | Set `Health` |
