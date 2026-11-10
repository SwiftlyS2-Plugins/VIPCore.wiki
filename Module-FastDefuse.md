# VIP_FastDefuse

Faster bomb defusing. **Kind: feature** — key `vip.fastdefuse`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.fastdefuse": {
            "Seconds": 3
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Multiplier` | `0.5` | Defuse time multiplier: `0.5` = half the time. Above `1` counts as a speed-up: `2` = half the time too |
| `Seconds` | `0.0` | Fixed defuse time, in place of `Multiplier`. `0` = use `Multiplier` |

The normal time is 10 seconds, 5 with a kit. A defuse never takes under 0.25 seconds. `"vip.fastdefuse": 1` defuses twice as fast.

Its name in the menu, *Fast Defuse*, has no translation key.
