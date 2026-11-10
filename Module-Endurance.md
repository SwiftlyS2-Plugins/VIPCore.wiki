# VIP_Endurance

Hits don't slow the player down. **Kind: feature** — key `vip.endurance`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups). No settings:

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.endurance": 1
        }
      }
    }
  }
}
```

Translations: English, Finnish, Russian, Ukrainian.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| [VIP_Speed](Module-Speed) below `1` does nothing | Endurance undoes every slowdown | Don't give both to one group |
