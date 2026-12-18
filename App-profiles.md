# The Games page

**Games** gives one game or app its own settings: the screen it opens on, the bottom screen, performance, fan, refresh rate, combos, the Back button, Game controls, stick lights and its guide (most of them in its Game controls).

(This page used to be called **App profiles**.)

**Nothing changes unless you set it.** Everything you don't touch stays as usual. (One exception: Firefox and browsers built on it move to the other screen by reopening there. See [below](#when-the-app-moves-firefox).)

## Open it

Wayfinder → **Games**.

Apps are shown as tiles in three groups: **ON THE SCREENS NOW**, **GAMES AND EMULATORS** and **OTHER APPS**. In each group, apps you already set up come first. Use **Find an app…** to search by name.

Each tile says what's set for that app (for example "Opens on the bottom screen · Performance high · Own lights"), or **Not set up**.

## An app's page

Press a tile. Its page opens: the same page **Home + X** opens in a game.

- **Game controls** is at the top: the app's buttons, face buttons, gyro, macros, and its **Game settings**: **Performance** (performance, fan, refresh rate, the bottom screen, the frame-rate counter and stick lights), Player 1, Game controls in this app, and the controller when the app moves. See [Game controls](Game-controls).
- Its own settings are below, under the app's name (on a game inside an emulator: **All of *app***).

The page opens on Game controls for a game, an emulator, or an app that's running or has controls of its own. For another app, or with Game controls turned off in Features, it opens on the settings. **B** goes back to Games, on the same tile.

### The app's own settings

| Setting | Choices | What it does |
|---|---|---|
| **Opens on** | **Any screen** (default) / Top / Bottom | The screen this app opens on when it starts. Any screen: Android picks the screen. See [Two screens](Two-screens#opens-on-each-app-on-its-own-screen). If the app is already showing on a screen, it stays there. |
| **Wayfinder combos** | **Usual** (default) / Custom / Off | Usual = your combos. Custom = combos just for this app (its editor opens; **Edit its combos** later). Off = no Wayfinder combo here: every button goes to the app. |
| **Stick lights** | **Usual** / Own | Own = this app has its own lights (press **Edit ›**). See [Stick lights](Stick-lights). Not shown when Stick lights is turned off in [Features](Features-and-simple-setup). |
| **Guide & notes** | **Off** (default) / Guide & notes | Opens the guide on the bottom screen when this app comes to the top screen. **Open it now** opens it right away. See [Guide & notes](Guide-and-notes). |

Under **More options**:

| Setting | Choices | What it does |
|---|---|---|
| **When the app moves** | **Automatic** (default) / Keep running / Reopen | How this app moves to the other screen. See [below](#when-the-app-moves-firefox). |
| **Back button** | **Automatic** (default) / Wayfinder / The game | Who gets the controller's Back button in this app. See [below](#the-back-button-retroarch-and-other-emulators). |

Game controls on or off for this app: **Home + X** → **Game settings** → **Game controls in this app** (see [below](#game-controls-for-one-app)). The bottom screen for this app: **Game settings → Performance → Bottom screen while *app* is on top**: **Off** turns the bottom screen off when this app comes to the top screen, **Keep on** keeps it on and stops **When unused** (also while this app is on the bottom screen, or its own second screen covers it), **Usual** follows your usual setting.

### Your home screen app

A home screen app (a launcher such as Cocoon or iiSU) can have its own settings too: the bottom screen, performance, fan, refresh rate, stick lights, combos and the frame-rate counter. They count while no app is open on either screen. Left at **Usual**, a launcher changes nothing.

## ClusterTune, Pulse and other apps

**ClusterTune or Pulse installed, or another app that holds the CPU limits** (such as Thor Guard's CPU caps): Wayfinder leaves the CPU to it, so the two never fight:
- no per-game **Performance** (here, in Game controls → **Game settings** → **Performance**, and in **Keep for *game***);
- the Quick panel's **Performance** shortcut and widget show the tuner's name (or **Another app**) and change nothing (AYN's Medium and High raise the CPU's minimum speeds: above the tuner's limits, the CPU would sit pinned at them, hotter);
- with Pulse, the per-game fan and refresh rate stand down too.

Use the tuner's own profiles; everything else in Wayfinder works as usual. Nothing is deleted: if the tuner is uninstalled, or the other app lets go of the CPU limits, your choices come back (within a few seconds). For another app, **Help & status → Other apps on this Thor** shows **Another app: handled**.

**The ClusterTune tile** (new in 1.5): with ClusterTune 1.5 or later, the Quick panel can show ClusterTune's profile and switch it in one press. The first press makes ClusterTune ask whether Wayfinder may use it. See [The ClusterTune tile](Quick-panel#the-clustertune-tile). **Help → Other apps** mentions it too.

**Other apps that do the same job as a part of Wayfinder:** when one is active, the Hub says so once, with what to do.

| App | What both do | What to do |
|---|---|---|
| Mjolnir | The Home button | Use one for Home: turn Mjolnir's Home routing off, or move Wayfinder's Home combos to another button. |
| BiFrost | The stick lights | Wayfinder's [Stick lights](Stick-lights) → **AYN's own**, or turn BiFrost off. |
| OdinTools | Performance and the fan per app | Leave Wayfinder's games on **Usual**, or turn OdinTools' app overrides off. |
| SleepManager | Sleep and the lid | Handled: Wayfinder's sleep actions stay off unless you turn them on. See [Sleep & battery](Sleep-and-battery). |

**Help & status → Other apps on this Thor** lists every one found, handled or not; press one to open the page where it's set.

## The Back button (RetroArch and other emulators)

Normally Wayfinder uses the controller's Back button (hold = move / swap, double = recent apps…).

**While Game controls run** for the app, Wayfinder shares Back with the game:
- a **short Back** reaches the game as the controller's own Back button,
- **Back pressed while you hold another button** (for example **Select + Back**, RetroArch's menu) goes straight to the game,
- **hold Back**, double tap and triple tap stay Wayfinder's (hold = move / swap).

**Games** → the app → **More options → Back button**:
- **Automatic** (default): as above while Game controls run. Without them: for RetroArch, Back goes to RetroArch when RetroArch's own settings use Back for a hotkey or the menu; for other apps, Wayfinder keeps Back.
- **Wayfinder**: Wayfinder's Back (its taps, hold and combos).
- **The game**: Back goes to the app (held too), and no Back combos work in this app.

## Game controls for one app

A few games don't react well to Wayfinder's copy of the controller. In the game, press **Home + X** → **Game settings** → **Game controls in this app**:
- **Usual**: what **Controller → Where Game controls work** says.
- **On**: Game controls run for this app, whatever that says.
- **Off**: this app gets the Thor's own controller. Its Game controls then do nothing, and Game controls says so in red.

For a game inside an emulator, this is set for the whole emulator.

## When the app moves (Firefox)

Most apps keep running when Wayfinder moves them to the other screen. A few don't like it: Firefox, and browsers built on Firefox, could crash after a move as soon as you selected a word or opened a menu. So these browsers **move by reopening** on the other screen instead: the app closes and opens again there, and your tabs come back.

**Games** → the app → **More options → When the app moves**:
- **Automatic** (default): Firefox-based browsers reopen; every other app keeps running. The choice says which.
- **Keep running**: the app moves live, like other apps.
- **Reopen**: the app closes and opens again on the other screen. Try it for an app that misbehaves after a move.

This is for when you **move or swap** the app yourself (**hold Back**, or the **Move / swap apps** shortcut). App pairs, **Opens on** and a combo that opens it move it live. Reopening needs the Thor's system service (see [More → Help & status → System access](Help-troubleshooting-and-FAQ#system-access)); without it, the app moves live.

## How to: let one app keep Home and Back

Some apps need the controller's Home and Back for themselves. You can turn Wayfinder's combos off for that app only:

1. Wayfinder → **Games** → the app.
2. Under **Wayfinder combos**, choose **Off**.

In that app, Home and Back now do what Android normally does, and no Wayfinder combo runs there. Other apps keep your combos. If you hold Home in that app, a hint reminds you: "Wayfinder's button combos are off in *app*". Choose **Usual** again to get your combos back.

Only Back? Set **Back button** to **The game** instead (see above): Wayfinder keeps its Home combos, and Back goes to the app.

## Two apps open at once

When each screen has an app with a profile:
- **Performance and fan:** the more demanding one wins.
- **Buttons and stick lights:** the app that has the controller.
- **Bottom screen:** the app on top decides.

## One game inside an emulator

Games inside an emulator can each have their own controls, performance, fan, refresh rate, bottom screen, frame-rate counter and lights. Start the game and press **Home + X**: it opens that game's own controls. See [Game controls](Game-controls#one-game-its-own-controls-which-game).

Games with their own controls are listed in **Which game?** (the name at the top of Game controls).

You can also save a game's performance, fan, refresh rate and bottom screen right from the [Quick panel](Quick-panel#keep-for-this-game) with **Keep for *game***.

## Import controls

At the top of the Games page: **Import controls** loads controls someone shared with you (a file). You see what the file contains before anything is saved. See [Game controls](Game-controls#share-and-import-controls).

## See also
- [Game controls](Game-controls)
- [The controller](The-controller): combos for all apps, and where Game controls work.
