# Aizen

**Aizen** is a voice-effects console for Windows. It adds room echo to your voice, changes how you sound, reduces background noise, and plays clips or soundboard audio through your microphone.

![Aizen interface](docs/screenshot.png)

> **Note:** Aizen requires a license key made for your PC. Download the app, open it, and paste the key you received.

## Features

- 15 echo rooms, from Bathroom to Haunted Cavern
- 42 voice masks with pitch, size, and speed controls
- Noise isolation with 5 modes
- 7-band equalizer and a tone pad
- Sound clips, a 12-pad soundboard, and program audio on the mic
- Recorder that keeps the last few minutes of audio
- Optional hotkeys that work inside games
- No installer, service, startup entry, or scheduled task

## Requirements

- Windows 10 or 11 (64-bit)
- A microphone
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) (free). Aizen offers to set it up the first time you open it.

## Download

Download the latest `Aizen.exe` from the [Releases](https://github.com/klw-ee/Aizen-Audio/releases/latest) page.

Only `Aizen.exe` is needed. There is no installer.

## Quick start

1. Run `Aizen.exe`.
2. Paste the license key made for this PC and press **Activate**.
3. Pick your microphone and your speakers or headphones at the top left.
4. In Discord or your game, set the input device to **What U Hear (VB-Audio Virtual Cable)**.
5. Pick a room and adjust **Effects amount**. Tick **Hear myself** to hear the result.

Hover over any control to see a short hint.

## Notes

- Settings are stored under `HKEY_CURRENT_USER`.
- Aizen does not add itself to startup or create scheduled tasks.
- Aizen does not install a keyboard driver, keyboard hook, or global key monitor.
- The glitch key picker and soundboard hotkeys are optional; hotkeys only work after you set them.
- Keep the app in a folder you can write to, such as `Documents\Aizen` or `Desktop\Aizen`.

## Community

Join the [Discord server](https://discord.gg/x6).

## Verification

Current build: `Aizen.exe` (1,537,536 bytes)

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

Aizen is a modified fork of [OctopusEAX](https://github.com/ALMASONYH/OctopusEAX), Copyright (c) 2026 Freemasonry, and is distributed under the [MIT License](LICENSE). Modifications Copyright (c) 2026 Aizen.

## بالعربية

**Aizen** برنامج مؤثرات صوتية لويندوز. يضيف صدى للصوت، ويغيّر نبرة الصوت، ويقلّل الضوضاء الخلفية، ويشغّل المقاطع الصوتية عبر المايك.

- يتطلب مفتاح ترخيص خاصًّا بجهازك.
- المتطلبات: Windows 10 أو 11 (64 بت)، ومايك، و[VB-Audio Virtual Cable](https://vb-audio.com/Cable/).
- حمّل `Aizen.exe` من صفحة [Releases](https://github.com/klw-ee/Aizen-Audio/releases/latest).
- شغّل البرنامج، والصق المفتاح، ثم اضغط **Activate**.
- اختر المايك والسماعات، وفي Discord او اللعبة اختر (VB-Audio Virtual Cable) كجهاز إدخال.
- لا يحتاج إلى تثبيت، ولا يضيف نفسه إلى بدء التشغيل، ولا ينشئ مهام مجدولة.
- مرّر مؤشر الفأرة فوق أي عنصر لعرض تلميح قصير.
- انضم إلى [سيرفر الديسكورد](https://discord.gg/x6).
