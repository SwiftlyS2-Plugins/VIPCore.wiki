# VIP_Fov

A wider field of view. Players pick it on **Customize**: 90, the game's own, then 100, 110 or 120. **Kind: feature** — key `vip.fov`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups). No settings; the four choices are fixed:

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.fov": 1
        }
      }
    }
  }
}
```

The choice is saved with [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies) and applies while the player has the feature. Without it, the view goes back to 90; the choice is kept for later.

Chat confirms each pick: *FOV set to 110*, or *FOV disabled* for 90.
