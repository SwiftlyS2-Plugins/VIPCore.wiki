# VIP_Tag

A tag before the player's name in chat, also shown as their scoreboard clan tag. Players pick one of their group's tags, or none, on **Customize**. **Kind: feature** — key `vip.tag`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups). The value is the list of tags:

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.tag": [ "[VIP]", "[gold][PRO]" ]
        }
      }
    }
  }
}
```

- A tag may use the chat colours [VIP_ChatColor](Module-ChatColor#configuration) lists. The scoreboard shows the tag as written, markup included.
- A player starts on the first tag. Their pick is saved with [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies).
- Messages starting with `!`, `/` or `@` are left alone. With VIP_ChatColor, the line carries the colour too.

Chat confirms each pick: *Chat tag set to [PRO]*, or *Chat tag removed*.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| The scoreboard tag flickers | Another plugin writes clan tags, such as Ranks with `Scoreboard.Clantags` | Let one plugin write them |
| The scoreboard shows markup such as `[gold]` | The clan tag is the tag exactly as written | Expected — a tag without markup keeps the scoreboard clean |
| Chat lines are doubled or lose another plugin's formatting | Another plugin rewrites chat too | Run one chat plugin |
