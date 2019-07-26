## Initial Setup
**(1.)** Install [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) 

`This plugin is necessary to be able to listen the TabCompletion Event, without this the plugin cannot load or may be 
unstable (or the TabCompletion will not be protected).`

If you're running **1.14**, use the [latest dev build](http://ci.dmulloy2.net/job/ProtocolLib%20Gradle/lastStableBuild/)

If you're running **1.8** through **1.13**, use the [latest release](https://www.spigotmc.org/resources/protocollib.1997/download?version=241216)

The **1.7** Version Is not supported in **HideMyPlugins**, but that dosen't say that can't work, you can try. If you're using Spigot/Bukkit 1.7 use [3.7.0 release](https://github.com/dmulloy2/ProtocolLib/releases/tag/3.7.0)

**(2.)** Once you have ProtocolLib installed correctly, go to my personal [Jenkins](https://hub.gamerexde.pro/jenkins) or [SpigotMC](https://www.spigotmc.org/resources/%E2%9C%A6%E2%80%B9hidemyplugins%E2%80%BA%E2%9C%A6.37235/) and download the latest successful build.

[![Build Status](https://hub.gamerexde.pro/jenkins/job/HideMyPlugins/badge/icon)](https://hub.gamerexde.pro/jenkins/job/HideMyPlugins/)

**(3.)** The instalation its very easy, just drop it to the plugins folder, use /pl to verify that you have installed correctly and if its on red may be an error, `make sure you have all the dependencies and minimal requirements to run this plugin`. 

**(4.)** OPTIONAL: Edit the [config.yml](https://github.com/Gamerexde/HideMyPlugins/blob/master/src/main/resources/config.yml) located on `plugins/HideMyPlugins/config.yml` There you can see and add, edit or remove blocked commands. 

