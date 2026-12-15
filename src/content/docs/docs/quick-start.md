---
title: Quick start
description: Pair a tablet with LibreShard and start using shards.
---

1. [Download](/download/) and install LibreShard on your PC, then open it. The **Connect** tab
   shows a QR code for the PC's fixed address, `libreshard.local`, and below it one for each network
   the PC is on.
2. Scan the fixed address one with the tablet's camera. If it doesn't open (older tablets can't open
   `.local` addresses), scan one of the others: the one that opens is the right one. Or open the
   address on the tablet and type the 6-digit code.
3. Pick a shard from the menu: it opens full screen. The floating button in the top-left corner
   switches shards and leaves or enters full screen.

Each code works once and for 10 minutes. Paired devices are listed in the **Devices** tab, where you
can rename or unpair them.

## On the tablet

With 5 or more shards, the menu shows the ones you opened last; with 9 or more, it adds a search box
and categories. The gear in the menu opens **This device**, with settings kept on that tablet only:

- **Switch shards with the app on the PC:** when you move to another app on the PC, the tablet opens
  the shard made for it (one whose apps include it). Off by default.
- **When the page opens, show:** the menu, or a shard you pick, for a tablet that's always used for
  the same thing.
- **Floating button:** put it in any corner, make it larger, or let it fade when it isn't in use.
- **Open shards full screen** and **Vibrate on each press**, both on by default.

A tablet that paired with a QR code by the PC's IP address gets a notice in its menu, and an
**Address** row in **This device**, to switch to the fixed address. It first checks that the tablet
can reach `libreshard.local`, then moves it there as the same device, with its settings, so it keeps
working when the router gives the PC a new IP. A home screen shortcut to the old address stops
working: add it again from the new one.

## A touch screen on the PC itself

If your PC has a touch screen, you don't need a tablet: the **This PC** card in the **Connect** tab
opens the shards in a window on the PC. Tapping it never takes the focus from the app in front, so
the keys still go to that app. Put the window on the touch screen; it remembers where you leave it.

- While LibreShard's own window is in front, the panel presses nothing and says so: switch to the
  app you want to control first.
- On Windows and macOS, **Settings → Keep this PC's panel on top** keeps it above other windows.
- **Settings → This PC panel: switch shards with the app** opens the shard made for the app you move
  to, like the tablet's option.
- On Linux the panel has its own bar: drag it to move the window, drag the corner to resize it and
  use × to close it. It always stays on top there.

## Make your own shard

A shard is a folder with a `manifest.json` and an `index.html`: if you can build a web page, you
can build one. [Create a shard](/docs/create-a-shard/) walks you through it.
