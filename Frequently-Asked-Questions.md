# General

## How do I install the plugin?
Please follow the [installation guide](https://github.com/xxyy/commandblockerultimate/wiki/Installation).

## How can I get support?
Please follow [these instructions](https://github.com/xxyy/commandblockerultimate/wiki#getting-help).

## Is there a bypass permission?
Yes, there is. You can configure it in your `config.yml` for Spigot and BungeeCord. The default is `cmdblocker.bypass`. Anyone having that permission can use and tab-complete blocked commands normally.

# Problems

## Bukkit: Tab-completion is working on blocked commands for normal users!
You probably got an error message in your console asking you to get [ProtocolLib](http://j.nowak-at.net/plib) (you need that in order for it to work) or you simply turned it off in the config file (`prevent-tab`).

## Tab-completion and execution of blocked commands are still working!
Please make sure that you don't have the bypass permission (Config: `bypass-permission`; default: `cmdblock.bypass`) when testing.