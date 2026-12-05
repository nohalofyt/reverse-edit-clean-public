# HOW-IT-WORKS

AI-readable pipeline. No TikTok anywhere in output.

## Inputs

- **Reverse mode:** one video (`*.mp4`, `*.mov`, `*.mkv`, `*.webm`, `*.gif`, URL).
- **Script mode:** a **script** + optional `duração`, `idioma`, `áudio`, `output`, optional style override. **Default style `references/style-pack.md`.** No need to resend style.
- **Rules:** 1080×1920, 30fps; original/fornecido audio preserved; no re-record; no invented content/facts; exact words in reverse mode; **no TikTok watermark**; `@amann.dev` not TikTok.

## Step 1 — Probe

Run `ffprobe`. Capture `width`, `height`, `r_frame_rate`, `duration`, `n_frames`, `codec_name`, `bitrate`, `sample_rate`, `channels`, `has_audio`. Do not assume. If no audio, output can be silent **in reverse mode**; script mode uses provided/silent audio, not invented voice.

## Step 2 — Reference frames

`ref/frames/`. `ffmpeg -vf fps=1/2` (2s), keyframes, `select`, contact sheets. List every scene. Don't trust only `s01`/`s02`. 

## Step 3 — Transcript

Word-level `transcript.json`. HeyGen scribe-v2 (`--engine heygen --language pt` or detected) or whisper. Detect language. **Exact spoken words.** Audio → `assets/audio/narration.m4a`, unmodified. No re-record. Fix only on-screen known errors (e.g. `Cloud Code`→`Claude Code`). Do not replace audio with generated voice.

## Step 4 — Style extraction

Measure: background (`cream`/`#f2f0e9`, `dark`, grid `assets/img/grid.jpg` `450px 540px`, grain, shadows, vignette, gradients); card colors `#16171d`,`#0e0f13`,`#fff`, radius 24–30, padding, border, shadow; typography **Inter / Instrument Serif Italic / JetBrains Mono**, weights, sizes `62/54/47`, letter-spacing; `.key` yellow `#f6d84b/#f8e58a`, `.key-outline` + 8 handles; captions `top 288`, `left/right 50`, reveal ~-0.12–0.15s, `display:none→inline-block`, `data-t`, blur `13→0`, `y 18→0`, exit `end-0.12`, `.power3.out`; transitions (circle `clip-path`, cream wipe, slide, `blur`, `scale`, `yoyo`); safe zones; px. **Skip TikTok.** In **script mode**, style = `references/style-pack.md` unless user provides override; reference video/project is optional then.

## Step 5 — Scene map

For each scene: `start`, `end`, subject, background, cards, titles, `data-in`/`data-out`, GSAP, cuts, wipes, captions, assets. Real cut→cut; continuous→one scene. **No TikTok layer.**

## Step 6 — Rebuild HyperFrames

Load `/hyperframes`. `npx hyperframes init`. `index.html` root `data-composition-id`, `data-start="0"`, `data-duration`, `data-width="1080"`, `data-height="1920"`, `data-composition-src`. `compositions/sN.html`. `class="clip"` + `data-start` + duration + `data-track-index`. `window.__timelines["id"]=tl`, `paused:true`, register sibling not paused child. `data-composition-src`. Local fonts `@font-face`. `isolation:isolate`. Deterministic. Cards/UI in HTML; real media for rock/avatar/photos; original audio `<audio>`/`<video data-has-audio>`. **No `.tiktok-mark`, no `tiktok.svg`.**

### Captions (HyperFrames `data-*`, not burned-in separately)

`data-in`/`data-out`; word `data-t`; `.w`/`.key`/`.key-outline`/`.key-underline`; `gsap.set(display:none)`→`display:inline-block`; `fromTo(opacity/filter/blur,y,scale)`; `end-0.12`. `.key-outline` 8 `.h1`..`.h8`. No duplicate footer caption.

## Step 7 — Verify (AI, no image viewing required)

`npm run check` = lint + runtime + layout + motion + contrast + craft + audio; **0 errors**. `npx hyperframes snapshot --at ...`, `--against ref.mp4`. `grep -ri "tiktok"`, `tiktok.svg`, `.tiktok-mark`. `@amann.dev` ok only outside TikTok. If `this model does not support image input`, say so; rely on `check` + `ffprobe` + snapshots. Warnings review; don't silence.

## Step 8 — Render

`npx hyperframes render -o out.mp4` (not preview). `ffprobe`: `h264`, 1080×1920, `30/1`, `aac`, duration ~= original/script. Save `REVERSE.md`.

## Step 9 — REVERSE.md

Original, output, structure, scene order + words, audio, transcript, commands, check/ffprobe, **TikTok removed**, notes, how to re-render.

## Script mode mapping

script line→scene `start/end`→caption words→cards. **Do not invent facts/words.** `@amann.dev` not added as TikTok; no TikTok. **Default style pack** applied. Audio only user-provided/original/silent. Not frame-identical.

## Source docs

`SKILL.md`, `references/style-pack.md`, `AGENTS.md`. `/hyperframes`, `/hyperframes-cli`, `/media-use`. 
