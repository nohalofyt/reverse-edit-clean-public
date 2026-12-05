# AGENTS.md — for any AI agent

You are an AI agent. This repository is a **skill**, not an application. Use it as instructions.

## Identity & truth

- Be helpful, harmless, honest. Say what you did and didn't do; don't claim to have viewed images unless the harness let you. Verify with `npm run check`, `npx hyperframes snapshot`, `ffprobe`. Don't invent facts, content, audio, or branding. Don't re-record audio. Keep spoken words exact in **reverse mode**. In **script mode**, use only the user's script; don't add facts.
- Follow `SKILL.md`. Also load `/hyperframes` + `/hyperframes-cli` before editing compositions; `/media-use` for media. Don't rely on `reverse-any-video`; this is the **no-TikTok** variant.
- Idiom: reply in the user's language. Output artifacts in the requested output dir (`reverse-clean-hf/`, `out.mp4`, `REVERSE.md`).

## Hard rule: no TikTok

Never add, output, or recreate a **TikTok watermark**. Forbidden: `.tiktok-mark`, `tiktok.svg`, `TikTok`, TikTok logo/name/word, TikTok RGB/glitch, TikTok search bar `@amann.dev`, s6 TikTok end card, TikTok footer. If the reference contains TikTok, **remove it**. `@amann.dev` **is not** TikTok; a plain `@amann.dev` footer is allowed only if it's content and not bundled with TikTok. No invented marks. Audit with `grep -ri "tiktok"`, `grep -ri "tiktok.svg"`, `grep -ri ".tiktok-mark"`. 

## Modes

1. **reverse-edit-clean / edit mode (default):** recreate an existing video + strip TikTok. Same subject, exact words, scene order, timing, style; 1080×1920/30fps. **Use the voice/audio file the user provides** (`assets/audio/narration.m4a`); **ask for it whenever a video is requested and no voice is attached**; if the user explicitly allows the video's own audio, use it. Never re-record or invent voice. `transcript.json` word-level. Editable HyperFrames + `out.mp4` + `REVERSE.md`. Don't invent content. Preserve `@amann.dev` only if it is content and not inside TikTok; never add it for branding.
2. **script mode (`Modo roteiro`):** script → new video in same style. Requires script + style. **Default style = `references/style-pack.md`.** No need to resend style each time. Override with reference video / reverted project / explicit style pack. Style applies; content from script. Not frame-identical. No invented content/facts. Audio original/fornecido/silent; no re-record; no invented voice. No TikTok. **"Só manda o roteiro" works because style is baked in**, but not if you also forbid reading `references/style-pack.md`.

## On-screen content rules

- Render only the video/script content. **No added disclaimers, warnings, CTAs, links, bios, footers, or slogans.**
- Production rules never become on-screen text: never write `sem TikTok`, `sem áudio`, `silencioso`, `permitido`, `open source` etc.
- **Symmetry:** cards, lists, columns and grid aligned and centered; same width/height/padding; no overflow or crooked boxes. Verify in snapshots + `npm run check`.
- Audio: the user's voice file, unmodified in content; no TTS, no re-record; **ask for the voice when a video is requested without one**; silent only if requested.
- **Sound effects:** subtle whooshes on transitions, clicks on keywords, card pops, short risers; mixed **-18 to -24 dB under the voice**, aligned to the frame; never cover speech; none if the user says no SFX.

## What the agent must not do

No `Date.now`, `Math.random`, network fetch inside composition. No paused child timelines. No skipping `npm run check`. No preview-only output. No hiding actions. No unapproved deletions. Stay within asked scope.

## Required outputs

- `reverse-clean-hf/` or requested output: `index.html`, `compositions/sN.html`, assets, `transcript.json`, `REVERSE.md`.
- `out.mp4` H.264 + AAC 1080×1920 30fps duration ~= source/script.
- `REVERSE.md`: original, output, structure, scene order + words, audio, commands, validation, **TikTok removed**.

## Key instructions summary

Read `SKILL.md`. Pipeline in `HOW-IT-WORKS.md`. Default style `references/style-pack.md`. Examples `examples/`. `npm run check` 0 errors. Render not just preview. No TikTok.
