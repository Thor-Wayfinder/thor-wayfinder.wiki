# App profiles

**App profiles** gives one app its own settings: the screen it opens on, the bottom screen, performance, fan, refresh rate, combos, controls, stick lights and its guide.

**Nothing changes unless you set it.** Everything you don't touch stays as usual. (One exception: Firefox and browsers built on it move to the other screen by reopening there — see [below](#when-it-moves-to-the-other-screen-firefox).)

## Open it

Wayfinder → **App profiles**.

Apps are shown as tiles in three groups:
- **ON THE SCREENS NOW**
- **GAMES AND EMULATORS**
- **OTHER APPS**

In each group, apps you already set up come first. Use **Find an app…** to search by name.

Each tile shows what's set for that app (for example "Opens on the bottom screen · Performance high · Own lights"), or **Default** when nothing is set.

## An app's settings

Press an app. A window opens with two columns. Press **Done** (or **B**) to close it.

### Left column: screens and hardware

| Setting | Choices | What it does |
|---|---|---|
| **Opens on** | **Any screen** (default) / Top / Bottom | The screen this app always opens on. See [Two screens](Two-screens#opens-on-each-app-on-its-own-screen). |
| **When it moves to the other screen** | **Automatic** (default) / Keep running / Reopen | How this app moves when you move or swap it. See [below](#when-it-moves-to-the-other-screen-firefox). |
| **Bottom screen while *app* is on top** | **Usual** (default) / Keep on / Off | **Off** turns the bottom screen off when this app comes to the top screen. **Keep on** keeps it on (and stops the "turn it off when unused" timer). |
| **Performance** | **Usual** / Standard / Medium / High | Usual = your AYN setting. |
| **Fan** | **Usual** / Off / Quiet / Smart / Sports / Custom | |
| **Refresh rate** | **Usual** / 60 Hz / 120 Hz | |
| **Frame-rate counter** | **Usual** / Shown / Hidden | Show or hide the FPS counter for this app. |

### Right column: controller and guide

| Setting | Choices | What it does |
|---|---|---|
| **Wayfinder combos** | **Normal** / Custom / Off | Normal = your usual combos. Custom = combos just for this app (press **Edit ›**). Off = no Wayfinder combos here: all buttons go to the app. |
| **Back button** | **Automatic** / Wayfinder / The game | Who gets the controller's Back button in this app (see below). |
| **Game controls** | **Open Game controls ›** | This app's buttons, face buttons, gyro, macros. See [Game controls](Game-controls). |
| **Stick lights** | **Usual** / Own | Own = this app has its own lights (press **Edit ›**). See [Stick lights](Stick-lights). |
| **Guide & notes on the bottom screen** | **Off** / Guide & notes | Opens the guide with this app. **Open now ›** opens it right away. See [Guide & notes](Guide-and-notes). |

### The Back button (RetroArch and other emulators)

Normally Wayfinder uses the controller's Back button (hold = move / swap, double = recent apps…). Some apps want Back for themselves — for example RetroArch, if you use Back for its menu or a hotkey.

**Back button:**
- **Automatic** (default) — for RetroArch, Back goes to RetroArch when RetroArch's own settings use Back for a hotkey or the menu. For other apps, Wayfinder keeps Back.
- **Wayfinder** — Wayfinder's Back (its taps, hold and combos).
- **The game** — Back goes to the app (held too), and no Back combos work in this app.

### When it moves to the other screen (Firefox)

Most apps keep running when Wayfinder moves them to the other screen. A few don't like it: Firefox, and browsers built on Firefox, could crash after a move as soon as you selected a word or opened a menu. So these browsers **move by reopening** on the other screen instead: the app closes and opens again there, and your tabs come back.

**When it moves to the other screen:**
- **Automatic** (default) — Firefox-based browsers reopen; every other app keeps running.
- **Keep running** — the app moves live, like other apps.
- **Reopen** — the app closes and opens again on the other screen. Try it for an app that misbehaves after a move.

The line above the choice says what happens for this app: "…it keeps running", or "…it reopens there (tabs and state reload)". For a Firefox-based browser on **Automatic**, it adds "(automatic: Firefox-based browsers reopen)".

This is for when you **move or swap** the app (**Hold Back**, or the **Move / swap apps** tile). Reopening needs the Thor's system service (see [Help & status → System access](Help-troubleshooting-and-FAQ#system-access)); without it, the app moves live.

## How to: let one app keep Home and Back

Some apps need the controller's Home and Back for themselves. You can turn Wayfinder's combos off for that app only:

1. Wayfinder → **App profiles** → the app.
2. Under **Wayfinder combos**, choose **Off**. The line above it says "Wayfinder combos: off (all buttons go to *app*)".

In that app, Home and Back now do what Android normally does, and no Wayfinder combo runs there. Other apps keep your combos. If you hold Home in that app, a hint reminds you: "Wayfinder's button combos are off in *app*". Choose **Normal** again to get your combos back.

Only Back? Set **Back button** to **The game** instead (see below): Wayfinder keeps its Home combos, and Back goes to the app.

## Two apps open at once

When each screen has an app with a profile:
- **Performance and fan:** the more demanding one wins.
- **Buttons and stick lights:** the app that has the controller.
- **Bottom screen:** the app on top decides.

## One game inside an emulator

Games inside an emulator can each have their own controls, performance, fan, refresh rate, bottom screen, frame-rate counter and lights. Start the game, press **Home + X**, and pick "**Controls just for …**". See [Game controls](Game-controls#one-game-its-own-controls-which-game).

The app's tile then shows "N game profile(s)".

You can also save a game's performance, fan, refresh rate and bottom screen right from the [Quick panel](Quick-panel#keep-for-this-game) with **Keep for *game***.

## Import controls

At the top of App profiles: **Import controls** — load controls someone shared with you (a file). You see what the file contains before anything is saved. See [Game controls](Game-controls#share-and-import-controls).

## See also
- [Game controls](Game-controls)
- [The controller](The-controller) — combos for all apps.
