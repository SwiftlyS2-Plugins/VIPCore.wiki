# VIP_Flags

SwiftlyS2 permissions for as long as the player is VIP. **Kind: feature** — key `vip.flags`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.flags": {
            "Permissions": "admin.kick, admin.slay"
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Permissions` | `"Permissions,Flags"` | The permissions to give, comma-separated |

- Given within about 10 seconds of joining or switching the perk on.
- Taken back when the player leaves, loses VIP or switches the perk off, and when a permission leaves the list.
- A permission the player already has from elsewhere is left alone.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Players get permissions named `Permissions` and `Flags` | `"vip.flags": 1` keeps the default list | Set `Permissions` |
