# Sleep & battery

Wayfinder can make the Thor use less battery while it sleeps, keep it asleep in its case, and tell you how much battery it really loses in standby.

Open Wayfinder → **Battery** → **Sleep & standby** ("Less drain while the screen is off, and a Thor that stays asleep in its case"). The row shows **On**, **Lid guard only** or **Off**.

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

## The Battery page

Wayfinder → **Battery** (on the Hub) gathers what makes the battery last:
- **Now** — what the Thor draws right now (watts), the time left at that rate (on battery), and the CPU's top speed in force ("limited by ClusterTune" when it is). Most of the battery goes to the screens: brightness saves the most.
- **Charging** — the two switches below.
- **Sleep & standby** — this page.

## Charging: 80 % limit and direct power

Two of AYN's own charging settings, on **Battery → Charging**. Each says what the charger does **right now**:
- **Stop charging at 80 %** — charging stops at 80 %: the battery wears out more slowly. It doesn't bring a fuller battery down: plugged in at 100 %, it stays at 100 % until you use it ("100 % now: it won't charge more…"). The Hub's status line then says "80 % limit" instead of "charging".
- **Direct power when plugged in** — plugged in, the Thor runs from the charger and the battery rests (cooler, and kinder to it in long sessions).

Wayfinder checks that AYN's system applied the switch, and applies it itself if not.

## Battery tiles in the Quick panel

- **Direct power** — the same setting as **Direct power when plugged in** above.
- **80 % limit** — the same setting as **Stop charging at 80 %** above.
- **Battery saver** — Android's battery saver (not while charging).

## Needs the Thor's system service

Sleep actions and the lid guard use the Thor's own system service, and need Wayfinder's service running. If they do nothing, see [Help, troubleshooting & FAQ](Help-troubleshooting-and-FAQ).

## Credit: SleepManager

The ideas behind Sleep & standby come from [SleepManager](https://github.com/Baggio94/SleepManager), by Baggio94 — the community's sleep app for the Thor: closed-lid protection, false-wake handling, the dock, turning Wi-Fi, Bluetooth, Tailscale, Syncthing and JamesDSP off while asleep, the conditions and delays, putting back only what was on, and the standby statistics. Thank you! Wayfinder's version is written from scratch: no SleepManager code was copied. If you want a dedicated sleep app, SleepManager does all this and more — and if it's installed, Wayfinder keeps its own sleep features off unless you turn them on.

## See also
- [Screens, brightness & sound](Screens-brightness-and-sound) — turn the bottom screen off, frame-rate counter with battery.
- [Quick panel](Quick-panel)
