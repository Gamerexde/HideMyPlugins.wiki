# Setup
 Instructions to install the plugin.

## **1. Dependencies and Requirements**

Make sure to have **Spigot 1.8x** or **BungeeCord ** latest build to run this plugin.

Then download **ProtocolLib** libary (if you run Spigot) in order to work, otherwise you will recive a error that can crash the plugin, or cause the plugin to work unstable... So verify that you have up to date ProtocolLib for HideMyPlugins.

If you're running 1.15, use the [latest dev build](http://ci.dmulloy2.net/job/ProtocolLib%20Gradle/lastStableBuild/)

If you're running 1.8 through 1.13, use the [latest release](https://www.spigotmc.org/resources/protocollib.1997/download?version=241216)

The 1.7 Version Is not supported in HideMyPlugins, but that dosen't say that can't work, you can try. If you're using Spigot/Bukkit 1.7 use [3.7.0 release](https://github.com/dmulloy2/ProtocolLib/releases/tag/3.7.0)

**BungeeCord Instalations does not require protocollib to run.**

## **2. Download the Plugin**

To download the plugin go my personal [Jenkins](https://ci.gamerexde.com/job/HideMyPlugins/) or [SpigotMC](https://www.spigotmc.org/resources/%E2%9C%A6%E2%80%B9hidemyplugins%E2%80%BA%E2%9C%A6-bungeecord-and-spigot.37235/) and download the latest successful build.

## **3. Instalation**

Once you have it the instalation its very easy, just drop it to the plugins folder, use /pl to verify that you have installed correctly and if its on red that might be an error.

> Take in mind that for BungeeCord Instalations SQLite is not available, you need a MySQL Server in order to run this plugin, otherwise it will not work. This may change on a future when I can implement SQLite to the plugin directly, but for now we're stuck with MySQL as a requirement for BungeeCord Instalations.