# See https://github.com/Nebula-O/PersonalPVP/blob/master/src/main/resources/config.yml

> <br># Minimessage support.
> <br># Color usage https://docs.adventure.kyori.net/minimessage.html#the-components
> <br>version: 1.0 #Config version. This should be 1.0 to allow updates.
> <br>auto-update-commands-yml: false
 <br>prevent:
> <br>&nbsp;&nbsp;  # Reloads aren't effective for these 'prevent.' settings.
> <br>&nbsp;&nbsp;  fishing-rods: true
> <br>&nbsp;&nbsp;  damage-from-players: true
> <br>&nbsp;&nbsp;  throwable-projectiles: true
> <br>&nbsp;&nbsp;  potions: true
> <br>&nbsp;&nbsp;  combustion-from-players: false # Enable if some custom plugins are used (e.g. if players shoot firecharges)
 <br>actionbar:
> <br>&nbsp;&nbsp;  enable: true
> <br>&nbsp;&nbsp;  show-actionbar-on-first-join: true
> <br>&nbsp;&nbsp;  reset-actionbar-status-on-quit: false
> <br>&nbsp;&nbsp;  message: "<pvpprefix>PVP: <pvpstatus></gradient> <gray>-</gray> <gold><worldtime>"
> <br>&nbsp;&nbsp;  worldtime-in-world: "world"
> <br>&nbsp;&nbsp;  # placeholder values of <pvpstatus> in message
> <br>&nbsp;&nbsp;  pvpstatus: ["Enabled","Disabled"]
> <br>&nbsp;&nbsp;  pvp-status-dependent-prefixes: ["<gradient:#b82a11:#d41c43>","<gradient:#d41c43:#b82a11>"]
> <br>&nbsp;&nbsp;  reminder-to-enable-pvp: "<#ed4213>Use <red><bold>/pvp<#ed4213> to enable pvp." # Set to "" to disable reminder.
 <br>storage:
> <br>&nbsp;&nbsp;  filename: "data.ser"
 <br>command-settings:
> <br>&nbsp;&nbsp;  pvp-toggle:
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    cooldown: 3 # Cooldown (seconds) for /pvp
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    # Bypass perm: [/pvp permission].bypass
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    # PVP status on first join: true (on) or false (off)?
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    # Use /pvpctl resetglobal after you change this.
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    default-pvp-status: false
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    # Reset PVP status on quit?
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    reset-on-quit: false
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    enabled: "<yellow>PVP <aqua>enabled</aqua>!"
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    disabled: "<yellow>PVP <green>disabled</green>!"
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    cooldown-prompt: "<red>You can do that again in <yellow><bold><seconds></bold></yellow>."
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    send-action-bar-on-toggle: true
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    log-to-console: false
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    console-format: "<pvpstatus> PVP for <name>."
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    # placeholder values of <pvpstatus> in console-format
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    pvpstatus: ["<aqua>Enabled","<green>Disabled"]
> <br>&nbsp;&nbsp;  pvp-control:
> <br>&nbsp;&nbsp;&nbsp;&nbsp;    personal-lines:
> <br>&nbsp;&nbsp;&nbsp;&nbsp;      - "<green>[<click:run_command:/pvpcontrol mystatus><gradient:gray:white><bold>GET PVP STATUS</bold></gradient><br></click><green>]"
> <br>&nbsp;&nbsp;&nbsp;&nbsp;      - "[<click:run_command:/pvpcontrol toggleme><gradient:white:gray><bold>TOGGLE PVP</bold></gradient></click><green>]"
> <br>&nbsp;&nbsp;&nbsp;&nbsp;lines:
> <br>      - "<green>[<click:suggest_command:/pvpcontrol resetglobal><hover:show_text:'<aqua>Reset offline players as well as <br>online players.'><gradient:green:aqua><bold>FULL</gradient> <gradient:aqua:green>RESET</gradient></bold></hover></click><br><green>]"
> <br>      - "[<click:suggest_command:/pvp enable @a><gradient:green:aqua><bold>ENABLE AL</gradient><gradient:aqua:green>L <br>ONLINE</gradient></bold></click><green>]"
> <br>      - "[<click:suggest_command:/pvp disable @a><gradient:green:aqua><bold>DISABLE A</gradient><gradient:aqua:green>LL <br>ONLINE</gradient></bold></click><green>]"