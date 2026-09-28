# Two screens

Wayfinder's first job: make the Thor's two screens easy. Move apps, swap them, open two apps at once, and go home on the right screen.

All the combos below are the **defaults**. You can change every one of them (see [The controller](The-controller)).

## Move or swap apps

**Hold Back** (about 1 second) — the action is called **Move / swap apps**.

- If only one screen has an app, that app **moves** to the other screen. The screen it left goes back to its home screen.
- If both screens have an app, the two apps **swap** places.
- The app keeps running and keeps its place. It is not restarted.

You can also use the **Move / swap apps** tile in the [Quick panel](Quick-panel).

**The glass slide:** when an app moves, a short glass animation plays. You can turn it off in **Screens & power → Animate apps moving between screens** (on by default).

**Good to know**
- Most apps move fine. A few heavy or unusual apps may restart or refuse to move.
- Wayfinder never moves itself. Pressing the combo while the Hub is open does nothing useful — go back to your game first.
- Only one move runs at a time. Extra presses during a move are ignored.
- Some apps (for example dual-screen games or some frontends) draw their **own second screen** on the other screen. Wayfinder can't put an app under it, so it tells you: "…shows *app*'s second screen — an app can't go under it. Turn it off in *app* to swap."

## "Opens on": each app on its own screen

You can choose the screen an app always opens on.

**How to make an app always open on the bottom screen**
1. Open Wayfinder → **App profiles**.
2. Pick the app.
3. Under **Opens on**, choose **Bottom** (or **Top**). The default is **Any screen**.

When that app opens on the other screen, Wayfinder moves it to its screen. If you move it yourself while it's open, it stays where you put it. The next time you open it (after leaving it), it goes back to its **Opens on** screen.

## App pairs: two apps, one press

An app pair opens two apps at once, each on its own screen (for example a game on top and a guide or chat below).

**How to make a pair from a list**
1. Open Wayfinder → **Quick panel** → **App pairs**.
2. Press **New pair**.
3. Pick an app in the **▲ Top screen** list and one in the **▼ Bottom screen** list. (You can pick "Leave that screen as is" for one side.)
4. Press **Save pair**.

**How to save what's on the screens right now**
1. Open the two apps, one on each screen.
2. Press the **AYN button** to open the [Quick panel](Quick-panel).
3. Press the **App pairs** tile, then **+ Save what's on the screens now**.

**How to open a pair**
- From any app: **AYN button** → **App pairs** tile → pick the pair. (If the tile isn't there, add it with **Arrange** — see [Quick panel](Quick-panel).)
- From the **App pairs** page: press the pair.
- With a combo: see "Open with a combo" in [The controller](The-controller).

Apps that are already running are moved; the others are started on their screen.

On the **App pairs** page, each pair has **Swap** (changes which app goes on top) and **Delete** (press it twice to confirm).

### Put my screens back after a restart

On the **App pairs** page: **Put my screens back after a restart** — "After the Thor restarts, reopen the apps that were on each screen". It's **off** by default.

## Recent apps, with the controller

**Double-tap Back** — opens Android's recent apps. Wayfinder lets you drive it with the controller:

| Button | What it does |
|---|---|
| D-pad left / right, or L1 / R1 | Browse the apps |
| A | Open the app in the middle |
| Y (or X) | Close that app |
| Select | Close all ("Clear all") |
| Start | Go to the home screen |
| B (or Back) | Go back to the app you came from |

For a few seconds, a hint shows these buttons. You can change it in **Controller → Recent apps — the controller hint**:
- **Full** (default), **Compact** (a slim line of symbols) or **Off**.
- Where: **Top**, **Top left**, **Top right**, **Bottom left** or **Bottom right**.

The **Recent apps** tile in the Quick panel does the same.

## Close background apps

**Triple-tap Back** — **Close background apps**: closes the apps you're not using and keeps the ones on the two screens.

You can also use:
- the **Close background** tile in the Quick panel,
- the **Close background apps** button on "Your controls" (the bottom screen while the Hub is open on top).

## Close this app

**Close this app** closes the app on the screen that has the controller, and goes home on that screen — without Android's multitask view. It never closes Wayfinder or the home screen app.

It has **no combo by default**. To use it:
- give it a combo in **Controller → Combos**, or
- give it to the AYN button (tap or hold), or
- put it on a game button in [Game controls](Game-controls) (**Actions** tab).

## Home goes home on the right screen

Press **Home** alone: you go to the home screen **on the screen that has the controller** — top or bottom. (Android on its own only sends the top screen home.)

On the bottom screen, Wayfinder goes back to the launcher it last saw there. If it hasn't seen one yet, it tries Android's second-screen home; if there is none, it says "No home screen found for this screen — open your launcher there once".

## If Recent apps doesn't open

If double-tapping Back does nothing, Android may think the Thor's first setup isn't finished (a system reset can cause this). Wayfinder then shows a button **Recent apps can't open** on the Hub and in Help & status. Press it to fix it in one press.

## See also
- [The controller](The-controller) — change these combos.
- [Screens, brightness & sound](Screens-brightness-and-sound) — turn the bottom screen off.
- [App profiles](App-profiles) — per-app settings.
