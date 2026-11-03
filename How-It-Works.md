# How It Works

## Two parts

- **A background service** runs the Minecraft server. Your computer starts it when the snap is installed and at every boot, outside anyone's login, so logging out doesn't stop the server.
- **The menu** (`mc-server-installer`) only talks to the service. Closing it changes nothing.

Before 15.0, the server ran inside your login session. When the last login ended (closing an SSH window was enough), the system stopped everything in that session, including the server, with no warning in the log. That's why 15.0 moved it into a service.

## Who can change the server

The first person to set it up becomes its owner. Other people on the computer can open the menu and watch, but changes are refused. `sudo mc-server-installer.ctl set-owner user=NAME` hands it over.

## Safety

- The server runs as an unprivileged system user (`snap_daemon`), never as root.
- The only network port open is the game's own, 25565. With [[Bedrock Players]] on, Bedrock's ports are open too: 19132 (TCP and UDP) and 19133 (UDP). RCON is switched off; the service talks to the server through its console.
- By default anyone at home can join. Naming players (in the setup or under Players) and switching on the whitelist limits it to them - do that before opening the server to the internet. Minecraft's own `online-mode` setting, on unless you change it, means only real Minecraft accounts can join.
- Downloads of the server are checked against Mojang's checksum, and mods from Modrinth (Bedrock's and yours) against Modrinth's.
- [[Mods]] you add run as part of the server, as the same unprivileged user, inside the snap's confinement.
- Stopping always saves the world first. If the server won't stop, it is asked again, then told to shut down (which also saves), and only forced as a last resort.

## Bedrock support

With Bedrock on, the server runs on [Fabric](https://fabricmc.net), with [GeyserMC](https://geysermc.org) (which translates between Bedrock and Java) and Floodgate (which lets Bedrock players sign in with their Microsoft accounts). They come from [Modrinth](https://modrinth.com), built for the server's Minecraft version, and are checked for newer builds daily. They are kept apart from the world, in `/var/snap/mc-server-installer/common/bedrock`, so backups don't include them; turning Bedrock off simply runs the server without them.

## Mods

Your own [[Mods]] run on the same Fabric. The server starts on Fabric when Bedrock is on or you have mods, and as plain Minecraft otherwise. Mods from Modrinth sit beside Bedrock's in the same folder, with the mods they need, and follow the server's Minecraft version. Jar files you add go in a folder of their own. Like Bedrock support, mods are kept apart from the world, so backups don't include them.

The `mount-observe` permission ([[Bedrock Players]]) is needed because Geyser asks Java which disk holds its files, which strict snap confinement otherwise blocks. It lets the snap read the list of mounted disks, nothing more.

## Where files are

| What | Where |
| --- | --- |
| The server (world, settings, players) | `/var/snap/mc-server-installer/common/server` |
| Backups | `/var/snap/mc-server-installer/common/backups` |
| Bedrock support and mods from Modrinth (downloads) | `/var/snap/mc-server-installer/common/bedrock` |
| Mod jar files you added | `/var/snap/mc-server-installer/common/mod-jars` |
| The service's log | `sudo snap logs mc-server-installer.service` |

## For support

`mc-server-installer.ctl status` prints the service's view of things. `mc-server-installer.ctl --help` lists the rest.
