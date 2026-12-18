# Help, troubleshooting & FAQ

## The Help & status page

Wayfinder → **More → Help & status**. At the top it says "Everything is set up", or "A couple of things need attention". It opens on the first thing that needs you.

**Status**
- **Accessibility service**: "working ✓", or off, with a press to turn it on. **Turn off**, beside it, turns Wayfinder off for a game that refuses to run beside an accessibility app. It asks for a second press. One press on this row, or on Wayfinder's home, turns it back on.
- **The setup checks**: the same list as the tour's Quick setup. Each line has a ✓, or a button that fixes it.
- **System access**: whether Wayfinder can run system commands (see below).
- **Input layer**: whether Game controls run. Press it to start them again. The reason it stopped is useful in a bug report.

**Other apps on this Thor** (only when there are some): apps that do the same job as a part of Wayfinder. Press one to open the page where you choose.

**If something's wrong**
- **Bottom screen stays black**: **Turn it back on** fixes it, whatever turned it off, touch or no touch. A double tap on the black screen does it too.
- **Screen log**: what the screens did lately, and when Android closed Wayfinder, your game or your home app to free memory. **Copy report** copies it for a bug report (see [The bottom screen stays black](#the-bottom-screen-stays-black-but-touch-still-works)).
- **Gentler memory killer** (off by default): see [Wayfinder or my home app closes when a game loads](#wayfinder-or-my-home-app-closes-when-a-game-loads).
- **Questions and fixes**: the common problems. Each one has its answer, and a **Fix** row when Wayfinder can take you to the setting.

**Back up and restore**: Back up now, Send a backup, Restore from a file, and Automatic backups (see [below](#backup-and-restore)).

**About**: Take the tour, Check for updates, Guide & notes data, Support Wayfinder, and **Open-source licenses**. Your Wayfinder version is at the very bottom, useful for bug reports.

**Open-source licenses** lists the libraries inside Wayfinder, and the word lists of swipe typing: the words come from **FrequencyWords** (CC BY-SA 4.0), and the words it flags as offensive (hidden while Block offensive words is on) from **LDNOOBW** (the List of Dirty, Naughty, Obscene, and Otherwise Bad Words, CC BY 4.0). Slurs are removed from those lists. Both licences are there in full.

Every setting has its own help too: press **Y** on it (or touch its **?**). A sheet says what it does, every choice and its default.

### System access

- **System access** (moving apps, brightness, audio, sleep): "working ✓", or not reachable, with a press to check again. If it stays unreachable: turn off **"Force SELinux"** in the Thor's settings, then restart the Thor.
- **Input layer** (Game controls, gyro, macros): working ✓; off (**Where Game controls work** is set to **Nowhere**: press to turn them on); off for this app (with **Games you set up**, or an app set to **Off**); starting…; or stopped, with the reason (press to try again; the reason is useful in a bug report). While it works, a press opens **Controller → Where Game controls work**.

Pressing the row while Game controls aren't running starts them again and keeps your **Where Game controls work** choice. If it's set to **Nowhere**, it goes back to where it was before it was turned off (**Everywhere** if there's nothing to go back to).

## Troubleshooting

### Wayfinder is off after a restart

While the Thor starts, Android sometimes stops apps to free memory, Wayfinder too. Android then leaves Wayfinder's service off until it's turned off and on again.

Wayfinder handles this by itself: about a minute after the Thor starts (and once more a couple of minutes later), it checks. If its service is on in Android's settings but not running, Wayfinder turns it off and on again. Opening Wayfinder also starts this check. It needs the Thor's system service (see [System access](#system-access)). If you turned the service off yourself, Wayfinder leaves it off.

Still off? Open **More → Help & status** and press **Accessibility service**.

### A game won't start while Wayfinder is on

Some games refuse to run beside an accessibility app. Turn Wayfinder off: **Turn off** beside Accessibility service on Help & status, the **Turn Wayfinder off** combo, or the Quick panel's shortcut. To turn it back on, open Wayfinder and press **Turn Wayfinder back on**.

### Moving apps, brightness or sleep do nothing
Check **System access** on the Help & status page. If it isn't working: turn off **"Force SELinux"** in the Thor's settings, then restart the Thor. (It is off out of the box.)

### Home combos do nothing

- AYN's **"Home needs two presses"** must be **off**. Wayfinder shows a button **Home combos can't work yet** when it's on: press it. Or go to **Controller → The Thor → More options → Home needs two presses** and turn it off.
- Only in one app? That app's combos may be **Off**: **Games** → the app → **Wayfinder combos** → **Usual**. (When combos are off in an app, holding Home shows "Wayfinder's button combos are off in *app*".)
- Only the screen-switching combos work? You may have chosen **Just switching screens**: turn **More combos** back on in **More → Features** (see [Features & simple setup](Features-and-simple-setup)).

### One app needs Home and Back for itself
Turn Wayfinder's combos off for that app only: **Games** → the app → **Wayfinder combos** → **Off**. Home and Back then work as usual in that app; your other apps keep their combos. If only Back is the problem, set that app's **Back button** to **The game** instead. See [the Games page](App-profiles#how-to-let-one-app-keep-home-and-back).

### Home on the bottom screen says "No home screen found for this screen"

Wayfinder sends that screen back to the home screen it last saw there. If it hasn't seen one yet, it tries Android's second-screen home. If there is none, it says so: open your launcher (home screen app) on the bottom screen once, and after that Home can find it. The same goes for the actions **Home on the bottom screen** and **Home on both screens**.

### No controller at all

Hold **Home + Back for 5 seconds**. Game controls turn off (**Where Game controls work** is set to **Nowhere**) and AYN's own controller comes back. To turn them on again, press the **Input layer** row in **More → Help & status**: it goes back to where it was before.

### A game sees two controllers, or buttons act twice

In **Controller → Where Game controls work**, set it to **Nowhere** and back, or restart the game. Choose Wayfinder's copy as the game's player 1 once. To tell the two apart, turn on **Controller → The Thor → More options → Its name in games**: the copy then shows as "Odin Controller (Wayfinder)". Some emulators may then ask you to set up their buttons again.

### A game ignores the controller

Some games only listen to controller #1. The Hub's status strip warns when the copy isn't #1 (a **Game controls** cell with an amber dot). Set **Controller → Where Game controls work** to **Nowhere** and back.

Some games don't react to the copied controller at all. For that game only, turn Game controls off: in the game, **Home + X** → **Game settings** → **Game controls in this app** → **Off**. (For a game inside an emulator, this is set for the whole emulator.) The game then gets the Thor's own controller (its Game controls do nothing there).

### My Game controls do nothing in one game

- Check **Controller → Where Game controls work**. With **Games you set up**, they run only in games with a change in Game controls. Change something for that game and they start.
- Check that game's **Game controls in this app** isn't **Off** (**Home + X** → **Game settings**). Game controls says in red that they are off in that app, with **Turn it on for *app***.

### Game controls couldn't start

If you see "Game controls couldn't start (…)", your controller still works as usual; only Game controls, gyro and macros are paused. Try again from **More → Help & status → Input layer**.

The words in brackets say why. When Wayfinder couldn't trust its own helper file, the message says exactly what was wrong: the file is missing, it belongs to someone else (its owner), or other apps could change it (its permissions). The same reason shows on the **Input layer** row.

Using Wayfinder in a second Android user or a work profile? Game controls work there too.

If it keeps failing, note the exact reason shown and [report it](#report-a-bug).

#### "Game controls couldn't start (exit 4)"

On some Thors, AYN's controller doesn't restart when Game controls take over, and they stopped with "exit 4". Wayfinder handles this by itself: after two tries, it starts them in a **compatibility mode** (another way to start, with nothing to set). The **Input layer** row in Help & status then says "working ✓ · compatibility mode".

In compatibility mode the copy can be controller #2 (AYN's own controller keeps #1, hidden from games), so the Hub doesn't warn about the number there. Games still get the copy first; if one doesn't react to it, set its **Game controls in this app** to **Off** (**Home + X** → **Game settings**).

### The controller works the wrong screen

**Home + right stick up** sends it to the top screen, **Home + right stick down** to the bottom one. How it follows you (touch, where you send it, always top, always bottom) is in **Controller → Which screen has the controller**. Hold Home to see which screen has it. See [The controller](The-controller#which-screen-has-the-controller).

### The bottom screen wakes when my thumb brushes it

Turn on **Screens → Wake with a double tap**. Then it takes two taps to wake the bottom screen. See [Screens, brightness & sound](Screens-brightness-and-sound#wake-with-a-double-tap).

### The navigation bar keeps flashing
Turn off **Screens → More options → Keep the navigation bar hidden**. Wayfinder then never touches the navigation bar. See [Screens, brightness & sound](Screens-brightness-and-sound#keep-the-navigation-bar-hidden).

### Performance does nothing (ClusterTune, Pulse or another app limits the CPU)

That's on purpose: with ClusterTune or Pulse installed, or another app that holds the CPU limits (such as Thor Guard's CPU caps), Wayfinder leaves the CPU to it, so the two never fight. There is then no per-game performance, and the Quick panel's Performance tile changes nothing. Fan and refresh rate still work (except with Pulse, which sets them). **Help & status → Other apps on this Thor** then shows **Another app: handled**. Once the other app lets go of the limits, Performance comes back within a few seconds. Use the tuner's own profiles. With ClusterTune 1.5 or later, the Quick panel's [ClusterTune tile](Quick-panel#the-clustertune-tile) switches them. See [ClusterTune, Pulse and other apps](App-profiles#clustertune-pulse-and-other-apps).

### Wayfinder or my home app closes when a game loads

When a game loads, Android on the Thor often closes apps to free memory, very quickly, Wayfinder and the bottom screen's home included. Wayfinder comes back by itself, and meanwhile the controller, its button remaps and your connected controllers keep working (up to 20 seconds).

To make it rarer, turn on **More → Help & status → Gentler memory killer**. Android then waits ten times longer before it closes an app, and twice as long for the game in front. Wayfinder sets it at a quiet moment, never while an app opens, and not in the first 5 minutes after the Thor starts. Nothing is written to the Thor: a restart undoes it, and Wayfinder sets it again.

It is off by default because, when memory really runs out, the longer wait could freeze or restart the Thor. If the Thor restarts within 30 minutes of awake time after you turn it on, it turns itself off. It needs the Thor's system service, and it can't be used together with another memory tool, such as Thor Guard's Memory. The first time Android closes Wayfinder, your home or your game for memory, one silent notification offers it.

The **Screen log** says when Android closed Wayfinder, your game or your home app, and why. Other apps are only counted, never named.

### "… can conflict"
Another app does the same job as a part of Wayfinder (Mjolnir: the Home button; BiFrost: the stick lights; OdinTools: performance and the fan per app). The message says what to do; press it once you've read it. **Help & status → Other apps on this Thor** lists them all. See [ClusterTune, Pulse and other apps](App-profiles#clustertune-pulse-and-other-apps).

### A stick moves on its own (drift)

**Controller → The Thor → Test it** measures it and suggests a deadzone: hold **Start** there for a second and every game uses it. A connected controller has its own Test it. For one game differently: Game controls, that stick, **Deadzone**. See [The controller](The-controller#test-it-stick-drift).

### Recent apps doesn't open (double Back does nothing)

Android refuses Recents while it thinks the Thor's first setup isn't finished; a system reset can leave it that way. Wayfinder then shows **Recent apps can't open** at the top of the Hub and of the troubleshooting list. Press it to fix it.

### RetroArch: the Back button / Back hotkeys

While Game controls run for RetroArch, Back is shared:
- a **short Back** reaches RetroArch as the controller's own Back button,
- **Select + Back** (RetroArch's menu, or any Back pressed while you hold another button) goes straight to RetroArch,
- **hold Back** still moves / swaps RetroArch, like in other apps.

In **Games** → RetroArch → **Back button**:
- **Automatic** (default): as above while Game controls run. Without them, Back goes to RetroArch when RetroArch's own settings use Back for a hotkey or its menu.
- **The game**: Back always goes to the app (held too). No Back combos in that app.
- **Wayfinder**: Wayfinder keeps Back.

This works for any app, not only RetroArch. See [the Games page](App-profiles#the-back-button-retroarch-and-other-emulators).

### RetroArch ignores the Thor's D-pad

RetroArch could stop answering the Thor's D-pad after Wayfinder restarts, Game controls stop and start, or the controller moves between screens (it shows "configured in port 2"). In 1.5 the Thor stays RetroArch's player 1. If it still happens, close RetroArch and open it again.

### An app won't move, or restarts when it moves
Most apps move fine, but a few heavy or unusual apps may restart or refuse to move. If an app misbehaves after a move, try **Games** → the app → **When the app moves** → **Reopen**: it then closes and opens again on the other screen. See [the Games page](App-profiles#when-the-app-moves-firefox).

### Firefox crashes after I move it

Firefox and browsers built on it could crash after a move, as soon as you selected a word or opened a menu. So Wayfinder moves them by **reopening** them on the other screen: the browser closes and opens again there, and your tabs come back. This is automatic: nothing to set.

- If it still crashes, check **Games** → the browser → **When the app moves**: it should say it reopens there. Choose **Reopen** if a Firefox-based browser isn't recognised.
- Reopening needs the Thor's system service: check **More → Help & status → System access** (see [above](#system-access)).

### I can't swap onto the other screen

If a game or frontend draws its own second screen there, Wayfinder can't put an app under it, and says so: turn that second screen off in the app to swap.

### The AYN button opens AYN's drawer, not the Quick panel

Open Wayfinder → **Quick panel** and turn on **AYN button opens the panel**. **More → Features → Quick panel** takes you there too.

### Home + X opens Games instead of Game controls

**Home + X** opens the controls of the game on the controller's screen. With no game there (the launcher, Wayfinder), Wayfinder opens its **Games** page, where each app's controls are. Start the game first, and make sure the controller is on its screen.

### A game asks for a name again and again when I type

Some games take the text as soon as no keyboard is showing. Turn on **Keyboard → Keep a thin bar** (it's on by default): a thin bar then stays on the game's screen while you type on the other one. Type the text, then press **Start** (or B). See [Keep a thin bar](Keyboard-and-mouse#keep-a-thin-bar).

### A black bar shows on the game's screen while I type

That's Android's keyboard bar. It comes with the thin bar Wayfinder keeps there for games that need one. Turn off **Keyboard → Keep a thin bar** to lose both, if your games don't need it.

### Swipe typing puts in the wrong word
The other words your swipe could be show above the keys until your next key: tap one to put it in instead. **Backspace** right after a swipe deletes the whole word. Swipe doesn't learn new words, and it isn't in Japanese, Chinese, Korean, Ukrainian, Arabic or Hebrew. To type letter by letter only, turn off **Keyboard → Swipe to type**. See [Swipe to type](Keyboard-and-mouse#swipe-to-type).

### "Keyboard & mouse needs the second screen"

The deck opens on the screen without the game, so it needs both screens. With one screen or on a TV, **Home + Y** turns on [Mouse mode](Keyboard-and-mouse#mouse-mode-a-pointer-any-controller-moves) instead.

### Mouse mode turned on by itself, or its clicks do nothing

Holding both stick clicks (L3 + R3) for 2 seconds turns Mouse mode on or off, on any controller: hold them again to turn it off. A game that only takes touches ignores mouse clicks: use a **Touch** button in [Game controls](Game-controls), or Keyboard & mouse's trackpad in **Touch** or **Direct**. See [Mouse mode](Keyboard-and-mouse#mouse-mode-a-pointer-any-controller-moves).

### The clipboard list is empty, or says it needs Wayfinder Keyboard
Only the keyboard in use can read the clipboard, so the list is kept by **Wayfinder Keyboard** while it's your keyboard: use the big button at the top of Wayfinder → **Keyboard** (see [Turn it on](Keyboard-and-mouse#turn-it-on)). The list also empties after an hour, when Android clears its clipboard, or when you switch to another keyboard. A password you copied isn't in the list on purpose: text marked as sensitive is skipped. See [Keyboard & mouse](Keyboard-and-mouse#the-clipboard-key).

### "No gyro for this game"

The **Gyro on / off** action only works for a game with gyro set up: **Home + X** → the **Gyro** pill.

### A macro I imported does nothing
Macros from a shared file arrive **switched off**. Open the button in Game controls, check the steps, then press **Turn it on**.

### My settings for Game controls do nothing

Check **Controller → Where Game controls work** (not **Nowhere**), and that game's own **Game controls in this app** (not **Off**). See [above](#my-game-controls-do-nothing-in-one-game).

### The bottom screen stays black, but touch still works

Touch not working either? The same fix applies.

Something turned it off underneath: another app, AYN's own "bottom screen off" (holding the AYN button), or a brightness at 0. Double tap the black screen, or press **More → Help & status → Bottom screen stays black → Turn it back on** (above **Questions and fixes**): Wayfinder turns it back on, whatever did it. The button works even when touch doesn't. The **Bottom screen off / on** action (a combo, the AYN button, the Quick panel) does the same when the screen is dark. If only one app stays black, move it to the top screen and back.

Since Wayfinder 1.5, while Wayfinder has the AYN button, it turns the bottom screen back on by itself within a second or two after AYN's own "bottom screen off" comes on, unless you just chose it in AYN's drawer. It does the same when you give the AYN button back to Wayfinder (**AYN button opens the panel** turned back on). Docked to a TV, it leaves it as it is, and it comes back on a few seconds after you unplug the TV.

If it keeps happening, open **More → Help & status → Screen log** (just below **Bottom screen stays black**), press **Copy report** and paste it into a [GitHub issue](https://github.com/Thor-Wayfinder/thor-wayfinder/issues). The report has your Thor's model, Wayfinder's version, the settings that matter here and the last 150 lines of what the screens did. It stays on the Thor until you copy it, is not in backups, and never records what is on the screens. It can name an app whose rule turned the bottom screen off, so read it before you post it.

### A Joy-Con's stick, a D-pad or the triggers do nothing

Turn on **Controller → Settings for every controller → Wayfinder handles controllers**: Wayfinder then reads the controller itself. A part still wrong: on the controller's page, **Set up its buttons**.

### A connected controller should be player 1 (or the Thor should)
Every app: **Controller → Settings for every controller → Player order**. One app or one game: its Game controls → **Game settings → Player 1**. A connected controller as player 1 needs Game controls on.

### Two Joy-Cons should be one controller
Hold L on the left one and R on the right one together for a second, or turn on **Settings for every controller → More options → Combine Joy-Cons**. One Joy-Con on its own, sideways: hold SL + SR.

### An emulator lost a controller
Emulators remember a controller by its id and its place. Map it once in the emulator. A controller that's off keeps its place for 30 minutes by default (see [Keep a player's place](Bluetooth-and-USB-controllers#keep-a-players-place)). Changing the player order changes places.

### A controller's face buttons are swapped in a game
PlayStation and Xbox controllers confirm with their bottom button, in games too. Map it again in the emulator, or choose **Like the Thor** under **Face buttons** on its page.

### The frame-rate counter is not over my game
It never shows over Wayfinder or a home screen. Check **Screens → More options → Show the frame rate → Screen**, and the game's own choice in **Game controls → Game settings → Performance → Frame-rate counter**.

### The stick lights blink red
The battery is low: at or below the level in **Stick lights → Blink on low battery** (15 % by default). Plug in and your lights come back. To turn it off or pick another level, see [Blink on low battery](Stick-lights#blink-on-low-battery).

### An imported EQ won't import, or sounds different
Import reads AutoEQ and Equalizer APO files (GraphicEQ or ParametricEQ) and JamesDSP presets (only their EQ). A JamesDSP backup (a `.tar.gz` file) isn't a preset: in JamesDSP, save a preset and pick that file. Points beyond what the EQ can play are limited, and the card says so. See [Import an EQ from a file](Screens-brightness-and-sound#import-an-eq-from-a-file).

### The Thor is hot or the battery drains while asleep (Wi-Fi)
You may see one or more of these: the Thor stays hot with the screens off, the battery goes down faster than it should, one core stays busy, and Wi-Fi stops finding networks.

The cause is a bug in the Thor's Android 13. Some Wi-Fi 7 routers nearby, yours or a neighbour's, send information that Android's Wi-Fi scanner can't read, and the scanner gets stuck on it. Google fixed this in 2023, but the Thor's Android doesn't have the fix, and only AYN can update it.

What to do:
- **Restart the Thor.** That clears it. It can come back while Wi-Fi is on near that router.
- Since Wayfinder 1.5, the [Wi-Fi scanner guard](Sleep-and-battery#wi-fi-scanner-guard) (on by default) spots it within a few minutes, moves the scanner to a small core so it makes less heat, and a notification offers **Restart**. The guard can't fix the bug itself: the restart does.
- Turn Wi-Fi off when you don't use it: a scanner that doesn't scan can't get stuck. With **Sleep actions** on (**Battery → Sleep & standby**), its **Wi-Fi** item does it while the Thor sleeps, in airplane mode too. With airplane mode off, Android can still scan with Wi-Fi off: turn off **Wi-Fi scanning** in Android's location settings as well.
- If your own router is Wi-Fi 7, turning off its Wi-Fi 7 or MLO (multi-link) feature should stop it.

## FAQ

**Does Wayfinder need root, a computer or Shizuku?**
No. It uses the Thor's own system service. Root and Shizuku are only used as a backup if you already have them.

**Does the Quick panel pause my game?**
No, the game keeps running under it.

**Can I still use AYN's drawer?**
Yes. Either turn off **AYN button opens the panel** on the Quick panel page, or keep the Quick panel and put **AYN's drawer** on the AYN button's hold (**Controller → Combos**, the AYN button rows).

**Wayfinder does too much for me. Can I keep only the screen switching?**
Yes: **More → Features → Just switching screens**. Nothing is deleted. See [Features & simple setup](Features-and-simple-setup).

**Do Bluetooth or USB controllers work?**
Yes. Wayfinder reads them itself and gives each one the Thor's Home, Back and AYN buttons. If a controller misbehaves, turn off **Controller → Settings for every controller → Wayfinder handles controllers**: AYN's system then reads it as before. See [Bluetooth and USB controllers](Bluetooth-and-USB-controllers).

**How do I know there's a new version?**
When there is one, a small **Update available** pill with an orange dot appears next to **Ready** on Wayfinder's main page. Press it to open the release page, then install the new APK over the old one: your settings stay. Wayfinder checks at most once a day, when you open it; turn it off in **More → Help & status → Check for updates**.

**Can I change the combos?**
Yes, all of them: **Controller → Combos**. See [The controller](The-controller).

**Can I turn off the brightness and volume pop-ups?**
Yes: **More → Hints & pop-ups → Pop-ups that confirm what you did**. A message that says something went wrong still shows.

**Can a combo play or pause my music?**
Yes: **Controller → Combos → + Add a combo**, then **Play / pause** (or **Next track**, **Previous track**) in **Music & video**. It works on what plays in the background, like Spotify or YouTube.

**Can I use a mouse pointer with any controller?**
Yes: [Mouse mode](Keyboard-and-mouse#mouse-mode-a-pointer-any-controller-moves). Hold both stick clicks for 2 seconds, or use its Quick panel shortcut.

**Does swipe typing learn what I type?**
No. It reads a word list for each language, inside the app, and learns nothing.

**Can I use my own EQ from AutoEQ or JamesDSP?**
Yes, for headphones, USB audio and Bluetooth: **Sound → Headphones & Bluetooth EQ → Import…**. See [Import an EQ from a file](Screens-brightness-and-sound#import-an-eq-from-a-file).

**What does a setting do exactly?**
Press **Y** on it (or touch its **?**): a sheet says what it does, every choice and its default.

**Where did a setting go?**
See [Where things moved](Where-things-moved), or type its name in **Search settings & features** on Wayfinder's home.

**Does uninstalling Wayfinder put everything back?**
Almost. A few values are kept by the Thor itself (the screens' colour, the performance mode, the bottom screen's volume…). Set them back before you uninstall: see [What Wayfinder changes that outlasts it](#what-wayfinder-changes-that-outlasts-it-and-how-to-reset-it).

**Do screenshots include private things?**
Screenshots and screen recordings capture everything shown, including what apps hide from screenshots (passwords, banking).

## What Wayfinder changes that outlasts it, and how to reset it

Most of what Wayfinder does stops when Wayfinder stops. A few values are kept by the Thor itself, even after a restart, and even without Wayfinder. **Uninstalling Wayfinder doesn't change them: set them back in Wayfinder before you uninstall it.**

| What stays | How to set it back in Wayfinder |
|---|---|
| **Colour (saturation)** of the screens | **Screens → More options → Colour** → **100 %** (as shipped). |
| **Performance mode** (Standard / Medium / High), AYN's own setting | The **Performance** shortcut of the Quick panel (each press: Standard, Medium, High). A game's own performance is undone when you leave the game, so leave it first. |
| **The bottom screen's volume**, AYN's own bottom-screen level | **More → Sound → Volume** → the **Bottom screen** slider, or **Same on both**. |
| **The speaker fix's stereo width** | Turn **Speaker sound fix** off (**More → Sound**): the width goes back to neutral. (Without Wayfinder, the widener itself is gone after a restart, so a leftover width does nothing.) |
| **The gesture bar**, hidden with **Hide both bars** | Turn off **Screens → More options → Keep the navigation bar hidden** (see below). |

**Gentler memory killer** writes nothing to the Thor: a restart undoes it. After an uninstall, it stays on until the Thor restarts.

**AYN's own switches:** what you change with the Quick panel's Android and Thor shortcuts, the battery switches, **Face buttons** (Controller → The Thor) or **Home needs two presses** are the Thor's (or Android's) own settings. They stay as you set them, just as if you had changed them in AYN's drawer or settings.

### The gesture bar stays hidden after I uninstalled Wayfinder
With **Hide both bars** picked and **Keep the navigation bar hidden** still on, the gesture bar stays hidden after an uninstall. Turn the switch off before you uninstall. Already uninstalled? From a computer, run `adb shell cmd overlay disable com.android.shell:wf_handle_light`, then `adb shell cmd overlay disable com.android.shell:wf_handle_dark`, then restart the Thor.

## Backup and restore

On **More → Help & status → Back up and restore**:
- **Back up now** saves a file in **Download / Wayfinder**.
- **Send a backup…** sends the same file to Drive, mail or another app.
- **Restore from a file…** shows what the file holds before anything changes.
- **Automatic backups**: **Off** (default), **Every day** or **Every week**. The first time, pick a folder. Wayfinder saves the same file as Back up now there, the next time the screen turns off. The last 5 are kept, and files you saved yourself are never touched. Wayfinder must be running. For a copy off the Thor, pick a folder your own sync app keeps (Wayfinder itself sends nothing).

A backup restores **everything** only on the Thor and the Wayfinder that made it. A full restore replaces your settings and restarts Wayfinder. After a reinstall, after clearing Wayfinder's data, or on another Thor, a backup only brings back your game controls (and your controllers' own). Combos and settings are not taken. Keep a fresh backup.

## Report a bug

Bug reports are welcome as **issues on GitHub**: <https://github.com/Thor-Wayfinder/thor-wayfinder/issues>. Ideas and questions go in [Discussions](https://github.com/Thor-Wayfinder/thor-wayfinder/discussions).

To help, please include:
1. Your **Wayfinder version** (at the bottom of **More → Help & status**).
2. What you did, what you expected, and what happened.
3. The app or game (and emulator) you were using.
4. What **More → Help & status** shows under Status, including the **Input layer** row.
5. For sleep or battery problems: **Battery → Sleep & standby → What it did → Copy report**, and paste it.
6. For a screen that goes black or won't come back, or an app Android closed: **More → Help & status → Screen log → Copy report**, and paste it (read it first: it can name an app, see [above](#the-bottom-screen-stays-black-but-touch-still-works)).

**Security problems:** please don't open a public issue. Use **Report a vulnerability** on the repository's **Security** tab (private).

## See also
- [Getting started](Getting-started)
- [Privacy & permissions](Privacy-and-permissions)
