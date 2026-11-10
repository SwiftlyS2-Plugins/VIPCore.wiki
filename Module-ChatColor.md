# VIP_ChatColor

The player's name in colour in chat. **Kind: feature** — key `vip.chatcolor`. Requires VIPCore 1.2.0+.

---

## Configuration

In a group's `Values` in [`vip_groups.jsonc`](VIP-Groups):

```jsonc
{
  "vip_groups": {
    "Groups": {
      "VIP": {
        "Values": {
          "vip.chatcolor": {
            "Global": "[gold]",
            "CT": "[lightblue]"
          }
        }
      }
    }
  }
}
```

| Setting | Default | Description |
|---------|---------|-------------|
| `Global` | `""` | Colour of the name. `""` = none |
| `CT` | `""` | Colour for CTs, in place of `Global` |
| `T` | `""` | Colour for Ts, in place of `Global` |

Colours, in lower case: `[default]`, `[white]`, `[darkred]`, `[lightpurple]`, `[green]`, `[olive]`, `[lime]`, `[red]`, `[gray]`, `[grey]`, `[yellow]`, `[lightyellow]`, `[silver]`, `[bluegrey]`, `[lightblue]`, `[blue]`, `[darkblue]`, `[purple]`, `[magenta]`, `[lightred]`, `[gold]`, `[orange]`.

Messages starting with `!`, `/` or `@` are left alone. With [VIP_Tag](Module-Tag), the line carries the tag too.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Names aren't coloured | `"vip.chatcolor": 1`, or every colour is `""` | Set `Global` |
| A colour shows as text, such as `[Gold]` | Colours are lower case only | Write `[gold]` |
| Chat lines are doubled or lose another plugin's formatting | Another plugin rewrites chat too | Run one chat plugin |
