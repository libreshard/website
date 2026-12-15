---
title: Frequently asked questions
description: Answers about connecting a tablet, keys that don't arrive, games, Wayland, the firewall and unsigned downloads.
---

## General

### Do I need to install anything on the tablet?

No. The tablet opens LibreShard in its browser: any modern browser works, on Android, iPad, a phone
or another computer. Only the PC needs LibreShard installed.

### Does it need the internet or an account?

No. LibreShard has no account, no cloud and no telemetry: the PC and the tablet talk over your own
network. Shards can't reach the internet either. On its own, LibreShard only goes online for the
daily check for new versions (of the app, and of shards you installed from the gallery), which sends
nothing about you and can be turned off in Settings. It also connects when you open the gallery or
install a shard from a web address.

### Where can I find more shards?

In the [gallery](/gallery/): shards made by the community and reviewed before they're listed. Open
it in the app (**Shards → Explore the gallery**, LibreShard 0.5 or newer) or on this site. Each one
shows the keys it can press before you install it.

### Can I use several tablets at once?

Yes. Pair each one with its own QR code or pairing code; they're listed in the **Devices** tab,
where you can rename or unpair each one.

### Can the tablet change shards when I switch apps?

Yes, from LibreShard 0.6. Turn on **Switch shards with the app on the PC** in **This device** (the
gear in the tablet's menu): when you move to another app on the PC, the tablet opens the shard made
for it, one whose apps include it. Nothing changes when no shard is made for that app, and a shard you
pick by hand stays until you change apps again. The **This PC** panel has the same option in
**Settings** on the PC.

### How do I move LibreShard to another PC?

Settings → **Backup** → **Export backup…** saves your settings, app rules, shard order and settings,
and the shards you installed in one file. On the new PC, **Import backup…** shows what would change
first, and every shard goes through the usual key review again. Tablets aren't in the backup: pair
them again.

### Can I make my own shard without programming?

Yes. **New shard** in the Shards tab opens the shard editor: place buttons on a grid, pick the key
each one presses (or holds, repeats or switches), add pages, icons, your own images and a theme,
and save. The shard appears on the tablet right away ([how the editor works](/docs/shard-editor/)). For something a grid can't do, an
[AI assistant can write the shard](/docs/ai-assistant/) for you.

### Can I use my Stream Deck profiles?

Yes. Export the profile from the Stream Deck app and choose **Import Stream Deck profile…** in the
Shards tab (or drop the `.streamDeckProfile` file on the window). Pages, folders, labels, images,
hotkeys, hotkey switches and media keys come along; the editor marks the buttons it couldn't import
(plugins, typing text, opening programs, multi actions) and says why. The profile stays on your PC.

### Is it free?

Yes. LibreShard is free and open source under the
[Apache License 2.0](https://github.com/libreshard/libreshard/blob/main/LICENSE), with nothing to
buy.

## Connecting

### The tablet can't open the QR code's address

- **The fixed address:** the first QR code opens `libreshard.local`, which some tablets can't open
  (Android 11 and older, among others) and some networks block. Scan one of the QR codes below it,
  by the PC's IP, instead. On Windows, also see
  [the fixed address question](#on-windows-the-fixed-address-doesnt-open-but-the-ip-ones-do).
- **Same network:** the tablet and the PC must be on the same network. The **Connect** tab shows a
  QR code for each network the PC is on; only the one the tablet shares will open.
- **Guest networks:** many guest Wi-Fi networks keep devices from seeing each other. Use your main
  network.
- **Firewall:** the PC must let the tablet in. See
  [the firewall question](#windows-asks-about-the-firewall-what-should-i-allow) below.
- **LibreShard is open:** the tablet shows "Couldn't connect to the PC" when LibreShard isn't
  running. With **Keep running in the tray when the window is closed** on (in **Settings**), closing
  the window doesn't stop it.

### The tablet worked yesterday and now asks to pair again

The tablet remembers its pairing for the address it opened. If it came in by the PC's IP and the
router gave the PC a new one, the tablet sees a new site and asks again: scan the QR code the PC
shows now. To avoid it, use the fixed address, `libreshard.local`: the first QR code opens it, and a
tablet that paired by IP can move there from the notice in its menu or from **This device** (the
gear in the menu). If the tablet can't open it, reserve a fixed address for the PC in your router's
settings (often called a DHCP reservation).

Changing the port in **Settings** has the same effect.

### "This QR was already used or expired"

Each QR code and pairing code works once and for 10 minutes, then renews itself. Scan the one the PC
shows now, or type the code.

### Can I use it away from home?

Yes, through a VPN such as Tailscale: LibreShard accepts devices on a VPN like devices on your local
network. It doesn't accept connections from the internet unless you turn on **Allow connections
from public networks** in **Settings**, which isn't recommended.

## Keys

### I tap a button and nothing happens

The tablet usually says why:

- **"Not run. This shard only works in…"**: the shard is limited to certain apps and another one is
  in front. Switch to that app, or change the shard's apps in the PC window (**Apps** on the
  shard's card). With **Allow apps from the tablet** on, the tablet offers to add the app in front.
- **"LibreShard is paused on the PC"**: someone used **Pause** in the PC window or the tray.
- **"Pending permissions"**: the shard has new keys that need your approval on the PC.
- **"This PC's keyboard has no … key"**: see [F13–F24 on Linux](#some-keys-dont-work-on-linux).

If the tablet says nothing, the keys were pressed, but something on the PC took them:

- **Another program's global shortcut** uses the same combo and swallows it.
- The shortcut isn't set in the app: check the app's own shortcut settings.

### Keys don't reach a game

Windows doesn't let normal programs send keys to programs running as administrator, and many games
and launchers run that way. The tablet tells you when that happens ("… runs as administrator").
Run LibreShard as administrator too.

:::caution
Running LibreShard as administrator gives the keys every shard presses the same power. Only do it if
you trust every installed shard.
:::

### Some keys don't work on Linux

Many Linux keyboard maps have no F13–F24 keys. LibreShard refuses to press them there, and the tablet
says so, instead of pressing something else. Shards meant for Linux shouldn't rely on them.

## Windows

### Windows says "Windows protected your PC"

LibreShard's releases aren't code-signed yet, so SmartScreen warns about them. Click **More info →
Run anyway**. To check that the file is the official one, compare its checksum with
`SHA256SUMS.txt` from the same release, shown on the [download page](/download/):

```powershell
Get-FileHash .\LibreShard-Setup-0.2.0.exe
```

We plan to sign the releases through [SignPath Foundation](https://signpath.org/) for 1.0.

### Windows asks about the firewall: what should I allow?

Allow **private networks** only, so tablets at home can connect but no one on a public network can.
The installer offers the same, as two rules that ask for administrator rights once: one lets the
tablets connect, the other lets them find the PC at `libreshard.local`.

### On Windows, the fixed address doesn't open but the IP ones do

The firewall lets the tablets connect, but not find the PC by name. That happens with the rule the
installer offered up to LibreShard 0.6.0: installing 0.6.1 or newer offers the missing one. If you
said no, open PowerShell as administrator and add it yourself (with the same name, so uninstalling
LibreShard removes it):

```powershell
New-NetFirewallRule -DisplayName "LibreShard mDNS" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 5353 -Profile Private -Program "$env:LOCALAPPDATA\Programs\libreshard\LibreShard.exe"
```

That's the path LibreShard installs to. If the administrator account isn't yours, or you moved
LibreShard, write the full path to `LibreShard.exe` instead.

## Linux

### Does it work on Wayland?

Not yet. Pressing keys and detecting the app in front need an X11 session. If your distribution
still offers one, pick it on the login screen (on Ubuntu, the gear icon → **Ubuntu on Xorg**).
Desktops that run on X11, such as XFCE, work as they are.

### The firewall blocks the tablet

If `ufw` is enabled, allow LibreShard's port from your local network only. For example, if your
network is `192.168.1.x`:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 7878 proto tcp comment 'LibreShard'
```

Use your own network range (`ip -4 addr` shows it) and port (7878 unless you changed it in
**Settings**).

### How do I check the download?

In the folder with the download and `SHA256SUMS.txt` from the same release:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## Still stuck?

Search the [issues](https://github.com/libreshard/libreshard/issues) or open a new one, or ask in the
[discussions](https://github.com/libreshard/libreshard/discussions). For security problems, write to
security@libreshard.com instead.
