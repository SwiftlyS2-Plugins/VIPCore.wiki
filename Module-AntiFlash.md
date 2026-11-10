# VIP_AntiFlash

Flashbangs can't blind the player. **Kind: feature** — key `vip.antiflash`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups). The value isn't read: every VIP with the key is immune to all flashbangs.

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.antiflash": 0
        }
      }
    }
  }
}
```

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| `1`, `2` or `3` doesn't narrow the immunity to teammates' or own flashbangs | The value isn't read; the modes in the module's README aren't implemented | Expected — the key gives full immunity |