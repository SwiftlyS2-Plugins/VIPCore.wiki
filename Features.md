# Features

| Feature | What you get |
|---------|--------------|
| VIP groups | Named groups, each with a weight and its own features and settings — [VIP Groups](VIP-Groups) |
| Grants | Permanent or timed, on this server or on all of them, extended, made permanent or removed — [Commands](Commands#admin-commands) |
| Several groups | A player can hold several; the heaviest applies, and the next takes over when it ends — [VIP Groups](VIP-Groups#several-groups) |
| VIP menu | Perks switched on or off, choices on Customize, pages from modules, `!vip` — [Menus](Menus) |
| Admin pages | VIP users and Grant VIP, in the same menu — [Menus](Menus#vip-users) |
| Admin commands | Grant and remove by SteamID, from chat or the server console — [Commands](Commands#admin-commands) |
| Expiry | Checked every 30 seconds, with a message to the player — [Database](Database#expiry) |
| Welcome | VIPs are greeted with their group and the time they have left |
| Multi-server | One database for many servers, with local and global grants — [Database](Database#local-and-global-grants) |
| Databases | MySQL, MariaDB, PostgreSQL or SQLite — [Database](Database) |
| Saved choices | Each player's picks in the VIP menu, kept with [Cookies](https://github.com/SwiftlyS2-Plugins/Cookies) |
| Translations | English, Lithuanian and Brazilian Portuguese |
| Module API | Other plugins add features, choices and pages, and grant VIP — [API Reference](API-Reference) |

---

## Modules

| Area | Modules |
|------|---------|
| Spawn | [VIP_Armor](Module-Armor), [VIP_Health](Module-Health), [VIP_Items](Module-Items), [VIP_Zeus](Module-Zeus) |
| Movement | [VIP_Bhop](Module-Bhop), [VIP_DoubleJump](Module-DoubleJump), [VIP_Endurance](Module-Endurance), [VIP_NoFallDamage](Module-NoFallDamage), [VIP_RoundEndAbilities](Module-RoundEndAbilities), [VIP_Speed](Module-Speed) |
| Combat | [VIP_AntiFlash](Module-AntiFlash), [VIP_FastReload](Module-FastReload), [VIP_KillScreen](Module-KillScreen), [VIP_Vampirism](Module-Vampirism) |
| Bomb | [VIP_FastDefuse](Module-FastDefuse), [VIP_FastPlant](Module-FastPlant) |
| Economy | [VIP_GunMenu](Module-GunMenu), [VIP_Money](Module-Money) |
| Looks | [VIP_ChatColor](Module-ChatColor), [VIP_Fov](Module-Fov), [VIP_RainbowModel](Module-RainbowModel), [VIP_SmokeColor](Module-SmokeColor), [VIP_Tag](Module-Tag) |
| Permissions | [VIP_Flags](Module-Flags) |
| Granting VIP | [VIP_GoldMember](Module-GoldMember), [VIP_NightVip](Module-NightVip), [VIP_Test](Module-Test) |

---

## Not included

| | Instead |
|---|---|
| A shop or payments | Grant from your own system with `vip_adduser` over RCON |
| A web panel | Read the `vip_users` table, or use the [API](API-Reference) |
| Features granted by permission | A feature belongs to a group; [VIP_Flags](Module-Flags) works the other way round |
