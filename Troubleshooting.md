# Troubleshooting

**"The background service is not running"**

```
sudo snap restart mc-server-installer
```

then open the menu again.

**Players can't join**

- Their Minecraft version must match the server's (shown at the top of the menu). If a new Minecraft is out, press **u**.
- They must type the address shown at the top of the menu.
- With the whitelist on, they must be in Players (**p**).
- From outside your home, see [[Playing Together]].

**Someone who isn't on the whitelist got in**

- The whitelist is probably **off**: then the list doesn't keep anyone out. Press **p**: it says whether it's on, and has a button to turn it on.
- Or they're an operator. Operators can always join.

**Bedrock players can't join**

- If the top of the menu says *"Newer Bedrock versions need this"*, run the command it shows, then restart the server. See [[Bedrock Players]].
- They need the address **and port 19132**.
- Xbox, PlayStation and Switch can't add a server by themselves.
- If the server is on an older Minecraft version (option 18), their game may be too new for it. Go back to the latest version (option 1).

**Geyser says it's out of date**

The top of the menu says why. If it says a newer Geyser is downloaded, restart the server (13, then start it again). If it says Geyser is now only made for a newer Minecraft, option 1 moves the server to the latest. See [[Bedrock Players#geyser-is-out-of-date-in-the-game|Bedrock Players]].

**"Only *name* can change this server"**

Only the person who set the server up can change it. To hand it over: `sudo mc-server-installer.ctl set-owner user=THEIR_LOGIN_NAME`

**The server stopped twice by itself**

The menu says so at the top. Press **c** to read the end of the server's log; it usually names the problem. If it mentions memory (`OutOfMemoryError`), give the server more in [[Settings]].

**Something else**

The background service's log helps when asking for help:

```
sudo snap logs -n 100 mc-server-installer.service
```

Open an issue at https://github.com/kz6fittycent/mc-server-installer/issues and paste it in.
