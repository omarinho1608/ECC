---
name: video-sound-design
description: Sound design for AI-edited videos with real, licensed sound effects placed on the exact cut, then verified by measurement instead of guessed. Combines Openverse (5M+ openly licensed sounds, keyless API), the Real SFX Claude Code skill (places real recordings on detected moments) and earshot (lets an agent describe, measure, critique and make sounds). Use when a montage, short, promo, screencast or motion graphic has no SFX, sounds synthetic or out of sync, or when the user asks for whooshes, hits, risers, clicks, typing or UI sounds.
metadata:
  origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
---

# Video Sound Design

An agent cannot hear. Left alone it names sound files it never listened to and drops them at guessed times, so the
picture looks professional and the sound track is empty or random. This skill replaces guessing with three things:
real recordings with known licences, placement on measured cut times, and a measured check before delivery.

## When to Activate

- A video edited with Claude (FFmpeg, Remotion, HyperFrames, screen recordings) has no SFX track or a synthetic one.
- The user asks to add whooshes, hits, risers, pops, clicks, typing or UI sounds, or says the sound is "off" or out of sync.
- You need to find a specific sound effect and must know its licence and attribution.
- You must review a finished mix (loudness, peaks, sync) before calling the edit done.

Pair it with `video-editing` (cutting and structure) and `remotion-video-creation` (code-made films).

## Core Principle: Verify by Measurement

Never present a sound as "listened to". For every claim about audio, produce evidence you can read:

| Question | Evidence |
|---|---|
| What is said? | A transcript (ElevenLabs speech-to-text, Whisper) |
| What happens on screen, and when? | Frames with timestamps (`ffmpeg ... tile=` contact sheet) and scene-cut times |
| Is this the right sound? | Openverse tags and title, then `earshot describe` / `earshot match` |
| Is the mix deliverable? | `earshot measure` or `ffmpeg -af ebur128`: integrated LUFS, true peak, silences |

Tell the user what was checked by measurement and what they should still listen to themselves.

## The Three Tools

### 1. Openverse: find real sounds (no key)

Openverse indexes 5M+ openly licensed sounds (Wikimedia, Jamendo, Freesound). The API needs no key, but anonymous
requests are throttled hard: batch your searches, cache the JSON, and back off on HTTP 429 instead of retrying in a loop.

```bash
# Short CC0 whooshes, with licence and attribution
curl -s "https://api.openverse.org/v1/audio/?q=whoosh&license=cc0&length=short&page_size=10" \
  | python3 -c 'import json,sys
for r in json.load(sys.stdin)["results"]:
    print(r["title"], r["duration"], "ms", r["license"], r["url"])'
```

Each result carries `url` (preview mp3), `alt_files` (WAV/FLAC when the provider has them), `license`, `license_url`,
`creator`, `foreign_landing_url` and a ready-made `attribution` string. Rules:

- Prefer `cc0`. For `by` / `by-sa`, write the `attribution` line into the video description or credits file.
- Skip `nc` licences for commercial work and `nd` when you will process the sound.
- Save `sounds/CREDITS.md` next to the downloaded files: title, creator, licence, landing URL.
- Download into a dedicated folder (for example `sounds/openverse/<kind>/`) so it can become a Real SFX library.

### 2. Real SFX: place real sounds on the cut

[Real SFX](https://clipwing.pro/skills/real-sfx/) is a third-party Claude Code skill by Clipwing. It finds the moments
to sonify (from a cue list, a HyperFrames timeline, a screen recording or the picture itself), picks real recordings
from your library, places them on the exact frame, keeps music and voice, and outputs a new MP4, a separate SFX WAV,
a cue report and a self-critique.

Install (review the scripts first, the repository ships no licence file, so do not vendor it into a repo):

```bash
git clone https://github.com/Clipwing/skills.git clipwing-skills
mkdir -p ~/.claude/skills && cp -R clipwing-skills/skills/real-sfx ~/.claude/skills/
```

Needs Python 3.9+ and FFmpeg with ffprobe (on macOS `brew install ffmpeg-full` for `drawtext` and `rubberband`).
It ships without a library: point it at the Openverse folder from step 1.

```bash
cd ~/.claude/skills/real-sfx
python scripts/setup.py init --library main="/path/to/sounds/openverse" --uisfx --index
python scripts/setup.py check
python scripts/look.py FILM.mp4 --out work/look
python scripts/find_moments.py FILM.mp4 --out work/moments
python scripts/suggest_cues.py work/moments/moments.json --out work/cues.json
python scripts/mix.py work/cues.json --out result/film_sfx.mp4 --plan   # review the plan, then run without --plan
python scripts/critique.py result/film_sfx_resolved_cues.json result/film_sfx_sfx_track.wav
```

Or just ask Claude "add sound design to this render" once the skill is installed. Use `--voice-safe` when the film has
a voice, `--duck` when music carries it, and `--ui library` when the user wants no synthesized sound at all.

### 3. earshot: give the agent ears

[earshot](https://github.com/Leonxlnx/earshot) (MIT, Python 3.10+, CPU only) makes sound effects from words and lets
an agent listen through models and measurements.

```bash
pip install "earshot @ git+https://github.com/Leonxlnx/earshot"            # the PyPI name is another project
pip install "earshot[listen,mcp] @ git+https://github.com/Leonxlnx/earshot" # listening tools + MCP server
earshot doctor --fetch      # downloads the listening models now (about 1.1 GB, 2.2 GB on disk)
```

Claude Code integration: `claude mcp add earshot --scope user -e EARSHOT_THREADS=3 -- earshot mcp`, or the plugin
(`/plugin marketplace add Leonxlnx/earshot`, then `/plugin install earshot@earshot`). Use the MCP server for more than a
few listening calls: each CLI call reloads the models (20 to 40 s).

| Need | Command | Models |
|---|---|---|
| Loudness, true peak, LRA | `earshot measure mix.wav` | none |
| What a file sounds like | `earshot describe sfx.wav` | yes |
| Does it fit the description | `earshot match sfx.wav "a fast airy whoosh"` | yes |
| Rank candidate downloads | `earshot rank "a soft UI pop" sounds/openverse/pop/*.mp3` | yes |
| Sync of sound to picture cuts | `earshot timeline mix.wav --video film.mp4` | yes |
| Launch-film scorecard with fixes | `earshot critique mix.wav --video film.mp4` | yes |
| A sound nobody recorded | `earshot make "a soft success sound" -o success.wav` | none |
| A whoosh aimed at a move | `earshot sfx render whoosh_fast/crisp -o w.wav --dur 0.8 --apex 0.32` | none |

Set `EARSHOT_OFFLINE=1` to forbid downloads. Never run `earshot llm --yes-upload` without the user's consent: it
uploads the audio to Gemini with their key.

## How It Works

1. **See the film.** Extract a contact sheet and the cut times:
   `ffmpeg -i film.mp4 -vf "fps=1/2,scale=270:-1,tile=5x4" -frames:v 1 sheet.jpg` and
   `ffmpeg -i film.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep pts_time`.
2. **Hear the film.** Transcribe the voice to know where SFX must stay under speech.
3. **Write the cue list.** One line per moment: time, kind (whoosh, hit, pop, click, typing), intensity.
4. **Source sounds.** Openverse first (CC0, licence logged), `earshot make` / `earshot sfx` for what nobody recorded.
5. **Place them.** Real SFX `mix.py` on the cue list, or FFmpeg `adelay` + `amix` for a few cues.
6. **Verify.** `earshot measure` (or `ebur128`) and `earshot timeline --video`; fix and repeat.
7. **Deliver.** The MP4, the separate SFX WAV, `CREDITS.md`, and what the user should listen to.

## Examples

Targets for short-form social video: about -14 LUFS integrated, true peak at or below -1 dBTP, SFX 6 to 12 dB under
the voice, each hit within one frame of its cut.

```bash
# Measure a mix without any extra tool
ffmpeg -i result/film_sfx.mp4 -af ebur128=peak=true -f null - 2>&1 | grep -E "I:|Peak:" | tail -2

# Put two downloaded sounds on cuts at 1.71 s and 4.20 s under the original audio
ffmpeg -i film.mp4 -i whoosh.wav -i pop.wav -filter_complex \
  "[1]adelay=1710|1710,volume=0.5[a];[2]adelay=4200|4200,volume=0.4[b];[0:a][a][b]amix=inputs=3:normalize=0[m]" \
  -map 0:v -map "[m]" -c:v copy out.mp4
```

## Anti-Patterns

- Naming a sound file from memory (`whoosh.wav`) and claiming it fits without describing or measuring it.
- Placing SFX at guessed times instead of measured cut times.
- Using a sound without recording its licence, or using `nc` sounds in commercial work.
- Layering new SFX over a synthesized track already baked into the render (doubling).
- Delivering without a loudness and true-peak check.
- Installing third-party skills or packages without reading their scripts first.
