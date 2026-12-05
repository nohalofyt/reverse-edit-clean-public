# reverse-edit-clean-public

Public **OpenCode/HyperFrames skill** for AI agents. One line: recreate a video **or** turn a **script into a video in the same style**, output editable **HyperFrames** + rendered **MP4 1080×1920 @30fps**, and **remove all TikTok watermarks**.

- **Skill ID:** `reverse-edit-clean` (from `SKILL.md`, path-derived in OpenCode).
- **No TikTok:** never add `.tiktok-mark`, `tiktok.svg`, `TikTok`, TikTok logo/name, TikTok glitch/RGB, TikTok search bar, s6 TikTok end card, or TikTok footer. `@amann.dev` is **not** TikTok and may stay as plain text only if it's content; if it appears **inside** a TikTok mark, remove it with it.
- **Default style (script mode):** [`references/style-pack.md`](references/style-pack.md). Send just a script; **no need to resend style every time**. Override with a reference video / reverted project / explicit style pack when wanted.
- **Self-contained for AI:** `SKILL.md` + `AGENTS.md` + `HOW-IT-WORKS.md` + `references/` + `examples/`. No image viewing required; verify via `npm run check`, `npx hyperframes snapshot`, `ffprobe`.

## Install (for the AI / human)

```bash
# project-local
git clone https://github.com/nohalofyt/reverse-edit-clean-public .opencode/skills/reverse-edit-clean
# or global
git clone https://github.com/nohalofyt/reverse-edit-clean-public ~/.config/opencode/skills/reverse-edit-clean
```

OpenCode discovers `.opencode/skills/reverse-edit-clean/SKILL.md`. Invoke `@reverse-edit-clean` or let the model load it by `skill` id `reverse-edit-clean`. Public repo — no token needed to clone.

## Two modes

1. **Edit / recreate a video (default).** Input a `*.mp4`/`*.mov`/`*.mkv`/`*.webm`/`*.gif`/URL, usually **with a voice/audio file**. Same subject, **exact spoken words**, scene order, timing and visual style; **the user's voice replaces the original audio** (no re-recording; original audio kept if no voice is sent); **1080×1920, 30fps**; editable HyperFrames; render `out.mp4`. **Only change: strip TikTok watermark.** No added disclaimers/CTAs on screen.
2. **Script → same style (`Modo roteiro`).** Input a **script**; output a **new** HyperFrames video in **this style**; **not** frame-for-frame identical; **not** just a script without style. **Default style = `references/style-pack.md`**; no need to resend style. Don't invent content/facts; don't re-record audio; use provided/original audio or silence. **TikTok still removed.**

## Quick AI usage

```text
@reverse-edit-clean
```
- **Edit:** `video.mp4` + `voz.m4a`. **If no voice file is sent, ask for it before starting** (no TTS, no invented voice).
- **Script mode:** "roteiro" + optional `duração`, `idioma`, `áudio`, `output`. Style default = `references/style-pack.md`. No style to resend.

## Pipeline

See [`HOW-IT-WORKS.md`](HOW-IT-WORKS.md). Summary:

`ffprobe` → extract frames (`ref/frames`, `ffmpeg fps=1/2`, keyframes, contact sheets) → transcript (`transcript.json`, word-level; original `assets/audio/narration.m4a`; no re-recording; exact words; `Cloud Code`→`Claude Code` only on screen if known) → measure style → scene map → rebuild **HyperFrames** (`/hyperframes`, `/hyperframes-cli`, `/media-use`; 1080×1920 `data-*`; `class="clip"`; `window.__timelines`; paused GSAP; `data-composition-src`; local fonts; `isolation:isolate`; **no TikTok**) → captions (word-by-word; `data-in/out`; `data-t`; `.key`/`.key-outline`/`.key-underline`; `display:none→inline-block`; reveal ~-0.12–0.15s; blur) → verify (`npm run check` **0 errors**; snapshots; `grep -ri tiktok`, `tiktok.svg`, `.tiktok-mark`; `@amann.dev` not TikTok) → render `npx hyperframes render -o out.mp4` → `ffprobe` 1080×1920/30fps/h264+aac/duration~=original → `REVERSE.md`.

## Examples

- [`examples/roteiro.example.md`](examples/roteiro.example.md)
- [`examples/roteiro.example.pt-br.md`](examples/roteiro.example.pt-br.md)
- [`examples/style-pack.example.md`](examples/style-pack.example.md)
- [`examples/caveman.roteiro.md`](examples/caveman.roteiro.md)

## Full instructions

Read [`SKILL.md`](SKILL.md), [`AGENTS.md`](AGENTS.md), [`references/style-pack.md`](references/style-pack.md). Before writing compositions, the agent must load `/hyperframes`. **Do not skip `npm run check`.** **Do not add TikTok.**
