# Star Citizen Anti AFK

A tiny, portable anti-idle utility for Windows 10/11. When you walk away from your keyboard, it waits for a
time you choose, optionally brings **StarCitizen.exe** to the front, and then sends a keypress or a mouse
wiggle at an interval you choose. The moment you touch your keyboard or mouse again, it stands down and goes
back to waiting.

Made by **C0P3Y** | **Icarus Interstellar Inc.**

## Download

1. Go to the [Releases page](../../releases/latest) and download **StarCitizenAntiAFK.exe**.
2. Put it in any folder you like (Desktop or Documents is fine) and double-click it. No install needed.
3. If Windows SmartScreen warns about an unknown publisher, click "More info", then "Run anyway".
   This appears because the app isn't code-signed.

You don't need the other files in this repo unless you want to build the app from source.

## Features

- Single small `.exe` (~60 KB). No installer, no runtime to install (uses the .NET Framework built into Windows).
- No registry entries. Settings are stored in `StarCitizenAntiAFK.ini` next to the exe
  (or `%LOCALAPPDATA%\StarCitizenAntiAFK\` if that folder is read-only). Delete the exe and the ini to uninstall.
- Configurable idle time (minutes and seconds) before AFK input begins.
- Configurable interval between AFK inputs.
- Input type switch: **Keyboard** (any key you pick) or **Mouse wiggle** (centers the cursor, moves 10 px right, then back).
- Global start/stop hotkey (default `Ctrl + Shift + F9`) that works while a game has focus.
- **Enable Star Citizen specific features** toggle: before each AFK input the app makes `StarCitizen.exe` the active
  window, so inputs land in the game even if you alt-tabbed away. If `StarCitizen.exe` isn't running, or is
  running but can't be focused, that round of input is skipped entirely — nothing is sent to whatever window
  happens to be active (your browser, Discord, etc.). Turn the toggle off to use the app as a plain anti-AFK
  for any other window or game.
  With this toggle on, only keyboard and mouse input that goes to Star Citizen counts as activity. If you tab away
  to a browser or video and keep using your mouse, the idle timer keeps running; when it runs out, the app brings
  the game forward and sends its input so the game session stays alive. Turn the toggle off and any physical
  keyboard or mouse activity counts, as before.
- **Auto-accept invites** (off by default): two separate switches, **Auto-accept mission invites** and
  **Auto-accept party invites**. While the app is started, it reads the top-centre of the Star Citizen screen
  with the OCR engine built into Windows 10/11 and presses `[` when it sees a "Contract Shared" or
  "Party Invite Received" prompt for an option you turned on. This works whether or not you are AFK.
  The window lists the last 5 contracts it accepted, newest first, by the name shown after the colon in the prompt.
- **Auto-hide chat** (off by default): the chat window pops up after you die or log in. With this switched on, the
  app notices chat lines on the left of the screen and presses `F12` once to hide them.
- **Cargo full alarm** (off by default): for mining and salvage ships. While the app is started, it watches the
  `CARGO 8.97 / 32.00 SCU` readout (mining) or `DEPOT 0.0 / 240.0 SCU` readout (salvage) on the game screen. When the
  hold or buffer is full, a red light in the window blinks and a loud siren plays followed by a voice saying
  "Cargo full".
- Runs in the background with a tray icon (grey = stopped, amber = waiting, green = AFK input active).
- Dark, modern UI with high-DPI support.

## Usage

1. Run `StarCitizenAntiAFK.exe`.
2. Set the idle time, interval, input type and (optionally) the key to press.
3. Press **Start** or your hotkey. The app now runs on its own.
4. Walk away. After the idle time it starts sending input; touch your keyboard or mouse and it goes back to waiting.

Pick an AFK key that is harmless in your game (the default is `Space`, which usually jumps).

If you pick **F1**, **F2** or **F11** (in Star Citizen: mobiGlas, map and social list), the app taps the key twice, about 1.5
seconds apart, so the screen it opens is closed again right away and the invite prompts stay visible to the scanner.

### Auto-accept invites

Turn on **Auto-accept mission invites** and/or **Auto-accept party invites**, then press **Start**. The status
text under the switches shows what the scanner is doing and the last invite it accepted.

- The screen can only be read while Star Citizen is visible. In true fullscreen, Windows may return a black
  image, and the scanner will say so; use **Borderless** or **Windowed** mode in that case.
- The `[` key goes to the game, so Star Citizen has to be the active window. If it isn't, the app brings it to
  the front, but only when **Enable Star Citizen specific features** is on. With that switch off it won't press anything
  while another window is active.
- Keys the app sends itself, including accept presses, are ignored by the idle timer. Only your own keyboard
  and mouse activity resets the "go AFK after" countdown. Each prompt gets one accept press.
- Under the status line the app keeps a list of the last 5 accepted contracts. The name is the text after the first
  colon of the "Contract Shared: ..." line, e.g. `RSI Disc. Month: Procure Refined`. The list is not saved
  between runs. If the name can't be read, the contract is still accepted but isn't added to the list.
- Needs an OCR language installed in Windows (English comes with most installs). If it is missing, the status
  line says so; add English under Settings > Time & language > Language & region and restart the app.
- Reading and OCR run about once a second on a background thread, a small but nonzero amount of CPU.

### Auto-hide chat

Turn on **Auto-hide chat (F12)**, then press **Start**. The small text next to the switch shows what it's doing
(`watching`, `hid chat x3`, ...).

- It reads the left-middle of the game window (the same Windows OCR as the other scanners) and looks for chat
  lines: a channel tag in brackets, a name and a colon, like `[GLOBAL] Name:`. Seeing that on two scans in a row, it presses
  the chat key once, then waits until the chat has been gone for two scans before it will press again.
- F12 *toggles* the chat, so a key press at the wrong time would show the chat instead of hiding it. That's why it
  only presses while Star Citizen is the active window and never pulls the game to the front just for this
  (it says `game not active` instead). If the chat is still there after two presses it stops trying for that
  appearance (`chat won't hide`); check that F12 is your chat key.
- Messages that arrive while you're in another window can't be hidden until Star Citizen is active again.
- Turn it off if you want to chat: it will hide the chat whenever it sees it.

### Cargo full alarm

Turn on **Cargo full alarm**, then press **Start**. The text under the switch shows what the app reads, for example
`Cargo 8.97 / 32.00 SCU (28%)`. While it says `Looking for a CARGO / DEPOT readout...` it can't see a readout on the screen.

- When the reading reaches 99% of capacity on two scans in a row, the light blinks red and the app plays a siren and
  says "Cargo full". It repeats every 10 seconds, six times, then keeps blinking.
- A 100 x 100 red box flashes at the top middle of the game screen at the same time (it is placed over the game
  window, and it never takes focus from the game). Click the red box or the red light to silence the siren and hide
  the box. It re-arms by itself once the cargo is emptied (two readings below full). The box is shown over a
  Borderless or Windowed game; it can't be drawn over true exclusive fullscreen.
- The line under the status shows the **last valid reading** and how long ago it was taken, for example
  `Last read: 8.97 / 32.00 SCU  (28%)  -  12 s ago`. If that age keeps growing, the scanner isn't seeing the readout.
- The **Test** button sets off the whole alarm (light, red box, siren and voice) for a few seconds, with no cargo
  reading needed, so you can check your sound and the box position. Click the red light or box to end it early.
- It reads the numbers, not the progress bar, so it doesn't matter where your ship puts the bar. The asteroid
  composition readout has no "used / capacity" numbers and is ignored.
- The readout has to be visible on screen. Star Citizen should be in Borderless or Windowed mode, and nothing
  should cover the readout. If your ship's HUD hides the readout in some views, an alarm that has already gone
  off stays on until you silence it or the cargo is emptied.
- Once the readout has been found, the app reads only a small area around it, magnified, and follows it as it
  moves (head bob, ship movement, head tracking). If it loses the readout for a few scans in a row, for example after
  you change ships, it searches the lower 60% of the screen again by itself, so no reset is needed.
- A ship's capacity doesn't change, so a reading with a different capacity is treated as a misread.
- The full-screen search runs every 3 seconds, the small-area scan about every 1.5 seconds, on a background thread.
- The sound plays through your default audio device at the volume Windows is set to. The voice uses the speech
  voice that comes with Windows; if it isn't available you still get the siren.

## Build from source

You only need Windows. The C# compiler that ships with the .NET Framework is enough:

```
build.bat
```

This produces `StarCitizenAntiAFK.exe` in the repo root. Equivalent manual command:

```
%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe /target:winexe /optimize+ /out:StarCitizenAntiAFK.exe ^
  /win32manifest:src\app.manifest /win32icon:src\app.ico ^
  /reference:System.Windows.Forms.dll /reference:System.Drawing.dll src\StarCitizenAntiAFK.cs
```

The source is written in C# 5 style on purpose so this built-in compiler can build it. Visual Studio, the .NET SDK
(targeting `net48`) or Mono's `mcs` also work.

## How it works

- **Idle detection:** registers for Windows Raw Input (keyboard and mouse only) and checks it every 250 ms. Only
  events from a physical keyboard or mouse count, so joysticks, throttles, macro tools and the app's own
  injected keys never reset the idle timer. No global keyboard/mouse hooks are installed. If Raw Input can't
  be registered, it falls back to `GetLastInputInfo` and ignores the app's own input by fingerprinting its timestamp.
- **Sending input:** `SendInput` with hardware scan codes for keys, and a relative mouse move for the wiggle.
- **Focusing the game:** finds the `StarCitizen` process's main window and uses the standard
  `AttachThreadInput` + `SetForegroundWindow` approach, with `SwitchToThisWindow` as a fallback. With the
  "Enable Star Citizen specific features" toggle on, an input round is sent only when the game was actually focused;
  if it isn't running, or is running but can't be focused, that round is skipped and retried a few seconds
  later — nothing is ever typed into whatever window happens to be active.
- **Hotkey:** `RegisterHotKey`; the app reports if another program already owns the combination.
- **Invite scanner:** a background thread copies the strip from 28% to 72% of the game window's width and the
  top 22% of its height, turns the bright HUD text into black-on-white, and runs it through
  `Windows.Media.Ocr`. That API is called through reflection, so the app needs no extra files, no Windows SDK
  and no references beyond the .NET Framework. A fuzzy text match (a couple of misread letters are tolerated)
  decides whether a mission or party prompt is showing. Nothing reads the game's memory or files; it only
  looks at pixels on screen.

- **Auto-hide chat:** another background thread reads the left-middle of the game window and counts lines that look
  like `[TAG] Name:`; the key press is the same kind of injected press the auto-accept uses, so it never counts as
  your own activity for the idle timer.
- **Cargo alarm:** a second background thread copies the lower 60% of the game window, runs it through Windows
  OCR (its own OCR engine, separate from the invite scanner's), and looks for a `used / capacity` pair right after
  the word CARGO or DEPOT. It remembers where the readout was and then reads only that area. The alarm sound is a siren
  generated in memory plus the Windows speech voice, so no sound files are needed.

## Settings file

`StarCitizenAntiAFK.ini` is plain `Key=Value` text: `IdleSeconds`, `IntervalSeconds`, `Mode` (0 keyboard,
1 mouse), `KeyVk`, `HotVk`, `HotMods` (1 Alt, 2 Ctrl, 4 Shift), `Tray`, `FocusGame`, `AcceptMission`,
`AcceptParty`. It is created by the app and is git-ignored.

Advanced keys you can edit by hand (close the app first):

- `AcceptVk`: virtual-key code of the accept key (default `219`, which is `[`).
- `MissionWords` / `PartyWords`: `;`-separated phrases that identify each prompt
  (defaults `contract shared` and `party invite`). Add more, e.g. `contract shared;mission shared`.
- `ScanMs`: milliseconds between screen reads (default `800`, allowed 300 to 5000).
- `ChatVk`: virtual-key code of the chat key (default `123`, which is F12).
- `ChatScanMs`: milliseconds between chat checks (default `2000`, allowed 1000 to 10000).
- `ChatTags`: `;`-separated channel names that appear in brackets before each chat line
  (default `global;party;region;say;system`). Add any other channel names your chat shows.
- `Debug`: set to `1` to save what the scanners see into an `ocr-debug` folder next to the ini
  (`last_raw.png`, `last_bw.png`, `last_ocr.txt` for invites; `cargo_*.png/txt` for the cargo alarm;
  `chat_*.png/txt` for the chat). Useful for tuning if prompts or the cargo readout aren't being recognized.
- `CargoAlarm`: `1` turns the cargo full alarm on (the switch in the window sets this).
- `CargoFullPct`: how full counts as full, in percent (default `99`, allowed 50 to 100).
- `CargoScanMs`: milliseconds between cargo readout scans (default `3000`, allowed 1000 to 15000).
- `CargoWords`: `;`-separated label words in front of the readout (default `cargo;depot`).
- `CargoOverlay`: `0` turns the red box on the game screen off (default `1`).
- `OverlayTop`: distance of the red box from the top of the game window, in pixels (default `8`).

## Notes and limitations

- If the game runs as administrator, run this app as administrator too; Windows blocks input from a normal app
  to an elevated one.
- Some games ignore synthetic mouse movement when they capture the cursor. Use keyboard mode if the wiggle
  has no effect.
- Simulated input may be against the rules of some online games. Check the terms of the game you use it with and
  use this software at your own risk.
- Auto-accept reads the screen, so it depends on how Star Citizen draws these prompts. It was set up from
  screenshots of the "Contract Shared" and "Party Invite Received" prompts at 3440x1440; other resolutions
  and HUD scales should work but are less tested. If a prompt isn't recognized, set `Debug=1` and look at
  `ocr-debug\last_ocr.txt`.
- Only one instance runs at a time.

## Project layout

```
src/StarCitizenAntiAFK.cs   application source (single file)
src/app.manifest            DPI awareness, Windows 10/11 compatibility, no elevation
src/app.ico                 application icon
build.bat                   builds the exe with the compiler built into Windows
```

## License

MIT, see [LICENSE](LICENSE).
