<p align="center">
  <img src="docs/media/icon.png" width="96" alt="Chop Shop icon">
</p>

<h1 align="center">Chop Shop</h1>

<p align="center"><b>Chop any sample. Play it on pads. Finish the song in LUNA.</b></p>

<p align="center">
  <a href="https://github.com/garrettz/chop-shop/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="https://www.youtube.com/watch?v=hiP7GBm7hJo">Take a tour with Glitchy ▶</a> ·
  <a href="https://lowdownsound.io/chop-shop">Website</a> ·
  <a href="#feedback">Feedback</a>
</p>

![Chop Shop: the app over the shop, with Glitchy in the doorway](docs/media/hero.jpg)

A sampler and beat machine inside LUNA. It cuts samples into hits, plays them on pads, and writes every hit into your
session as real tracks and clips.

- **Version 0.4.128** · needs **LUNA 3.1.1 or later, on macOS**
- **Bring your own samples**, or start from one of three example packs

https://github.com/user-attachments/assets/90dbe771-94e4-4deb-966c-cce887b5443b

## From a folder of sounds to a song

1. **Pick your sounds.** A folder of your own, or an example pack.
2. **Generate.** Chop Shop writes every part.
3. **Roll takes.** New riffs from the same chops.
4. **Shape it.** Pitch, tone, space and movement.
5. **Build the song.** Swells, drops and breaks.

[▶ **Take the full tour with Glitchy** on YouTube](https://www.youtube.com/watch?v=hiP7GBm7hJo)

## Roll it until it grooves

Every roll of the dice is a new riff from the same chops. Every take is kept, so you can always go back.

On a melodic sample, Chop It takes the riff apart first. Each take sings a melody on its best tones in your song's key,
quotes the riff's own figure, and turns its little licks, slides and grit into decoration.

https://github.com/user-attachments/assets/a1c7d3cb-9207-41fd-a517-1d0be4855230

## Where the magic happens

Mods open as lanes under the pads. Effects are LUNA's own plugins.

**EQ · Modulation · Effects · Synthesis · Automation · Melody · Arp · Stutter**

https://github.com/user-attachments/assets/e7e92d19-3262-4df5-ab22-f03d6b0b12d4

## Turn a chop into a synth

The Synthesis Mod plays every hit through a synth built from the chop, moving between two shapes as the song plays.

Wavetable · Resonator · FM · Analog · Vocoder · String · Phase Dist · Granular

![The Synthesis Mod](docs/media/mod-synth.webp)

<sub>See every engine move on the [website](https://lowdownsound.io/chop-shop).</sub>

## A loop that never plays the same twice

Leave some of it to chance, the way a modular rig does. You choose how loose it gets.

- **Chance:** how likely a hit is to play, on every pass.
- **Every:** a hit that plays 1 pass in 4, or only in fills.
- **Track length:** 12-step hats against a 16-step bar keep the groove shifting.

<img src="docs/media/track-length.webp" width="420" alt="A track's length menu">

## Rolls, stutters and bends on a single hit

Any hit can split into fast rolls, stutter into the reverb, bend, or get its own filter and grit.

![Split](docs/media/split.webp)

## Grow a loop into a song

Build writes the next bars for you. Roll its takes, preview, and insert the one you like.

- **A chorus with a real hook:** a new line from your own sound, higher and catchier than the verse. When it comes
  back it's doubled with a harmony, and the last one can go up a key.
- **It asks for what's missing:** "this chorus wants a warm bass". Find one, hear it in the chorus, and it plays its part.
- **Takes that build differently:** a Swell can climb Classic, Chopped, Drama or Rush. Its drums thin out at the
  end and the chords hold the V, so the drop lands.
- **In your genre's language:** fills, rolls and drops the way your genre's records do them, on your song's chords.

**Swell · Fill · Chorus · Drop · Break · ½ Time · Bridge · Detour · Turn · Intro · Outro**

https://github.com/user-attachments/assets/b5a3740c-1591-4603-ad10-c6b1f947dc9b

## Your sounds, your song

Point Chop Shop at any folder of samples. It sorts them into drums, bass, music and vocals, and makes a song from them.
Your samples stay on your Mac.

https://github.com/user-attachments/assets/a2cb0c7c-9c40-4eeb-ad94-f4cfbcb9ea35

> Bring your own samples. I'll pretend I made them. — Glitchy, the shop's robot

## Everything lands in your session

Real LUNA tracks and clips, played through LUNA's mixer.

- **Tracks and clips:** Chop 1, Chop 2… with a clip for every hit.
- **LUNA's plugins:** effects load LUNA's own plugins.
- **Automation, markers, tempo and loop** written into the session.
- **Undo:** ⌘ Z steps back through your changes.

## Install

1. **Get it.** Download `ChopShop-0.4.128.lunaaddon.zip` from the
   [latest release](https://github.com/garrettz/chop-shop/releases/latest) and unzip it.
2. **Install it.** Save and close any open session, then double-click `Chop Shop.lunaaddon`.
   If your LUNA doesn't take the file, copy this repo's [`Chop Shop/`](Chop%20Shop) folder into
   `/Library/Application Support/Universal Audio/LUNA/Add Ons/` instead.
3. **Open it.** Open a session, then **Add Ons → Chop Shop**. Allow its servers when LUNA asks.
4. **Take the tour.** Glitchy shows you round in a few minutes. The tour doesn't touch your session.

**Updating:** install the new one the same way, then close the Chop Shop window and open it again. From 0.4.119 on, Chop Shop tells you each time it opens when a newer version is out, with an **Update** key and the steps.
[INSTALL.txt](INSTALL.txt) has the full notes.

**You need** LUNA 3.1.1 or later on macOS, and the internet the first time you use a pack or take the tour. AI keys
(ElevenLabs, Stable Audio, fal.ai, Anthropic) are optional, stay on your Mac, and none ships in this repo.

## Questions

<details>
<summary><b>Does Chop Shop work without LUNA?</b></summary>

No. It's a LUNA Add On: it runs in a window inside LUNA 3.1.1 or later, and LUNA plays everything it writes.
</details>

<details>
<summary><b>Are my samples uploaded anywhere?</b></summary>

No. Your packs, sessions and samples stay on your Mac. If you add an AI key, it only goes to that provider.
</details>

<details>
<summary><b>Can I edit the clips in LUNA?</b></summary>

Mix, add plugins and bounce as usual. For the pattern itself, use Chop Shop: clips you move by hand go back on its next
write. ⌘ Z undoes its edits.
</details>

<details>
<summary><b>Where do the sounds come from?</b></summary>

They're synthesized in code, made from public-domain (CC0) recordings, or, for the vocals, made with ElevenLabs. The
credits are inside the Add On.
</details>

## Feedback

Click **Feedback** in Chop Shop's header: it opens the
[feedback form](https://lowdownsound.io/issue?addon=chop-shop) with your version and Chop Shop's log already in it. You can also
[open an issue](https://github.com/garrettz/chop-shop/issues) or ask in
[Discussions](https://github.com/garrettz/chop-shop/discussions).

## What's in this repo

| Path | What it is |
|---|---|
| [`Chop Shop/`](Chop%20Shop) | The Add On itself. Copy this folder into LUNA's Add Ons folder. |
| [`INSTALL.txt`](INSTALL.txt) | The install notes that ship in the download |
| [`LICENSE.txt`](LICENSE.txt) | MIT for the code; the sounds, songs, skills and artwork are under Chop Shop's sound licence |
| [`docs/`](docs) | Pictures, previews and the example videos |

## Credits

Sounds: synthesized in code; CC0 recordings from VCSL, Karoryfer Samples and Freesound; vocals made with ElevenLabs.

Chop Shop is an independent LUNA Add On by [LowdownSound](https://lowdownsound.io); it is not made or endorsed by
Universal Audio. LUNA is a trademark of Universal Audio, Inc. © 2026 LowdownSound.
