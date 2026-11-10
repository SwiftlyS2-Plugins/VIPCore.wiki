# VIP_RoundEndAbilities

Speed and low gravity for VIPs still alive when the round ends, until the next round starts. **Kind: feature** — key `vip.round_end_abilities`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.round_end_abilities": {
            "SpeedModifier": 1.5,
            "GravityModifier": 0.25
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `SpeedModifier` | `2.0` | Speed multiplier: `2.0` = twice as fast |
| `GravityModifier` | `0.5` | Gravity multiplier: below `1` jumps higher. `0` = no gravity |
