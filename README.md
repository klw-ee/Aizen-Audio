# Aizen

**Aizen** is a voice-effects console for Windows. It puts your voice in a room, changes how it sounds, cleans up background noise, and plays sounds into your microphone.

> Aizen needs a license key made for your PC. Download the app, open it, and paste the key you received.

## Features

- 15 echo rooms, from Bathroom to Haunted Cavern
- 42 voice masks with pitch, size, and speed controls
- Noise isolation with 5 modes
- 7-band equalizer and a tone pad
- Sound clips, a 12-pad soundboard, and program audio on the mic
- Recorder that keeps the last few minutes of audio
- Hotkeys that work inside games
- No installer, service, startup entry, or scheduled task

## Requirements

- Windows 10 or 11, 64-bit
- A microphone
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) (free). Aizen offers to set it up the first time you open it.

## Download

Download the latest **Aizen.exe** from the [Releases](https://github.com/klw-ee/Aizen-Audio/releases/latest) page.

Only `Aizen.exe` is needed. There is no installer.

## Quick start

1. Run `Aizen.exe`.
2. Paste the license key made for this PC and press **Activate**.
3. Pick your microphone and your speakers or headphones at the top left.
4. In Discord or your game, set the input device to **What U Hear (VB-Audio Virtual Cable)**.
5. Pick a room and raise **Effects amount**. Tick **Hear myself** to hear the result.

Rest the mouse on any control and a short hint tells you what it does.

## Interface guide

The pictures below explain every part of the app. Click any image to open it full size.

### Top bar

Tone window, soundboard, saved setups, save as, delete setup, settings, minimise and close.

![Top bar](docs/guide/01-top-bar.png)

### Audio routing

Pick your microphone and your speakers or headphones, turn noise isolation on or off, and choose how hard it cuts.

![Audio routing](docs/guide/02-audio-routing.png)

### Acoustic environment

15 rooms to choose from, how much echo, microphone level, and what gets the echo: your voice, sound clips or the program.

![Acoustic environment](docs/guide/03-acoustic-environment.png)

### Voice mask

18 X-Fi masks and 24 Aizen masks, with pitch, size, voice changer, speed and the glitch key.

![Voice mask](docs/guide/04-voice-mask.png)

### Tone

The tone pad, how hard vocal isolation cuts, low/mid/high lift, and the vocal output level.

![Tone](docs/guide/05-tone.png)

### Graphic equalizer

7 bands from 125 Hz to 8 kHz, presets, bass boost, overall level, and what gets the EQ.

![Graphic equalizer](docs/guide/06-graphic-equalizer.png)

### Sound clip

Paste a link or open a sound file, then control position, volume, speed, pitch and where it is sent.

![Sound clip](docs/guide/07-sound-clip.png)

### Soundboard

12 pads, your sound files, trim, rename, and a key for each pad that plays in any program.

![Soundboard](docs/guide/08-soundboard.png)

### Recorder

Record your voice, what you hear, or both. Grab the last 1 minute, cut, trim and add fades.

![Recorder](docs/guide/09-recorder.png)

### Program on the mic

Pick a running game or app, set its level, and choose whether only you hear it or it goes to the mic.

![Program on the mic](docs/guide/10-program-on-the-mic.png)

### Settings: Look

Theme colour, background brightness, fine-tune colours, your own background picture and font.

![Settings Look](docs/guide/11-settings-look.png)

### Settings: Behaviour

Animations, always on top, window memory, hints, hotkeys that work in any program, and where saved clips go.

![Settings Behaviour](docs/guide/12-settings-behaviour.png)

### Bottom bar

The mic output meter, the cable device to pick in Discord and games, license length, sign out and about.

![Bottom bar](docs/guide/13-bottom-bar.png)

## Notes

- Settings are stored under `HKEY_CURRENT_USER`.
- The program does not add itself to startup and does not create scheduled tasks.
- Aizen does not install a keyboard driver, keyboard hook, or global key monitor.
- The glitch key picker and soundboard hotkeys are optional; hotkeys work only when you set them.
- Keep the app in a folder you can write to, such as `Documents\Aizen` or `Desktop\Aizen`.

## Community

Join the Discord server: https://discord.gg/x6

## Verification

The current build is `Aizen.exe` (1,537,536 bytes).

```text
SHA-256: FD8B4012E2599F5A3E7114CA788849C64AC8DA8D7162DDD9FDD34189BB158D20
SHA-1:   B5B7353E3962D4489CA690C1F5211B145A34DA1A
MD5:     3DA5A77DD351231CBC77ADBCFD987BD4
```

You can check the hash in PowerShell:

```powershell
Get-FileHash .\Aizen.exe -Algorithm SHA256
```

## License

Aizen is distributed under the MIT License. See [LICENSE](LICENSE).

## بالعربية

**Aizen** برنامج مؤثرات صوتية لويندوز. يضيف صدى للصوت، ويغيّر نبرة الصوت، وينظّف ضوضاء الخلفية، ويشغّل المقاطع في المايك.

- يحتاج مفتاح ترخيص مخصص لجهازك.
- حمّل `Aizen.exe` من صفحة **Releases**.
- شغّل البرنامج، الصق المفتاح، واضغط **Activate**.
- اختر المايك والسماعات، وفي Discord أو اللعبة اختر (VB-Audio Virtual Cable) كجهاز إدخال.
- لا يحتاج تثبيت، ولا يضيف نفسه لبدء التشغيل، ولا ينشئ مهام مجدولة.
- شرح الواجهة بالصور: [Interface guide](#interface-guide)
- سيرفر الديسكورد: https://discord.gg/x6
