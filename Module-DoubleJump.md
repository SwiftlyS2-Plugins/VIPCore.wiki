# VIP_DoubleJump

Extra jumps in mid-air. **Kind: feature** — key `vip.doublejump`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.doublejump": {
            "MaxJumps": 3
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `MaxJumps` | `2` | Jumps before landing, the one off the ground included: `2` = one more in mid-air. `1` = off |
| `Boost` | `320.0` | Upward speed of each extra jump |

Read when the player joins: a change reaches a player at their next join. The player releases jump before each extra jump.

Its name in the menu, *Double Jump*, has no translation key.
