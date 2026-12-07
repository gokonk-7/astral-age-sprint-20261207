# Astral Age Sprint — One Minute of Star Magic

[![Astral Age Sprint](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)
[![Leaderboard](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c/leaderboard)
[![Astral Age Sprint](https://make.fun/badge/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c.svg)](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c)

A 60-second vertical pilot (1080×1920, H.264 + AAC) for an 80s New Age space
magic fantasy series — made entirely from code. No borrowed clips, art,
music, logos, real people, or existing characters: every frame is drawn
procedurally (nebula skies, chrome geometry, glowing sigils, a hooded
traveller) and every note is synthesized from scratch (layered synth pads,
pentatonic arpeggio with echo, soft bass drone).

## The film

Six 10-second shots, bookended by the hooded traveller:

1. **0–10s** — The traveller stands on a chrome ridge under a nebula sky,
   a huge glowing sigil turning above, staff orb lit. Title: *ASTRAL AGE*.
2. **10–20s** — A chrome pyramid rises under orbiting rings of light.
3. **20–30s** — A sigil mandala close-up, counter-rotating triangles.
4. **30–40s** — The traveller walks through the starfield toward a glowing gate.
5. **40–50s** — A chrome ringed planet grows toward the viewer; a small moon
   orbits its ring.
6. **50–60s** — The traveller again, from behind, facing a bright portal
   sunrise of stars.

## Run

Requires Python 3.12, Pillow, numpy, and ffmpeg 8.x:

```bash
python3 generate_video.py   # writes video.mp4 (and audio.wav)
```

Frames render at 540×960 (24 fps) and are upscaled to 1080×1920 by ffmpeg
during assembly; a full 60 s render takes about 5 minutes. The keyframes
sheet is built from the finished video with the bounty-specified commands:

```bash
D=$(ffprobe -v error -show_entries format=duration -of csv=p=0 video.mp4)
for i in 0 1 2 3 4 5 6 7; do T=$(awk -v i=$i -v d="$D" 'BEGIN { printf "%.3f", (i + 0.5) * d / 8 }'); ffmpeg -v error -y -ss "$T" -i video.mp4 -frames:v 1 -vf "scale=248:441:force_original_aspect_ratio=decrease,pad=248:441:(ow-iw)/2:(oh-ih)/2:black" still-$i.png; done
ffmpeg -v error -y -i still-%d.png -vf "tile=4x2:padding=4:color=black" -frames:v 1 -q:v 3 keyframes.jpg
rm -f still-*.png
```

`main.py` (stdlib only) copies `keyframes.jpg` to `/output/entry.png` for the
make.fun judge.

## Files

- `video.mp4` — the finished 60 s vertical video (plain file, not Git LFS)
- `keyframes.jpg` — sheet of 8 stills, 1004×886 px
- `generate_video.py` — the generator (frames + audio + ffmpeg assembly)
- `main.py` — entry-point for the make.fun sandbox
- `audio.wav` — the synthesized soundtrack (intermediate, regenerated)

---

Built for the make.fun bounty
[Astral Age Sprint: One Minute of Star Magic](https://make.fun/bounty/u-gentle-panda-11-7394-astral-age-sprint-one-minute-cc1ccc1c).
Join make.fun: https://make.fun/?ref=sqj6a0rx
