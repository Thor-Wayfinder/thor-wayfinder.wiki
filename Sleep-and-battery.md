# Sleep & battery

Wayfinder can make the Thor use less battery while it sleeps, keep it asleep in its case, and tell you how much battery it really loses in standby.

Open Wayfinder → **Screens & power** → **Sleep & standby** ("Less drain while the screen is off, and a Thor that stays asleep in its case").

## Sleep actions

**Sleep actions** (off by default) — when the screen goes off, Wayfinder turns off what you pick. When the Thor wakes, it turns back on **only what it turned off**.

What it can turn off:

| Item | Default | Notes |
|---|---|---|
| **Wi-Fi** | on | Left alone in airplane mode. |
| **Bluetooth** | off | Leave this off if you wake the Thor with a Bluetooth controller. |
| **Tailscale** | on | Only if Tailscale is installed. Disconnects while asleep, reconnects once the network is back. |
| **JamesDSP** | off | Only if JamesDSP is installed. |
| **Syncthing** | on | Only if Syncthing is installed. Stops syncing while asleep. |

**When it acts** — all the conditions you set must be true:
- **After the screen goes off:** Now, 5 s, **10 s** (default), 1 min, 5 min, 10 min or 30 min. A quick look at the clock won't trigger it.
- **Only when the battery is at or below:** **Any** (default), 20 %, 30 %, 50 % or 80 %.
- **Only when not charging** (off by default).
- **Only in Battery Saver** (off by default).
- **Only at these hours:** **Always** (default), 22:00–7:00, 23:00–8:00 or 0:00–9:00.

An external display (dock) always counts as awake.

## The lid

- **Keep it asleep with the lid closed** (on by default) — if the Thor wakes in its case (a button, the power key, a notification), it goes straight back to sleep. If it runs hot in there, music stops and performance drops to Standard. Not while docked on an external display.
- **Pause music and videos when the lid closes** (on by default) — closing the lid stops what's playing. It doesn't start again by itself when you open it.
- **Sleep when the external display disconnects** (off by default) — unplugging from the dock or TV puts the Thor to sleep.

**Another sleep app?** If another sleep manager app is installed, Wayfinder says so on this page and keeps the lid guard off unless you turn it on — use one app for sleep, not both.

## Standby stats

The **Standby** card shows how fast the battery drains while the Thor sleeps:
- your **last sleep** (how long, how much battery, and deep sleep),
- after sleeps of 3 hours or more off the charger: the average drain over **7 days**, and about how long a full battery would last asleep,
- your **battery health**: its capacity now compared with its design.

**What it did** — a log of what Wayfinder did at each sleep and wake. **Copy report** copies it (handy for a bug report).

## Sleep without the power button

The action **Sleep** puts the Thor to sleep — both screens off, like a press on the power button. It has no combo by default. You can:
- add the **Sleep** tile to the [Quick panel](Quick-panel),
- give it a combo in **Controller → Combos**,
- give it to the AYN button (tap or hold).

## Stay awake

The opposite: **Stay awake** keeps the screens on. See [Screens, brightness & sound](Screens-brightness-and-sound#stay-awake).

## Battery tiles in the Quick panel

- **Direct power** — when plugged in, runs the Thor straight from the charger instead of charging the battery (cooler, and kinder to the battery in long sessions).
- **80 % limit** — stops charging at 80 %, so the battery wears out more slowly.
- **Battery saver** — Android's battery saver (not while charging).

## Needs the Thor's system service

Sleep actions and the lid guard use the Thor's own system service, and need Wayfinder's service running. If they do nothing, see [Help, troubleshooting & FAQ](Help-troubleshooting-and-FAQ).

## See also
- [Screens, brightness & sound](Screens-brightness-and-sound) — turn the bottom screen off, frame-rate counter with battery.
- [Quick panel](Quick-panel)
