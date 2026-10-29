# Bedrock Players

Minecraft comes in two kinds. **Java Edition** runs on computers. **Bedrock Edition** runs on phones, tablets, Windows (the Microsoft Store version), Xbox, PlayStation and Switch. The server is a Java server, but it can let Bedrock players join the same world.

## Turning it on

1. **Open the menu.** In a terminal, type `mc-server-installer` and press Enter. (Already open? Close any window inside it with **Esc** first.)
2. **Open Settings: press the `s` key** on your keyboard. The bottom line of the menu lists these keys (**s Settings**). You can also click that word.
3. **Switch on "Bedrock players can join (phones, tablets, consoles)".** In the Settings window, press **Tab** to move down until that switch is highlighted (or scroll down and click it), then press **Space** (or click it). A switch is **on** when its green block is on the right.

   ![Settings, with "Bedrock players can join" switched on and highlighted](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-server-installer/images/settings-bedrock.png)

4. **Choose Save.** The menu downloads what Bedrock players need (about 50 MB); this takes a moment.
5. **Restart the server**, so it starts with Bedrock: option **13** stops it, then start it again with the memory you use (options **4** to **8**).

The top of the menu then shows the Bedrock address too: the same address, with port **19132**.

![The menu's top shows "Bedrock (phones, tablets): 192.168.1.23 port 19132"](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-server-installer/images/main-bedrock.png)

### "Newer Bedrock versions need this, once"

If the top of the menu shows this yellow line:

![The menu's top shows "Newer Bedrock versions need this, once, in a terminal: sudo snap connect mc-server-installer:mount-observe"](https://raw.githubusercontent.com/wiki/kz6fittycent/mc-server-installer/images/main-bedrock-connect.png)

open a terminal and run:

```
sudo snap connect mc-server-installer:mount-observe
```

Then stop the server (13) and start it again. Bedrock is changing how it connects to servers, starting with Bedrock 26.60 (27 October 2026). For the new way, the snap must be allowed to see which disks are mounted. Snap permissions like this one are yours to give, so it isn't switched on by itself. You only do this once.

## Joining from Bedrock

1. In Minecraft, choose **Play**, then the **Servers** tab.
2. Scroll down and choose **Add Server**.
3. Type any name, the server's **address** from the top of the menu, and port **19132**.
4. Join. Players sign in with their own Microsoft (Xbox) account, as usual. They don't need to own Java Edition.

The first time, Minecraft may ask whether to trust this server. Say yes.

**Consoles** (Xbox, PlayStation, Switch) have no **Add Server** button, so they can't join a home server by themselves. Phones, tablets and Windows can.

## In the game

Bedrock players show up with a dot in front of their name, like `.Steve`; spaces in a gamertag become underscores. Use that name wherever the menu asks for one (the whitelist, operators), for example `.Steve` or `.Big Steve`.

The world is the same for everyone. Java and Bedrock players can see and play with each other. A few things look or behave a little differently on Bedrock, because the two editions aren't identical.

## The whitelist and operators

With the whitelist on, Bedrock players must be added like everyone else ([[Players and Operators]]). If the menu says it can't find a gamertag:

1. Check the spelling.
2. Have that player try to join once. They are turned away, but the server learns who they are.
3. Add them again.

To make a Bedrock player an operator while the server is running, they must be playing at the time. With the server stopped, you can add them any time.

## Minecraft versions

Bedrock support comes from free, open-source projects ([GeyserMC](https://geysermc.org) and Floodgate) that run on [Fabric](https://fabricmc.net). Gameplay is unchanged. They are made for each new Minecraft version, usually within days of its release. So, with Bedrock on:

- **A new Minecraft is installed once Bedrock support for it exists.** Until then, the update waits, and the menu says why.
- **Option 18** (choose a version) only offers versions Bedrock support exists for. The older the version, the more likely it is that phones and tablets, which update themselves, can't connect to it. Bedrock works best on the latest Minecraft.
- **Bedrock support is kept up to date every day.** New builds follow Bedrock's own updates. If nobody is playing, the server restarts by itself to use a new build; otherwise it is used at the next start.

### "Geyser is out of date" in the game

Operators may see a message in the game saying a newer Geyser is available. Usually there are two possible reasons, and the top of the menu says which it is:

- **The server hasn't restarted since the update.** The new build is already downloaded, but players were on when it arrived. The menu says *"A newer Geyser (for Bedrock players) is downloaded."* Stop the server (13) and start it again.
- **The server is on an older Minecraft version** (option 18). Geyser is only made for the newest Minecraft, so on an older one it gets no more updates, and the message stays. The menu says *"Geyser (for Bedrock players) is now only made for Minecraft …"*. That's harmless at first, but once Bedrock updates itself on players' devices, they may not be able to join. Option **1** goes back to the latest Minecraft, and Geyser updates with it.

## Turning it off

Switch it off in [[Settings]] and restart the server. Bedrock players can no longer join; nothing else changes.

## Playing over the internet

See [[Playing Together]]: Bedrock needs two more ports forwarded.
