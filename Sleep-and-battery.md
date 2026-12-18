# Sleep & battery

Wayfinder can make the Thor use less battery while it sleeps, keep it asleep in its case, and tell you how much battery it really loses in standby.

Open Wayfinder → **Battery** → **Sleep & standby**. The row shows **On**, **Lid guard only** or **Off**.

## Sleep actions

**Sleep actions** (off by default). Off: Wi-Fi, Bluetooth and sync stay as they are while the Thor sleeps. On: when the screen goes off, Wayfinder turns off what you pick, and when the Thor wakes it turns back on **only what it turned off**.

What it can turn off:

| Item | Default | Notes |
|---|---|---|
| **Wi-Fi** | on | Also in airplane mode, if you turned Wi-Fi on there. It comes back on when the Thor wakes. |
| **Bluetooth** | off | Leave this off if you wake the Thor with a Bluetooth controller. |
| **Tailscale** | on | Only if Tailscale is installed. Disconnects while asleep, reconnects once the network is back. |
| **JamesDSP** | off | Only if JamesDSP is installed. Skipped while Wayfinder's Speaker sound fix is on. |
| **Syncthing** | on | Only if Syncthing is installed. Stops syncing while asleep. |

**When it acts:**
- **After the screen goes off:** Now, 5 s, **10 s** (default), 1 min, 5 min, 10 min or 30 min. A quick look at the clock won't trigger it. An external display (dock) always counts as awake.

Under **More options** (while Sleep actions is on), all the conditions you set must apply:
- **Only below a battery level:** **Any** (default), 20 %, 30 %, 50 % or 80 %.
- **Only when not charging** (off by default).
- **Only in Battery Saver** (off by default).
- **Only at these hours:** **Any time** (default), 22:00 to 7:00, 23:00 to 8:00 or 0:00 to 9:00.

## The lid

- **Stay asleep, lid closed** (on by default): if the Thor wakes in its case (a button, the power key, a notification), it goes straight back to sleep. It checks every few seconds. If it runs hot in there, music stops and performance drops to Standard until you open the lid. Not while docked on an external display.
- **Lid closed: pause media** (on by default): closing the lid pauses what's playing. It doesn't start again by itself when you open it.
- **Sleep when undocked** (off by default): unplugging from the dock or TV puts the Thor to sleep.
- **Magnetic charging cable** (off by default): some magnetic charging cables put a magnet near the lid sensor, so the Thor thinks its lid closed. On: a close right when the charger connects (just before or after) is ignored until you unplug: no pause, no sleep and no heat check. Plug the cable in with the lid open. While the lid reads closed, the power button may not wake the Thor: unplug the cable or wake it another way.

**SleepManager installed?** The page says so, and **Stay asleep, lid closed** starts off. Use one app for sleep, not both.

## Wi-Fi scanner guard

**Wi-Fi scanner guard** (on by default). Near some Wi-Fi 7 routers, an Android bug can leave the Thor's Wi-Fi scanner stuck. It then keeps one core busy and the Thor hot, even asleep, until the Thor restarts.

With the guard on, Wayfinder checks the scanner while the Thor runs, screen off included. It never wakes the Thor to do it. If the scanner is stuck, Wayfinder sees it within a few minutes, moves it to a small core so it makes less heat, and a notification, "Android's Wi-Fi scanner is stuck", offers **Restart**. It never restarts the Thor by itself. Each step shows in **What it did**.

The guard can't fix the Android bug: only a restart clears a stuck scanner. To turn the guard off: **Battery → Sleep & standby → Wi-Fi scanner guard**. Off: nothing is checked. It works with Sleep actions off too. More in [Help, troubleshooting & FAQ](Help-troubleshooting-and-FAQ#the-thor-is-hot-or-the-battery-drains-while-asleep-wi-fi).

## Standby stats

The **Standby** card shows how fast the battery drains while the Thor sleeps:
- your **last sleep** (how long, how much battery, and deep sleep),
- after sleeps of 3 hours or more off the charger: the average drain over **7 days**, and about how long a full battery would last asleep,
- your **battery health**: its capacity now compared with its design.

**What it did** (under **More options**, or on the page itself while Sleep actions is off): a log of what Wayfinder did at each sleep and wake. **Copy report** copies it, handy for a bug report.

## Sleep without the power button

The action **Sleep** puts the Thor to sleep: both screens off, like a press on the power button. It has no combo by default. You can:
- add the **Sleep** shortcut to the [Quick panel](Quick-panel),
- give it a combo in **Controller → Combos**,
- give it to the AYN button (tap, hold or double tap).

## Stay awake

The opposite: **Stay awake** keeps the screens on. See [Screens, brightness & sound](Screens-brightness-and-sound#stay-awake).

## The Battery page

Wayfinder → **Battery** (on the Hub) gathers what makes the battery last:
- **Now**: what the Thor draws right now (watts), the time left at that rate (on battery), and the CPU's top speed in force ("limited by ClusterTune", or "limited by another app" when another app holds the CPU limits). Most of the battery goes to the screens: brightness saves the most.
- **Charging**: the switches below.
- **Sleep & standby**: this page.

## Charging: 80 % limit and direct power

Two of AYN's own charging settings, on **Battery → Charging**, and a rule for the second one. Each says what the charger does **right now**:
- **Stop charging at 80 %**: charging stops at 80 %: the battery wears out more slowly. It doesn't bring a fuller battery down: plugged in at 100 %, it stays at 100 % until you use it. The Hub's status line then says "80 % limit" instead of "charging".
- **Direct power when plugged in**: plugged in, the Thor runs from the charger and the battery rests (cooler, and kinder to it in long sessions).
- **Rest the battery by itself** (**Off** by default): Wayfinder turns **Direct power** on for you.
  - **At a level**: plugged in, once the battery reaches your level (**From this level**: 20 %, 40 %, 60 % or 80 %), Direct power goes on and the battery rests. Below the level, it charges first.
  - **While playing**: the same, but only while a game is open, to keep it cooler.
  - Wayfinder turns off only what it turned on: when you unplug, the game closes or you pick **Off**. Once on, it stays on until the battery is 3 points under the level. If you turn Direct power off by hand, it stays off until you unplug. A Direct power you turned on yourself is never touched.

Wayfinder checks that AYN's system applied the switch, and applies it itself if not.

## Battery tiles in the Quick panel

- **Direct power**: the same setting as **Direct power when plugged in** above.
- **80 % charge limit**: the same setting as **Stop charging at 80 %** above.
- **Battery saver**: Android's battery saver (not while charging).

## Needs the Thor's system service

Sleep actions, the lid guard and the Wi-Fi scanner guard use the Thor's own system service, and need Wayfinder's service running. If they do nothing, see [Help, troubleshooting & FAQ](Help-troubleshooting-and-FAQ).

## Credit: SleepManager

The ideas behind Sleep & standby come from [SleepManager](https://github.com/Baggio94/SleepManager), by Baggio94: the community's sleep app for the Thor. Closed-lid protection, false-wake handling, the dock, turning Wi-Fi, Bluetooth, Tailscale, Syncthing and JamesDSP off while asleep, the conditions and delays, putting back only what was on, and the standby statistics. Thank you! Wayfinder's version is written from scratch: no SleepManager code was copied. If you want a dedicated sleep app, SleepManager does all this and more. If it's installed, Wayfinder keeps its own sleep features off unless you turn them on.

## See also
- [Screens, brightness & sound](Screens-brightness-and-sound): turn the bottom screen off, frame-rate counter with battery.
- [Stick lights](Stick-lights#blink-on-low-battery): the rings blink red when the battery is low.
- [Quick panel](Quick-panel)
