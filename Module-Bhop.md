# VIP_Bhop

Auto bunnyhop: holding jump keeps the player hopping, and landing keeps their speed. **Kind: feature** — key `vip.bhop`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.bhop": {
            "Timer": 0,
            "MaxSpeed": 400
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Timer` | `5.0` | Seconds after spawn before bhop starts. `0` = at once |
| `MaxSpeed` | `300.0` | Top horizontal speed in the air, in units per second. `0` = no cap |
| `JumpForce` | `305.0` | Upward speed of each hop |

Read when the player joins: a change reaches a player at their next join.

With a `Timer`, chat counts down: *BunnyHop will be active in 5s.*, then *BunnyHop activated!*
