# VS Reimagined

**An unofficial remaster of *Vagrant Story* (Square, 2000) for PC. Vagrant Story Reimagined: Echoes of Leá Monde**
https://hdrcade-tylerfreeman.github.io/vagrant-story-reimagined-site/

VS Reimagined starts from rood-boi, a native PC port that runs the game's decompiled
code with a modern path-traced renderer, and takes it towards a full remaster:
- new 4K artwork and raised stone relief;
- full voice acting, with Ashley remarking on the world as you play;
- Merlose fighting at Ashley's side;
- modern menus, a Bestiary, a bigger inventory and dozens of quality-of-life options;
- a lantern, embers and other subtle effects lit by the path tracer;
- fixes for crashes found over many hours of streamed playthroughs.

None of this would be possible without the rood-reverse decompilation, rood-boi and
Daemeous's fork: see [Credits and thanks](#credits-and-thanks).

Not affiliated with or endorsed by Square Enix.

Created by HDRcade (Tyler Freeman). Follow development on YouTube:
[HDRcade](https://www.youtube.com/@HDRcade)

## Play it

You need your own copy of *Vagrant Story* (USA) as a disc image. No game data is included
in the download, or ever will be.

1. Download `vs-reimagined-<version>-windows.zip` from
   [Releases](https://github.com/HDRcade-TylerFreeman/vagrant-story-reimagined/releases/latest)
   and unzip it into a folder of its own.
2. Start `vsr-launcher.exe`. Windows may say "Windows protected your PC", because the programs
   are not signed with a paid certificate. If you downloaded the zip from the Releases page
   above, choose **More info**, then **Run anyway**.
3. **Your disc:** choose your disc image, a BIN/CUE or a CHD of the USA disc (the standard
   Redump dump). The launcher checks it and unpacks the game's files into the folder.
4. **HD textures:** accept the texture licence and download the pack (about 12 GB; an
   interrupted download carries on where it stopped).
5. **Optional:** the voice acting, and DLSS on NVIDIA graphics cards (downloaded from NVIDIA
   after you accept NVIDIA's licence). FSR and XeSS are included.
6. Pick your settings, choose **Solo (Ashley only)** or **With Callo** (Merlose at your side,
   played by the game), and press **Play**.

The launcher checks for new versions when it starts and offers to install them.

**Needs:** 64-bit Windows 10 or 11, a graphics card with Vulkan, and about 15 GB of disk space
with the texture pack. Ray-tracing cards get the full lighting; on others the game picks a
lighter setting. If the game runs slowly, lower **Lighting** in the launcher first: path tracing
is the most demanding part.

## Features

**The look**
- **Three presentations**, switched while you play: *Original*, as the PlayStation showed it;
  *HD*, the original art at your full resolution; and *Remaster*, with everything below.
- **New 4K artwork:** over 2,000 textures, made with AI tools on the structure of the
  originals, then chosen and corrected by hand. Characters keep their original painted faces.
- **Raised relief:** cobbles, walls and props with real shape, each with its own strength.
- **Real lighting:** ray-traced shadows and path-traced light on capable graphics cards,
  including the lantern at Ashley's hip.
- **Subtle effects:** embers, haze, rain ripples, dust in the light, a Risk aura and glowing
  enchanted weapons. Each can be turned off.
- Widescreen or 4:3, 30, 60 or 120 fps, HDR output, and a classic or over-the-shoulder camera.

**The voices**
- **Full voice acting:** over 1,100 lines, plus the narration screens.
- **Ashley's remarks:** 143 lines on his wounds, Risk, new places, bosses, keys and more.
- **A voiced Bestiary:** lore, stats, weaknesses and a rotating 3D model for the creatures and
  characters you meet, read by a narrator.

**The adventure**
- **Merlose as a companion:** her own equipment, and behaviours you can change at any time,
  from Aggressive to Healer to simply following.
- **Modern menus**, a minimap and a quick menu. The original menus are one setting away.
- **Three times the equipment space**, with saves that stay compatible with the original.
- **Fast travel** between Circles of Magic, quick weapon swap, chain assist and fast casting.
- **Achievements** for bosses, keys and sigils, the endings and a complete Bestiary.
- **Outfits** for Ashley and Merlose, and a **Cheats page** for playing your own way.

See them side by side on the
[comparison site](https://hdrcade-tylerfreeman.github.io/vagrant-story-reimagined-site/).

## Controls

A controller is recommended. Button names are the PlayStation's, with Xbox names in brackets.
You can change most of them in the game under **Options > Bindings**.

| Controller | Keyboard | What it does |
|---|---|---|
| D-pad or left stick | Arrow keys | Move |
| Circle (B) | Z | Confirm, attack |
| Cross (A) | X | Cancel |
| Square (X) | A | Square |
| Triangle (Y) | S | Menu |
| L1 / R1 (LB / RB) | Q / W | L1 / R1 |
| L2 / R2 (LT / RT) | 1 / 2 | L2 / R2 |
| Start / Select | Enter / Tab | Start / Select |
| **L3** (press the left stick) | **E** | **Quick menu:** a wheel for the presentation, camera, lantern, Merlose's behaviour, chain assist and more |
| **Hold L2 + R2** (LT + RT) | **1 + 2** | **Quick weapon swap:** keep holding, then press a face button or D-pad direction to equip one of 8 weapons. Press Select while holding to store the weapon you have equipped. |

**Function keys**

| Key | What it does |
|---|---|
| F1 | Open or close the editor: lighting, graphics and developer tools |
| F2 | Free camera (opens the editor) |
| F8 | HD textures on or off, to compare |
| F11 | Raised relief on or off, to compare |
| F5 | Save state: save to the current slot |
| F6 / F7 | Save state: previous / next slot (10 slots) |
| F9 | Save state: load the current slot |
| F10 | Load the autosave: back to where you entered the room |

**Autosave:** the game saves by itself each time you enter a room, in a slot of its own. It never touches
your 10 save state slots or your memory card, and each new room replaces the last autosave.

A save state or autosave only loads in the version of the game that made it, so keep saving to
the memory card as well. Save states (with the autosave) and the quick weapon swap can be turned off
under **Options > Gameplay**.

## Languages

The game is in English, with these translations to choose in the launcher:
- **Spanish:** a machine translation, so expect some mistakes.
- **Portuguese (Brazil):** the fan translation by
  [andremaajin](https://www.romhacking.net/translations/7776/), included with his permission;
  VS Reimagined's own menus are machine translated.
- **Your own patch:** the launcher can turn a fan translation patch (PPF or xdelta) for the USA
  disc into a language for the game, such as the
  [Italian one](https://romhack.ing/database/content/entry/-9Nv5JQBNs8FWu0CrXY2/vagrant-story-italian-translation)
  by SadNES cITy Translations.

The voices are in English. The launcher itself is in English, Spanish, Portuguese (Brazil) and
Italian.

## Source code

Coming later.

## Licences

VS Reimagined is free to play, and you are welcome to show it in videos and streams,
monetised or not. Its parts have different licences; this is a summary, and the linked
licences are what counts.

| Part | Licence | You may | You may not |
|---|---|---|---|
| **Code** | [PolyForm Noncommercial 1.0.0](LICENSE) | Use, change and share it for any noncommercial purpose, keeping the licence and its notice | Sell it or builds of it, or charge for access to them |
| **Textures and relief** | [Texture licence](pc/releases/TEXTURE_LICENSE.md), © 2026 HDRcade, all rights reserved | Use them, unmodified, with VS Reimagined | Use them with other ports, emulators or mods, share, change or sell them, or train AI on them, without written permission |
| **Voice recordings** | [Voice licence](pc/releases/VOICE_LICENSE.md), © 2026 HDRcade, all rights reserved | Use them, unmodified, with VS Reimagined | Use them in other projects, share, change or sell them, or train or clone voices with them, without written permission |
| **Translation packs** | [Translation licence](https://huggingface.co/datasets/tylerfreeman87/VSReimaginedTranslations/blob/main/LICENSE.md), © their authors | Use them, unmodified, with VS Reimagined | Extract their text, or use, share or sell them elsewhere, without written permission |

- **Credit:** when you show the textures or voices publicly, please credit "HD textures by
  HDRcade (VS Reimagined)" and "Voice recordings by HDRcade (VS Reimagined)", for example in
  the video description.
- **Official downloads:** the textures, voices and translations come only through the launcher
  and the links in this repository. Copies offered anywhere else are unauthorised.
- **The projects it builds on:** rood-reverse, rood-boi and Daemeous's fork were released under
  CC0, and their code stays CC0 in those projects. Third-party libraries keep their own
  licences: see [THIRD_PARTY.md](THIRD_PARTY.md).
- ***Vagrant Story***, its original artwork and its script are © Square Enix. These licences
  cover only the work added for VS Reimagined.

## Support
VS Reimagined is and will stay free. If you'd like to support my work:
[Patreon](https://patreon.com/HDRcade) · [Ko-fi](https://ko-fi.com/hdrcade)

## Credits and thanks

VS Reimagined stands on some remarkable work. Please check out and support these projects:

- **[rood-reverse](https://github.com/ser-pounce/rood-reverse)** by
  [ser-pounce](https://github.com/ser-pounce): the decompilation that turned *Vagrant Story* back
  into readable C that rebuilds the original game byte for byte. No native port could exist
  without it. [Lil' Sassy](https://github.com/lil-sassy) is one of its most prolific
  contributors.
- **[rood-boi](https://github.com/noprompt/rood-boi)** by [noprompt](https://github.com/noprompt):
  the native PC port this is built on, and a huge achievement in its own right. Its features
  include:
  - rendering from native meshes on Vulkan, with ray-traced shadows and path-traced lighting;
  - a live lighting editor;
  - the modern menu framework, widescreen and much more.
- **[Daemeous's rood-boi fork](https://github.com/Daemeous/rood-boi)** by
  [Daemeous](https://github.com/Daemeous): Two's A Riot, which brings Merlose along as your
  companion.
- **[eremtsov's Vagrant Story QoL mod](https://github.com/eremtsov/rood-reverse)**: the quick
  weapon swap.
- **[Andrew Kuhar](https://andrewkuhar.com)**'s
  [Vagrant Story UI Remaster](https://andrewkuhar.com/blog/the-phantom-pain/) design, which
  inspired rood-boi's modern menus.
- **[Kenney](https://kenney.nl)**'s [Input Prompts](https://kenney.nl/assets/input-prompts) for
  the button icons.
