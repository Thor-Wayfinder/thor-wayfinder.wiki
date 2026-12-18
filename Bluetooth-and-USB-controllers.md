# Bluetooth and USB controllers

Wayfinder reads Bluetooth and USB controllers itself (new in 1.5). Each one gets the Thor's buttons (Home, Back, the AYN button), its own page and its own Game controls. The Thor's own controller is on [The controller](The-controller).

## Plug in a controller

Pair the controller in Android's Bluetooth settings, or plug it in by USB. That's all. Wayfinder reads it itself and gives games **one complete controller** for it: every button and stick, even the ones AYN's system loses (a Joy-Con's stick, a D-pad, the triggers, Start / Select). AYN's incomplete copy is taken away.

Bluetooth controllers, USB controllers and controllers on a USB receiver (an 8BitDo 2.4 GHz dongle, for one) all work this way.

When it connects, a message says "*name* ready · player *N*" and shows the combo that opens its Game controls.

**Coming from 1.4.1?** If you play with a Bluetooth or USB controller in an emulator (Eden, Dolphin…), map it again in the emulator, once. Games now see it as Wayfinder's controller, named "*its name* (Wayfinder)".

This is on by default: **Controller → Settings for every controller → Wayfinder handles controllers**. When it's off, AYN's system reads controllers again, as in 1.4.1 (some buttons get lost).

| Controller | What to know |
|---|---|
| **PlayStation** (DualSense, DualShock 4) | ✕ confirms. The touchpad click is its Back, and the DualSense's Mute is its AYN button. The touchpad can move the pointer (see below). Rumble. |
| **Xbox** (over Bluetooth) | A confirms. An Xbox Series pad's Share is its Back. LT / RT press L2 / R2, so Home + LT / RT and trigger changes work on them. Rumble. |
| **Switch Pro** | A on the right confirms. Capture is its Back. Aim with motion. Rumble. |
| **Joy-Cons** | One alone, one held sideways, or a left + right pair as one controller (below). A pair's Capture is its Back. A single left Joy-Con held upright uses Capture as its Home. Aim with motion. |
| **8BitDo** | In Switch mode, Wayfinder knows its layout (it reads it like a Switch Pro Controller). In DInput mode it gets its printed button order. In another mode it guesses the buttons. If one is wrong, use Set up its buttons. |
| **Other gamepads** | Read from what the controller reports. If a button or stick is read wrong, use Set up its buttons. |

**Every controller gets the Thor's buttons.** Its own Home button works as the Thor's Home: hold it for your combos (PS on a PlayStation controller, the Xbox button on an Xbox one). A tap opens the [Quick panel](Quick-panel#open-and-close-it), and a second tap goes home; with **Home opens the panel** off (Wayfinder → **Quick panel**), a tap goes home. A controller with a Home button but no spare button uses **Home + Select** for Back and **Home + Start** for the AYN button. On a controller without a Home button, hold **Select + Start** for your combos. You can change them on its page with **Home, Back and AYN buttons**: press the row, then press the button you want for each one. The three can trade buttons. For example, put Back on an Xbox controller's Xbox button and Home moves to Share.

**Joy-Cons:** to make a left and a right Joy-Con one controller, hold L on the left one and R on the right one together for a second, or turn on **Combine Joy-Cons** (Settings for every controller → More options). A single Joy-Con can be held sideways as a small controller of its own: hold SL + SR for a moment, or turn on **Held sideways** on its page.

## A controller's page

**Controller** lists The Thor first, then each connected controller, then Settings for every controller. Each row shows the controller as it looks, its player number and its battery. Each controller has its own page:

- **Face buttons**: Automatic (its maker's layout: PlayStation and Xbox controllers confirm with their bottom button, Nintendo ones with A on the right, in games too), Like the Thor, Nintendo, Xbox or PlayStation. Each choice is a picture of the four buttons, with the one that confirms ringed. Docked, a choice of Nintendo, Xbox or PlayStation stays that controller's own, in Wayfinder, Android and games: a DualSense set to PlayStation confirms with ✕ (the card says "Docked now: ✕ confirms."). Undocked, while it plays as the Thor's controller (its switch below), the choice is greyed and the Thor's face buttons apply.
- **Sticks and deadzone**: **Test it** tests that controller, and **Re-centre its sticks** is right under it. The deadzone it suggests is that controller's own.
- **In games**: **Its buttons in games** can be Like the Thor's (each game's Game controls work on it too), Its own (the same in every game, set in Game controls) or Plain (each button is itself).
- **Home and combos**: **What PS does** (or the Xbox button, or Home): **Home** (a tap opens the Quick panel or goes home, hold it for your combos), **Game + combos** (a tap goes to the game, hold it for your combos) or **Game only**. Then **Home, Back and AYN buttons**, drawn on the controller, and **Touchpad moves the pointer** on a PlayStation controller.
- **Motion** (Nintendo controllers): **Aim with motion** (turn and tilt the controller to move a stick), with **Speed**, **Invert** and **Turning it aims**.
- **When it's read wrong**: **Set up its buttons** (a wizard: press each button it asks for) and **Back to automatic buttons**.
- **What games see**: who is player 1, 2 and 3 in games, **Plays as the Thor's controller** (below), its name and player number in games, and **Find it** (it rumbles for a moment).

**The Thor's page** has its face buttons, **Test it** and what games see. Under its **More options**: **Names as printed**, **Its name in games** and **Home needs two presses**. Your combos are on **Controller → Combos**.

A controller that's away keeps its place in games for 30 minutes by default. Turn it back on, or reconnect it by Bluetooth or USB, and emulators find it where it was. You can change this: see [Keep a player's place](#keep-a-players-place) below.

**Player order** (Settings for every controller): move the Thor and each controller Up or Down, player 1 first. A change is made at once when no game is running, otherwise when the next game starts. **Apply now** does it at once (the game may lose its controllers). One app or one game can have its own order: its Game controls → **Game settings → Player 1**.

**On a TV or monitor** (on by default): when the Thor is docked to a screen, the controller you connect plays as the Thor's controller, as player 1. The Thor's own buttons are off until you unplug the screen.

## Keep a player's place

In **Settings for every controller**, right under Player order. It decides what happens to a controller's player place when the controller goes off: turned off, out of battery or out of range.

- **30 minutes** (the default): its place is kept for 30 minutes. If it comes back in time, the players after it keep their numbers and emulators find it where it was.
- **Until the game closes**: its place is kept while the game you were playing when it left is still running, even in the background, for 12 hours at most. If no game was running, the place goes at once.
- **Don't keep it**: its place goes at once. When it comes back, it gets a new place, like a controller you connect later.

While it's away, its row says so, for example "away: its place is kept 30 minutes". **Forget it**, on its page while it's away, lets the place go right away, whatever you picked. Press **Y** on the card (or touch its **?**) to read the same explanation in the app.

## "Plays as the Thor's controller"

On a controller's page, under What games see. Off by default: the controller is its own player.

When it's on, it drives the Thor's controller and games see only the Thor's. A game's rumble also rumbles it, at one medium strength (the Thor rumbles too). An emulator set up for the Thor (Eden's player 1, for example) plays with it without setting it up again, and **the Thor's own buttons keep working alongside**: a button held on either stays held, and a stick follows the last hand to move it. It uses the Thor's Game controls and face buttons. It needs Game controls on in that app. With two controllers switched on, the first one connected plays as the Thor's.

## "New controllers play as Thor's"

In **Settings for every controller → More options**. Off by default. When it's on, a controller you connect **for the first time** starts with Plays as the Thor's controller on, so an emulator set up once for the Thor (Dolphin, Eden) doesn't need setting up again. A controller connected before keeps its own switch, on its page.

## The touchpad pointer

On a PlayStation controller's page: **Touchpad moves the pointer**, on by default. A finger moves Android's pointer, a light tap clicks, two fingers scroll. Pressing the touchpad is still its Back. Turn the switch off if you don't want a pointer.

## Game controls for every controller

In a game, press **Home + X on the controller you're holding** (PS + △ on a PlayStation controller). Game controls opens on that controller's tab, with its own drawing and its own button names.

- At first a controller plays the Thor's Game controls for that game. The first change on its tab makes its own controls for that game. The Thor's stay as they are.
- **Which controls ›**, beside the line under the tabs, picks what it plays: the Thor's controls, its own just for this game (or the app), its own for every game, or plain buttons. **Remove** asks twice, and **Bring back** (Game settings → These controls) undoes it.
- For its own controls in every game: on its page, set **Its buttons in games → Its own**, then **Edit its own controls**.

A **Games** tile opens the game's page, with Game controls first and its settings below (Home + X opens the same page). **Controller → Where Game controls work → Open on the other screen** (off by default) opens Game controls on the screen the game isn't on, so Eden and GameNative keep running.

## Turning a controller's controls off

Hold a controller's own **Home + Back for 5 seconds** (it needs a Back button of its own; Home + Select standing in for Back doesn't count). Its Wayfinder controls turn off and it plays its plain buttons. **Turn its controls back on** is on its page. Holding the Thor's own Home + Back for 5 seconds still turns Game controls off, as before.

## Mouse mode on any controller

Hold **both stick clicks (L3 + R3) for 2 seconds** on any controller to turn on Mouse mode: a pointer that every connected controller moves. The left stick moves it, the right stick scrolls, the right trigger clicks and the left trigger right clicks. A quick press of both still goes to the game. See [Mouse mode](Keyboard-and-mouse#mouse-mode-a-pointer-any-controller-moves).

## Good to know

- **An Xbox controller on a USB cable** isn't read by Wayfinder, because it doesn't send the reports Wayfinder reads. AYN's system reads it, with fewer buttons. Connect it by Bluetooth to get everything on this page.
- **Aim with motion** works on Nintendo controllers only (Joy-Cons, Switch Pro).
- **Plays as the Thor's controller** needs Game controls on in that app.
- **New controllers play as Thor's** only acts the first time a controller connects. A controller connected before keeps its own switch on its page.
- Two identical controllers without a serial number share one page and one set of settings.
- Emulators list every controller Android knows, hidden ones too. If Eden shows a controller twice, pick the one named "… (Wayfinder)".
- A new player order waits for the game's next start (or **Apply now**). An update installed while a game runs can number the controllers differently until that game's next start.
- A stick that rests away from its centre for about 1.5 seconds after the controller connects takes that place as its centre by itself (#155). If a stick still pulls to one side, use **Re-centre its sticks** on its page.
- A Home button known only by a number is named by the controller's own Home name, or Home.
- Over RetroArch, the touchpad pointer doesn't show, because RetroArch takes the pointer for itself.
- Docked with **On a TV or monitor** on, the Thor's own buttons are off until you unplug the screen.
- When Android closes Wayfinder to free memory (often while a game loads), your controllers keep working until it is back, up to 20 seconds. See [Help](Help-troubleshooting-and-FAQ#wayfinder-or-my-home-app-closes-when-a-game-loads).
- If controllers misbehave, turn off **Controller → Settings for every controller → Wayfinder handles controllers**. AYN's system then reads them again, as in 1.4.1.

## See also
- [The controller](The-controller): the Thor's own controller, combos and the AYN button.
- [Game controls](Game-controls): a game's own buttons, on every controller.
- [Two screens](Two-screens#docked-and-one-screen): docked and one screen.
- [Help, troubleshooting & FAQ](Help-troubleshooting-and-FAQ)
