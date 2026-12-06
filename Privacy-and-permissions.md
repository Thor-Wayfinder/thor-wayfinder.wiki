# Privacy & permissions

## In short

- **Nothing is collected or sent.**
- The only internet use is the optional **Guide** page (a small browser: a DuckDuckGo search for your game, or a page you pinned, when you open it or automatically for apps where you turned the Guide on; you can clear what guide sites saved in **More → Help & status → Guide & notes data**), the **Ko-fi** support link, and a **once-a-day update check**: Wayfinder asks GitHub for the latest version number (turn it off in **More → Help & status → Check for updates**).
- **Swipe typing** reads word lists that are inside the app, and learns nothing from what you type.
- Wayfinder needs more access than most apps. Below is what, and why.

## What Wayfinder uses, and why

| Access | Why |
|---|---|
| **Accessibility service** | Sees which app is on each screen, and reads the controller's buttons for combos. It takes a screenshot or a tap only when you ask for one (a screenshot, Recents' "Clear all", handing the controller to a screen). |
| **The Thor's system service** | The one AYN's "Run script as root" uses. It moves apps, sets brightness and sleep, and runs Game controls (each game's own buttons). |
| **Wayfinder Keyboard** (optional) | Types into text fields. Nothing you type is stored or sent. While it's your keyboard, it also keeps your last 5 copied texts for the clipboard key and the deck's Clipboard button, in memory only (see [The clipboard](#the-clipboard)). |
| **Game detection** | Finds which game is running: the game file an emulator has open, and the game lists of Cocoon, RetroArch and GameNative. |
| **ClusterTune** (optional) | Only once you press the Quick panel's ClusterTune tile: Wayfinder reads ClusterTune's profiles and applies the one you pick, on the Thor. ClusterTune asks you first. |

Root and Shizuku are **not needed**. If you already have them, Wayfinder may use them as a backup: your root manager may ask once, and Shizuku asks for its permission. Saying no is fine to both.

## Android permissions

Wayfinder's app also asks Android for these:

| Permission | Used for |
|---|---|
| See installed apps | Listing your apps (the Games page, app pairs, "Open an app" combos) and opening them. |
| Ignore battery optimisation | So Android doesn't stop Wayfinder in the background. |
| Notifications | The silent notification that keeps it running. |
| Close background apps | A backup way to close apps. |
| Vibration | Short vibrations on actions. |
| Internet | The Guide page, and the once-a-day update check. |
| Wi-Fi and network state | Sleep actions. |
| Keep awake / exact alarms | "Stay awake", and waiting the right time before sleep actions. |
| Audio settings | The speaker sound fix, the headphones & Bluetooth EQ and the volume boost. |
| Record audio | Only to record the game's sound with a screen recording, when you choose **Game sound**. The microphone is never recorded. |
| Run at start-up | About a minute after the Thor starts, a check that Wayfinder's service is running: Android sometimes stops it while the Thor starts (see [Help](Help-troubleshooting-and-FAQ#wayfinder-is-off-after-a-restart)). |

## Your files

- **Screenshots** are saved in **Pictures / Screenshots**; **screen recordings** in **Movies / Wayfinder**, or with your screenshots (**Screens → Screenshots**). They capture everything shown, including what apps hide from screenshots (passwords, banking).
- **Backups** and **shared controls** are saved in **Download / Wayfinder**, only when you ask.
- **Automatic backups** (off by default) go only to the folder you pick. Android lets Wayfinder write there until you pick another folder. Wayfinder has no code that sends them anywhere: a cloud copy only happens if that folder belongs to your own sync app.
- **An imported EQ** is read from the file you pick. Nothing is downloaded, and the file stays where it is.
- A backup made on your Thor can only be fully restored by the same installation of Wayfinder (it's signed with a key that stays on the device). Any other backup file only gives back game controls.
- **Shared controls** files carry only game controls (never Wayfinder's combos, actions or system keys), and macros arrive switched off.

## Passwords

In a password field, the Wayfinder Keyboard hides the text preview with dots, and the keyboard on the other screen is kept out of screenshots and recordings.

## The clipboard

The clipboard list (the [clipboard key](Keyboard-and-mouse#the-clipboard-key) and the deck's [Clipboard button](Keyboard-and-mouse#the-clipboard-button)) holds your last 5 copied texts:
- It exists only while **Wayfinder Keyboard is your keyboard**: Android lets only the keyboard in use read the clipboard.
- It stays **in memory only**: never saved to a file, never in a backup, never sent anywhere.
- It keeps **only text**. Text that an app marks as sensitive (for example a password copied from a password manager) is **skipped**.
- It's **forgotten** after an hour, when Android clears its clipboard, or as soon as you choose another keyboard.
- When the deck's Clipboard button pastes a text, Wayfinder briefly puts it on the clipboard, then puts back what you had copied (if anything).

## Security

Wayfinder's code went through dedicated security review passes before release. What was checked and what was fixed is described in [SECURITY.md](https://github.com/Thor-Wayfinder/thor-wayfinder/blob/main/SECURITY.md).

The source code is published so anyone can audit it.

To report a security problem, please don't open a public issue: use **Report a vulnerability** on the repository's **Security** tab.

## See also
- [Getting started](Getting-started)
- [Guide & notes](Guide-and-notes)
