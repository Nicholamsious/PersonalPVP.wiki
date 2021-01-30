_Command labels, aliases and permissions can be modified in commands.yml._

**/reloadpvp** - Reload the config.yml.
<br>Default Permission: `personalpvp.reload`

**/pvp** - Toggle your personal PVP status.
<br>Default Permission: `personalpvp.togglepvp`

**/togglebar** - Toggle actionbar visibility.
<br>Default Permission: `personalpvp.toggleactionbar`

**/pvpcontrol** - Access personal PVP options. Admin options are displayed to those with `personalpvp.pvpcontrol.admin`.
- */pvpcontrol resetglobal* - Reset every changed PVP status to default. This resets offline players too. Requires `personalpvp.pvpcontrol.admin`.
- */pvpcontrol mystatus* - Display your own PVP status.
- */pvpcontrol toggleme* - Toggle your own PVP status. (Identical to /pvp).
<br>Default Permissions:
<br>- Personal settings: `personalpvp.pvpcontrol`
<br>- Advanced settings: `personalpvp.pvpcontrol.admin`

**/pvpother <operation> <player>** - <player> must be online.
- */pvpother reset <player>* - Reset a player's PVP status to the default value (as configured in config.yml).
- */pvpother toggle <player>* - Toggle a player's PVP status.
- */pvpother status <player>* - Fetch a player's PVP status.
- */pvpother enable <player>* - Enable PVP for a player.
- */pvpother disable <player>* - Disable PVP for a player.
<br>Default Permission: `personalpvp.pvpother`

**/pvpresetplayer <player>** - Resets PVP for a specific player. They don't have to be online for this to work.
<br>Default Permission: `personalpvp.resetplayer`

**/pvplist** - List every player (including offline players) who has PVP toggled from the default setting.
<br>Default Permission: `personalpvp.listpvp`

**/pvpperms** - List PersonalPVP permissions.
<br>Default Permission: `personalpvp.listpermissions`

**/pvphelp** - Displays command help (filtered by permissions).
<br>Default Permission: `personalpvp.help`

**/pvpupdate** - Currently lacks purpose.
<br>This will be used for future updates.
<br>Permission: `personalpvp.update`