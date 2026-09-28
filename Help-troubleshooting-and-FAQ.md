# Help, troubleshooting & FAQ

## The Help & status page

Wayfinder → **Help & status**. At the top it says "Everything is set up", or "A couple of things need attention".

| Section | What's there |
|---|---|
| **Take the tour** | Replay the welcome tour (about 2 minutes). |
| **Support Wayfinder** | The Ko-fi page, if you want to support the project. |
| **Setup** | **Accessibility service** ("on", or "turn on") and **Battery optimisation** ("disable (recommended)", or "disabled ✓"). |
| **Back up and restore** | See [Backup and restore](#backup-and-restore) below. |
| **Screens right now** | The app on the top and on the bottom screen. |
| **If something's wrong** | Common problems, each with its answer — and a **Fix ›** link where there is one. |
| **System access** | Whether Wayfinder can run system commands, and the state of the **input layer**. |
| **Check for updates** | On or off. Once a day, Wayfinder asks GitHub for the latest version number — nothing about you is sent. |
| **Open-source licenses** | The libraries inside Wayfinder. |

At the very bottom, a **Version …** line shows your Wayfinder version — useful for bug reports.

### System access

- **Moving apps, brightness, audio, sleep** — "working ✓", or "not reachable — press to check again". If it stays unreachable: turn off **"Force SELinux"** in the Thor's settings, then restart the Thor.
- **Input layer (game controls, gyro, macros)** — one of:
  - "working ✓"
  - "off" (you turned it off)
  - "starting…"
  - "stopped: *reason* — press to try again" — press the row to start it again. The reason is useful in a bug report.

## Troubleshooting

### Moving apps, brightness or sleep do nothing
Check **System access** on the Help & status page. If it isn't working: turn off **"Force SELinux"** in the Thor's settings, then restart the Thor. (It is off out of the box.)

### Home combos do nothing
- AYN's **"Home needs two presses"** must be **off**. Wayfinder shows a button **Home combos can't work yet** when it's on — press it. Or go to **Controller → Home needs two presses** and turn it off.
- Only in one app? That app's combos may be **Off**: **App profiles** → the app → **Wayfinder combos** → **Normal**. (When combos are off in an app, holding Home shows "Wayfinder's button combos are off in *app*".)

### One app needs Home and Back for itself
Turn Wayfinder's combos off for that app only: **App profiles** → the app → **Wayfinder combos** → **Off**. Home and Back then work as usual in that app; your other apps keep their combos. If only Back is the problem, set that app's **Back button** to **The game** instead. See [App profiles](App-profiles#how-to-let-one-app-keep-home-and-back).

### Home on the bottom screen says "No home screen found for this screen"
Wayfinder sends that screen back to the home screen it last saw there. If it hasn't seen one yet, it tries Android's second-screen home; if there is none, you see "No home screen found for this screen — open your launcher there once". Open your launcher (home screen app) on the bottom screen once; after that, Home can find it. The same goes for the actions **Home on the bottom screen** and **Home on both screens**.

### No controller at all
Hold **Home + Back for 5 seconds**. The input layer turns off and AYN's own controller comes back. Turn it on again from **Controller → Input layer**.

### A game sees two controllers, or buttons act twice
Wayfinder gives games a copy of the controller and hides AYN's. Turn **Input layer** off and on again on the Controller page — or restart the game.

### A game ignores the controller
Some games only listen to controller #1. The Hub's status strip warns when the copy isn't #1 (a **Game controls** cell with an amber dot). Turning the input layer off and on fixes it.

### "Input layer couldn't start"
If you see "Input layer couldn't start (…) — your controller works as usual", your controller still works normally; only Game controls, gyro and macros are paused. Try again from **Controller → Input layer**, or press the **Input layer** row under **Help & status → System access**.

The words in brackets say why. When Wayfinder couldn't trust its own helper file, the message says exactly what was wrong: the file is missing, it belongs to someone else (its owner), or other apps could change it (its permissions). The same reason shows on the **Input layer** row ("stopped: … — press to try again").

Using Wayfinder in a second Android user or a work profile? The input layer works there too.

If it keeps failing, note the exact reason shown and [report it](#report-a-bug).

### The controller works the wrong screen
**Home + right stick up** sends it to the top screen, **Home + right stick down** to the bottom one. How it follows you (touch, where you send it, always top, always bottom) is on the Controller page. Hold Home to see which screen has it. See [The controller](The-controller).

### A stick moves on its own (drift)
**Controller → Test the controller** measures it and sets a deadzone for every game in one press. For one game differently: Game controls, that stick. See [The controller](The-controller#test-the-controller-stick-drift).

### Recent apps doesn't open (double Back does nothing)
Android refuses Recents while it thinks the Thor's first setup isn't finished — a system reset can leave it that way. Wayfinder then shows **Recent apps can't open** at the top of the Hub and of the troubleshooting list. Press it to fix it.

### RetroArch: the Back button / Back hotkeys
By default, Wayfinder uses Back (hold = move / swap, and so on). In **App profiles** → RetroArch → **Back button**:
- **Automatic** (default) — Back goes to RetroArch when RetroArch's own settings use Back for a hotkey or its menu.
- **The game** — Back always goes to the app (held too). No Back combos in that app.
- **Wayfinder** — Wayfinder keeps Back.

This works for any app, not only RetroArch.

### An app won't move, or restarts when it moves
Most apps move fine, but a few heavy or unusual apps may restart or refuse to move. If an app misbehaves after a move, try **App profiles** → the app → **When it moves to the other screen** → **Reopen**: it then closes and opens again on the other screen. See [App profiles](App-profiles#when-it-moves-to-the-other-screen-firefox).

### Firefox crashes after I move it
Firefox and browsers built on it could crash after a move, as soon as you selected a word or opened a menu. So Wayfinder moves them by **reopening** them on the other screen: the browser closes and opens again there, and your tabs come back. This is automatic — nothing to set.

- If it still crashes, check **App profiles** → the browser → **When it moves to the other screen**: it should say "it reopens there". Choose **Reopen** if a Firefox-based browser isn't recognised.
- Reopening needs the Thor's system service: check **Help & status → System access** (see [above](#system-access)).

### I can't swap onto the other screen
If a game or frontend draws its own second screen there, Wayfinder can't put an app under it and says: "…shows *app*'s second screen — an app can't go under it. Turn it off in *app* to swap."

### The AYN button opens AYN's drawer, not the Quick panel
Turn on **Quick panel → The AYN button opens the quick panel**.

### "Game controls: start a game on this screen first"
**Home + X** opens the controls of the game on the controller's screen. Start the game first, and make sure the controller is on its screen.

### "Keyboard & mouse needs the second screen"
The deck opens on the screen without the game, so it needs both screens.

### The clipboard list is empty, or says it needs Wayfinder Keyboard
Only the keyboard in use can read the clipboard, so the list is kept by **Wayfinder Keyboard** while it's your keyboard: use the big button at the top of Wayfinder → **Keyboard** (see [Turn it on](Keyboard-and-mouse#turn-it-on)). The list also empties after an hour, when Android clears its clipboard, or when you switch to another keyboard. A password you copied isn't in the list on purpose: text marked as sensitive is skipped. See [Keyboard & mouse](Keyboard-and-mouse#the-clipboard-key).

### "No gyro for this game"
The **Gyro on / off** action only works for a game with gyro set up: **Home + X** → **Gyro**.

### A macro I imported does nothing
Macros from a shared file arrive **switched off**. Open the button in Game controls, check the steps, then press **Turn it on**.

### My settings for Game controls do nothing
Check that **Controller → Input layer** is on. Game controls, gyro and macros need it.

## FAQ

**Does Wayfinder need root, a computer or Shizuku?**
No. It uses the Thor's own system service. Root and Shizuku are only used as a backup if you already have them.

**Does the Quick panel pause my game?**
No, the game keeps running under it.

**Can I still use AYN's drawer?**
Yes: turn off **The AYN button opens the quick panel** on the Quick panel page.

**Do Bluetooth or USB controllers work?**
Yes. They work alongside; Wayfinder's input layer only takes over the Thor's own controls.

**How do I know there's a new version?**
When there is one, a small **Update available** pill with an orange dot appears next to **Ready** on Wayfinder's main page. Press it to open the release page, then install the new APK over the old one — your settings stay. Wayfinder checks at most once a day, when you open it; turn it off in **Help & status → Check for updates**.

**Can I change the combos?**
Yes, all of them: **Controller → Combos — Home, Back and the AYN button**. See [The controller](The-controller).

**Do screenshots include private things?**
Screenshots and screen recordings capture everything shown, including what apps hide from screenshots (passwords, banking).

## Backup and restore

On **Help & status → Back up and restore**:
- **Back up now** — saves a file in **Download / Wayfinder**.
- **Send a backup…** — share it to Drive, mail or another app.
- **Restore from a file…** — you'll see what it contains first.

**Important:** a backup restores **everything** only on the same Thor, with the same installation of Wayfinder. If Wayfinder is uninstalled or its data is cleared — or on another Thor — a backup still brings back your **controller mappings**, but not your combos and settings. Keep a fresh backup, and set those up again after a reinstall.

A full restore replaces everything and restarts Wayfinder.

## Report a bug

Bug reports and ideas are welcome as **issues on GitHub**: <https://github.com/Thor-Wayfinder/thor-wayfinder/issues>

To help, please include:
1. Your **Wayfinder version** (at the bottom of **Help & status**).
2. What you did, what you expected, and what happened.
3. The app or game (and emulator) you were using.
4. What **Help & status → System access** shows, including the **Input layer** row.
5. For sleep or battery problems: **Sleep & standby → What it did → Copy report**, and paste it.

**Security problems:** please don't open a public issue. Use **Report a vulnerability** on the repository's **Security** tab (private).

## See also
- [Getting started](Getting-started)
- [Privacy & permissions](Privacy-and-permissions)
