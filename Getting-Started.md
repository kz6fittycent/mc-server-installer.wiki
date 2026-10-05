# Getting Started

## 1. Install

```
sudo snap install mc-server-installer
```

## 2. Open the menu

Open a terminal (on Ubuntu: press **Ctrl+Alt+T**) and type:

```
mc-server-installer
```

## 3. Answer a few questions

The first time, a short setup walks you through it:

1. **The Minecraft EULA.** You must agree to it to run a server: https://aka.ms/MinecraftEULA
2. **A name for your server.** Your family sees it in their Minecraft server list.
3. **Memory.** The setup suggests an amount for your computer.
4. **Who can play.** Type everyone's Minecraft name, separated by commas. Only these players can join. The first name becomes the *operator*, who can use cheats and server commands in the game.

![Setup asks who can play](https://raw.githubusercontent.com/kz6fittycent/mc-server-installer/master/docs/screenshots/setup-players.png)

Then it downloads Minecraft and starts the server. This takes a minute or two.

## 4. Join from Minecraft

The setup, and the top of the menu, show the address to use - something like `192.168.1.23`. On every computer that should play:

1. Open Minecraft and choose **Multiplayer**.
2. Choose **Add Server**, and type the address.
3. Join!

## 5. Close the menu

Press **q**. The server keeps running in the background - also when you log out, and after the computer restarts (see [[Settings]]).
