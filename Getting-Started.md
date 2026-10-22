# Getting Started

## 1. Install

```
sudo snap install mc-server-installer
```

This works on 64-bit PCs and on 64-bit ARM computers such as a Raspberry Pi 4 or 5; see [[Raspberry Pi and ARM]].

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
4. **Your Minecraft name.** You become the server's *operator*: in the game, you can type commands in the chat, like `/time set day`, without coming back to this computer. Leave it empty to skip.
5. **Who can play.** Leave it empty, and anyone at home can join - that's how most families use it. Or type the other players' Minecraft names, separated by commas, to allow only them (and you). You can change this any time (see [[Players and Operators]]).

![Setup asks who can play](https://raw.githubusercontent.com/kz6fittycent/mc-server-installer/master/docs/screenshots/setup-players.png)

Then it downloads Minecraft and starts the server. This takes a minute or two.

## 4. Join from Minecraft

The setup, and the top of the menu, show the address to use - something like `192.168.1.23`. On every computer that should play:

1. Open Minecraft and choose **Multiplayer**.
2. Choose **Add Server**, and type the address.
3. Join!

Phones and tablets (Bedrock Edition) can join too, once you turn that on; see [[Bedrock Players]].

## 5. Close the menu

Press **q**. The server keeps running in the background - also when you log out, and after the computer restarts (see [[Settings]]).
