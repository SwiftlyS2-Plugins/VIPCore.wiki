# VIP_FastReload

Instant reloads: reloading, or emptying the magazine, fills it at once. **Kind: feature** — key `vip.fastreload`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups). No settings:

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.fastreload": 1
        }
      }
    }
  }
}
```

The weapon is drawn again after each reload. The Zeus x27 is left alone.
