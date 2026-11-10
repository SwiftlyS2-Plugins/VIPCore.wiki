# VIP_Items

Items on every spawn, per team. **Kind: feature** — key `vip.items`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.items": {
            "GiveOnPistolRounds": false,
            "CT": [ "weapon_hegrenade", "weapon_flashbang" ],
            "T": [ "weapon_hegrenade", "weapon_molotov" ]
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `GiveOnPistolRounds` | `true` | Give the items on pistol rounds too |
| `CT` | `[]` | Item classnames for CTs |
| `T` | `[]` | Item classnames for Ts |

An item the player already holds is skipped. A pistol round is the first round of each half.
