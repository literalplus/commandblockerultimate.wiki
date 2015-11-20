# Welcome to the CommandBlockerUltimate wiki!
CommandBlockerUltimate is a plugin for Bukkit and BungeeCord, which allows to block players from executing commands and can also block tab-completion! Yup, that's actually it.

## Features
* Can block any command you wish!
* Can optionally block tab-completion with different modes available!
* Fully **configurable**! <sup>Requires Yamler for some features to work</sup>
  - All **messages** output to the user are configurable!<sup>To the extent permitted by common sense</sup>
  - **Target commands** can be configured!
  - The bypass **permission node** is configurable for some unknown reason! (Send me your story ideas!)
* Automatic alias resolving! (e.g. if you add `msg`, `bukkit:msg` and `tell` will be blocked too!) <sup>[limited](#small-print)</sup>
* Works on BungeeCord <sup>[limited](#small-print)</sup> and Spigot!
* Open-source!
* Doesn't contain any nuts!

## Commands
### Bukkit
#### /cbu
Allows to display the plugin version and reload the configuration file.

Example usages: `/cbu reloadcfg` `/cbu`
### BungeeCord
#### /gcbu
Allows to display the plugin version and reload the configuration file.

Example usages: `/gcbu reloadcfg` `/gcbu`

## Permissions
- `cmdblock.admin`: Allows usage of `/cbu` or `gcbu`.
- `cmdblock.bypass`: <sup>configurable</sup> Allows to execute and tab-complete blocked commands.

## Getting help
If you have a problem with this plugin and are unable to resolve it yourself, you can try joining [#lit on irc.spi.gt](http://irc.spi.gt/iris/?channels=lit). Once there, ask your question and patiently wait for a reply. If you don't get a reply in IRC, you can always send the author an email to the address provided on his [GitHub profile](https://github.com/xxyy), [send him a tweet](https://twitter.com/_xxyy) (if it's something basic) or open an issue on GitHub (if it's complicated or the other ways of communication don't work).

If you know a feature this plugin needs, please feel free to open an issue on GitHub. If you already have an implementation, a pull request is also appreciated. (I will also pull small fixes like typos!)

## [Installation <sup>Yes, that's a clickable link.</sup>](https://github.com/xxyy/commandblockerultimate/wiki/Installation)

## [Frequently Asked Questions <sup>Yes, that's a clickable link.</sup>](https://github.com/xxyy/commandblockerultimate/wiki/Frequently-Asked-Questions)

## Small print
Above features are almost too good to be true, right? To make sure that you don't get severely injured because you're so exited for the features, we have **intentionally**<sup>Yup, totally intentionally!!</sup> added some limitations to above features!
* You need [ProtocolLib](http://j.nowak-at.net/plib) if you want to block tab-completion on Bukkit.
* You need Yamler ([Bungee](http://www.spigotmc.org/resources/yamler.315/)|[Bukkit](http://dev.bukkit.org/bukkit-plugins/yamler)) for the configuration files to work on BungeeCord. If you're using Bukkit, it is also hugely recommended, since it has advanced features such as automatically adding new config options and more!
* When used on Bukkit, the plugin can't resolve aliases of BungeeCord commands and vice-versa.
* When used on BungeeCord, the plugin **cannot remove completions of Bukkit commmands**. This is currently not possible with BungeeCord, so you have to use the Bukkit version if you want to remove completions of Bukkit commands. This obviously doesn't work the other way round either. ([Read more here](https://github.com/xxyy/commandblockerultimate/wiki/Should-I-install-the-plugin-on-my-proxy%3F))
* This plugin does not contain cake or cookies since the underlying technology hasn't evolved far enough yet. Sorry about that.