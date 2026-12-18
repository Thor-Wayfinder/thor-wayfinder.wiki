# Screens, brightness & sound

This page covers two pages of Wayfinder:

- **Screens** (a card on the Hub): brightness, the bottom screen, app pairs, and screenshots and recordings. Under **More options**: colour, do not disturb while playing, stay awake, the frame-rate counter, screens back after a restart, where Wayfinder opens, what happens with a TV plugged in, and the navigation bar.
- **Sound** (**More → Sound**): volume per screen, the speaker fix and a headphones & Bluetooth EQ. Under **More options**: the volume boost and the volume buttons.

The [Quick panel](Quick-panel) has the most-used parts one press away. Press **Y** on any setting (or touch its **?**) to read what it does, every choice and its default.

## Brightness

**Screens → Brightness** has three sliders:
- **Both screens**: moves both screens together and **keeps the difference** between them.
- **Top screen** and **Bottom screen**: each one on its own.

**With the controller:** **Home + R2** = brighter, **Home + L2** = dimmer (default combos). Both screens change together and keep their difference. A small message shows the new levels.

**One screen only:** the actions **Top screen brighter**, **Top screen dimmer**, **Bottom screen brighter** and **Bottom screen dimmer** have no combo by default. Give them one in **Controller → Combos**, put them on the AYN button (tap, hold or double tap), or on a game button in [Game controls](Game-controls) (**Action**).

In the Quick panel you see the **Both** slider; the arrow next to it shows **Top** and **Bottom**. The panel remembers which ones you left open.

## Colour (saturation)

**Screens → More options → Colour**, from 50 % to 130 %. The Thor's screens are very vivid out of the box, and a little lower often looks more natural. **100 % = as shipped.** Wayfinder changes nothing until you move the slider.

The Thor keeps this colour level by itself, even after a restart or without Wayfinder. (On some Thors the system puts its own level back at a restart: Wayfinder then sets yours again soon after it starts.) To undo it, set it back to **100 %** here (see [What Wayfinder changes that outlasts it](Help-troubleshooting-and-FAQ#what-wayfinder-changes-that-outlasts-it-and-how-to-reset-it)).

## Turn the bottom screen off

"Off" covers the bottom screen with black, to save battery while the top keeps running. The app under it keeps running. **Touch the screen to turn it back on.**

| Way | Where | Default |
|---|---|---|
| **3 fingers** | **Screens → Off with 3 fingers**: **Never**, **Tap** or **Swipe down**. Tap with 3 fingers to turn it off, tap again to turn it on. Or swipe down with 3 fingers to turn it off, and swipe up or touch it to turn it on. | **Tap** |
| **When unused** | **Screens → Off when unused**: **Never**, **15 s**, **30 s**, **1 min** or **2 min** without a touch. | **Never** |
| **Quick panel** | The **Screen modes** widget: **Both screens on**, **Top screen only** or **Bottom screen only**. Or the **Bottom screen** shortcut. | |
| **Per app or game** | [Game controls](Game-controls) → **Game settings** → **Performance** → **Bottom screen**: **Usual**, **Keep on** or **Off**. Or **Keep for *game*** in the Quick panel. | Usual |
| **A combo or the AYN button** | The actions **Bottom screen off / on** and **Top screen off / on** have no combo by default. Give them one in **Controller → Combos**, or to the AYN button. | |

**How to turn the bottom screen off by holding the AYN button:** **Controller → Combos**, the AYN button's hold row, then **Bottom screen off / on**. Hold the AYN button again to turn it back on. See [The controller](The-controller#the-ayn-button-tap-hold-double-tap-and-combos).

"Top screen only" in the Quick panel turns the bottom screen off. "Bottom screen only" turns the **top** screen off the same way.

**Off when unused** counts from the last time you used that screen: your last touch, the moment it woke, or the moment an app came to it. It waits while the controller is on the bottom screen, while Wayfinder Keyboard or Keyboard & mouse is there, and while an app set to **Keep on** is on top, on the bottom screen, or covers the bottom screen with its own second screen. An app that starts showing its own screen on the bottom counts as use, and turns the bottom screen back on if it was off.

**The controller moves up:** if the controller was on the bottom screen when it went dark, it moves to the top screen (see [The controller](The-controller#which-screen-has-the-controller)).

**Double tap a black bottom screen** to turn it back on, whatever made it black (Wayfinder, AYN's own bottom screen off, or another app), and whatever **Wake with a double tap** is set to.

**Still black, or it keeps going black?** **More → Help & status → Bottom screen stays black → Turn it back on**, and the **Screen log** just below it, which shows what the screens did lately. See [The bottom screen stays black](Help-troubleshooting-and-FAQ#the-bottom-screen-stays-black-but-touch-still-works).

### Wake with a double tap

**Screens → Wake with a double tap** (off by default).

- **Off:** any touch turns a dark screen back on.
- **On:** tap **twice** to turn it back on. A thumb brushing the screen doesn't wake it, and "Tap twice to wake" shows for a moment. It works the same for the top screen and for Both screens dark.

### Both screens dark

The action **Both screens dark** turns both screens black while the game keeps running. Good for a long grind: black pixels are off on these screens. A double tap on either screen, or the same combo, brings both back. It has no combo by default: give it one in **Controller → Combos**. It needs **More combos** on in Features.

## Battery

The charging switches (stop at 80 %, direct power) and sleep are on the Hub's **Battery** page. See [Sleep & battery](Sleep-and-battery).

## Stay awake

**Screens → More options → Stay awake** (off by default): the screens don't turn off on their own. Good for maps, videos and guides. The power button still works. It keeps **both** screens on (they share one power state), so it uses more battery.

Also a **Stay awake** shortcut for the Quick panel, and an action you can give a combo.

## Refresh rate: 60 or 120 Hz

- The **Refresh rate** shortcut in the Quick panel switches between a fixed **60 Hz** (saves battery) and **120 Hz** (smoother).
- Per app or per game: [Game controls](Game-controls) → **Game settings** → **Performance**.

With two apps on the screens, the higher rate wins. Your own setting comes back when no app or game asks for one.

## Performance and fan

- Quick panel shortcuts: **Performance** (Standard, Medium, High) and **Fan** (Quiet, Smart, Sports, Custom). The Fan shortcut never turns the fan off. The **Fan curve** shortcut opens AYN's fan-curve editor (the Custom mode follows it). The **Performance** widget has all three.
- Per app or per game: [Game controls](Game-controls) → **Game settings** → **Performance**, or **Keep for *game*** in the Quick panel. A game can have the fan **Off** there.

Using ClusterTune, Pulse, or another app that limits the CPU (such as Thor Guard)? See [ClusterTune, Pulse and other apps](App-profiles#clustertune-pulse-and-other-apps). With ClusterTune 1.5 or later, the Quick panel's [ClusterTune tile](Quick-panel#the-clustertune-tile) switches its profiles.

## Frame-rate counter (FPS)

**Screens → More options → Show the frame rate** (off by default): the real frames per second each screen's app draws. "idle" means nothing was drawn in the last second.

When it's on, choose:
- **Screen**: Top screen, Bottom screen or Both.
- **Corner**: Top left, Top right, Bottom left, Bottom right, or **Anywhere**. With Anywhere, **Across** and **Down** move it in steps of 10 %.
- **Shows**: **Frame rate**, **Frame rate + battery**, or **Everything** (with the CPU and GPU temperatures).
- **Size**: Small, Normal or Large. **Compact** makes it a tight square.

The number is green when the game runs smoothly, amber when it slows, and red when it struggles.

Other ways:
- The **Frame rate** shortcut in the Quick panel: each press goes Frame rate, Frame rate + battery, Everything, then off.
- The action **Frame rate (FPS)** (no combo by default).
- Per app or per game: [Game controls](Game-controls) → **Game settings** → **Performance** → **Frame-rate counter** (Usual, Shown, Hidden).
- The Quick panel's **Frame rate** widget: now, the average and the lowest, and a graph.

The counter isn't shown over Wayfinder (Game controls included), the combo list or a home screen, and it rests while the screen is off. It needs the Thor's system service.

## Keep the navigation bar hidden

**Screens → More options → Keep the navigation bar hidden** (on by default).

This is for when Android's navigation bar is set to hidden (AYN's setting) but comes back anyway. Wayfinder then hides it again. It only looks at the **top** screen's bar, and stops trying if hiding it again doesn't help.

**The gesture bar** (the small white bar at the bottom, with gestures): turning this switch on asks first: **Hide both bars**, or **Only the navigation bar**. With both, the screens may flicker once, and swiping up still works. If you were never asked, turn the switch off and on.

**Off**: Wayfinder no longer hides either bar. **Turn it off before you uninstall Wayfinder**, or the gesture bar stays hidden (see [Help, troubleshooting & FAQ](Help-troubleshooting-and-FAQ#the-gesture-bar-stays-hidden-after-i-uninstalled-wayfinder)).

## Screenshots and screen recording

**Screenshot:** **Home + R1** (default), or the **Screenshot** shortcut in the Quick panel.

**Screens → Screenshots** sets what the combo captures: **Top screen** (default), **Bottom screen** or **Both (stacked)**. The shortcut asks each time and starts on that one. **Both** leaves out a screen that is off. Screenshots are saved in **Pictures / Screenshots**, where your gallery apps see them. Wayfinder's pop-ups and the Quick panel stay out of them.

**Screen recordings:** the **Screen record** shortcut, or the action **Record the screen** on a combo, the AYN button or a game button: press once to start, again to stop. It has no combo by default (see [The controller](The-controller#actions-with-no-combo-yet)). A recording takes the **top screen** only.

On the same card:
- **Screen recordings** picks their folder: **Movies / Wayfinder** (default) or **With my screenshots**.
- **Sound**: **Off** (default) records up to 3 minutes, with no sound; the message when a recording starts says so and where to add it. **Game sound** adds the sound of games and videos, with no time limit. Picking it the first time asks for Android's audio permission, and Android asks for your OK before every recording. Wayfinder never records the microphone, only the sound apps play. An app that refuses recording stays silent.

A recording with sound stops and saves when you stop it, the screen goes off, the game leaves both screens, or storage runs low.

> Screenshots and recordings capture everything shown, even what apps hide from screenshots (passwords, banking).

## The move animation

It moved to [Appearance](Appearance#animate-apps-moving-between-screens): **More → Appearance → Animate apps moving between screens**.

## Where Wayfinder opens

**Screens → More options → Where Wayfinder opens:**
- **Top, combos below** (default): Wayfinder opens on the top screen, and **Your combos** fills the bottom screen while it's open.
- **Top screen**: Wayfinder opens on the top screen, and the bottom screen keeps what it shows.
- **Bottom screen**: Wayfinder opens on the bottom screen, so the top stays free for your game.

Wayfinder moves at once. Game controls (**Home + X**) opens where Wayfinder is, unless **Controller → Where Game controls work → Open on the other screen** is on.

## Screens back after a restart

**Screens → More options → Screens back after a restart** (off by default). See [Two screens](Two-screens#screens-back-after-a-restart).

## On a TV or monitor

**Screens → More options → With a TV plugged in**: which of the Thor's own screens turn off while a TV or monitor is plugged in.
- **Both screens** (default): both turn off and you play on the TV.
- **Bottom screen**: the top screen stays on beside the TV.
- **Top screen**: its panel turns off, but the TV still shows it, and the bottom screen stays on for two-screen games.

On a handheld with one screen, the same card says what a plugged-in screen is: **Decided for me** (default), **A TV or monitor**, or **A second screen**.

Docked, the Quick panel opens on the screen the TV shows, and the speaker fix pauses while the sound goes to the TV. See [Docked and one screen](Two-screens#docked-and-one-screen).

## Sleep & standby

**Battery → Sleep & standby**: see [Sleep & battery](Sleep-and-battery).

## Do not disturb while playing

**Screens → More options → Do not disturb while playing** (off by default): while a game is on either screen or on a TV, notifications stay quiet (Do not disturb, priority only). It goes back off when no game is left. If you had it on already, Wayfinder leaves it alone and never turns it off.

## Sound

Open **More → Sound**. The page shows **Volume**, **Speaker sound fix** and **Headphones & Bluetooth EQ**. **Volume boost** and **Volume buttons change both screens** are under **More options**.

### Volume

The Thor has **two volumes**: one for apps on the top screen and one for apps on the bottom screen.

**Sound → Volume** has three sliders:
- **Both screens**: both together, keeping their difference.
- **Top screen** and **Bottom screen**: each one on its own. Wayfinder remembers the difference.

If the two differ, a line tells you whether the bottom screen's apps play quieter or louder, with a **Same on both** button to make them equal.

**Volume with the controller:** the actions **Louder** and **Quieter** (both screens, keeping their difference), and **Top screen louder / quieter** and **Bottom screen louder / quieter** (one screen). They have no combo by default: give them one in **Controller → Combos**, or put them on the AYN button or a game button, like the brightness actions above. A small message shows the new volume.

### Speaker sound fix

**Sound → Speaker sound fix** (off by default): the community's Thor speaker tuning, built in. Its EQ (by **Joey, Retro Handhelds**), +15 dB with a limiter so it doesn't crackle, and a stereo widener. Clearer, louder, wider.

- It's **only for the speakers**, never applied to headphones. It pauses by itself while headphones, USB audio, Bluetooth or HDMI play.
- When it's on, you get an **Equalizer** switch (turn it off to hear the difference) and a **Stereo width** slider (Off, up to 3.0; 2.0 by default).
- If you have an equalizer app (JamesDSP) installed, turning the fix on pauses it. Switch it back on yourself if you go back to it.

Quick panel shortcuts: **Speaker sound fix** (on or off), **Speaker EQ** (the equalizer on or off) and **Volume boost**. The **Sound** widget has all three.

### Headphones & Bluetooth EQ

**Sound → Headphones & Bluetooth EQ**: its own sound for each output: **Wired** (headphones in the jack), **USB** (USB headsets and DACs) and **Bluetooth**. Each one is **Off** until you choose.

1. Pick the output to edit at the top: **Wired**, **USB** or **Bluetooth**. The one playing now has a **♪**.
2. Pick a sound: **Off**, **More bass**, **Warm**, **Clear voices**, **V-shape** or **Custom**.
3. Or shape the curve yourself (below), or import one (further below).

**The curve:** ten points, from bass on the left (31 Hz) to treble on the right (16 kHz), each from −12 dB to +12 dB. A preset shows its own curve. Change a point and it becomes your **Custom** sound, starting from the curve you had.
- **Touch:** drag a point up for more, down for less.
- **Controller:** go to the curve and press **A** to edit. Left and right on the D-pad pick a point, up and down move it. **A** or **B** = done.

### Import an EQ from a file

**Import…**, under the curve, reads an EQ from a file into the output you're editing. It opens Android's file picker in **Download**. It reads:
- an **AutoEQ** or **Equalizer APO** text file: **GraphicEQ** or **ParametricEQ** (the format is read from the file, not its name);
- a **JamesDSP** preset file (only its EQ: its other effects aren't carried, and the card names them).

The file becomes that output's **Custom** and plays at once. The curve shows it as it plays, in 40 steps, with the file's name under it. Moving a point carries on from it, as a ten-point Custom.

Good to know:
- In an Equalizer APO file with parts for each channel or device, what applies to all is used, plus the first part. The card says when other parts were left out.
- Points beyond what the EQ can play are limited, and the card says so.
- A JamesDSP **backup** (a `.tar.gz` file) isn't a preset: the card says so. In JamesDSP, save a preset and pick that file.
- A file Wayfinder can't read changes nothing and says why. Nothing is downloaded, and the file stays where it is.

**Good to know about the EQ**
- It follows what you plug in: with several outputs connected, the one connected last plays (that's where Android sends the sound).
- The **volume boost** works with it too.
- It never plays on the speakers or on HDMI. The speaker fix stays speakers-only, so the two never stack.

### More options: volume boost and the volume buttons

**Volume boost**: louder than the maximum, with a limiter (no crackle), on the speakers, headphones and Bluetooth. With the speaker fix playing, the boost is added to the fix; with a headphones EQ, to that EQ.

Choices: **Off** (default), **+3 dB**, **+6 dB**, **+9 dB**, **+12 dB**. With headphones, start low: it goes past their usual maximum.

There's also a **Volume boost** shortcut for the Quick panel (+6 dB, +12 dB, then off).

**Volume buttons change both screens** (on by default): the Thor's volume buttons turn both screens up and down together, keeping their difference. Off: the buttons only change the top screen (the Thor's own behaviour).

## Needs the Thor's system service

Brightness, colour, the bottom screen's volume, performance, fan, refresh rate, the battery switches, the 3-finger gesture, **Off when unused**, the frame-rate counter and screen recording use the Thor's own system service. If they do nothing, see [Help, troubleshooting & FAQ](Help-troubleshooting-and-FAQ#system-access).

## See also
- [Quick panel](Quick-panel)
- [Sleep & battery](Sleep-and-battery)
- [Two screens](Two-screens): docked and one screen.
- [The Games page](App-profiles)
