# VIP_Money

Extra money at the end of every round. **Kind: feature** — key `vip.money`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.money": {
            "Money": "1000"
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Money` | `""` | Amount added at round end, as text. `""` = none |

The total never passes `mp_maxmoney`. Pistol rounds are skipped. A leading `++`, as in `"++1000"`, is ignored.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| No money | `"vip.money": 1` leaves `Money` empty | Set `Money` |
| Money stops growing | The player has reached `mp_maxmoney` | Expected |
