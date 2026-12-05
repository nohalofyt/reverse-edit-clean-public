---
name: Reverse Edit Clean
description: Recrear qualquer vídeo como projeto HyperFrames editável (mesmo assunto, falas, áudio, ordem, timing e estilo) e renderizar MP4 1080×1920/30fps — SEM nenhuma marca d'água TikTok / logo TikTok / "TikTok" na saída. Só remove a marca TikTok; resto da fidelidade permanece. Modo roteiro: mandar só o roteiro; estilo padrão em `references/style-pack.md` (sempre este estilo; não precisa reenviar).
---

# Reverse Edit Clean

Recriar/reverter um vídeo (`*.mp4`, `*.mov`, `*.mkv`, `*.webm`, `*.gif`, URL) como **projeto HyperFrames editável** e **renderizar MP4 final**, com **fidelidade frame-a-frame** à referência. **Modo 2 (roteiro):** também pode receber um **roteiro** e gerar no mesmo estilo; **estilo padrão embutido** `references/style-pack.md`, sobrescrito só se você mandar vídeo exemplo/projeto/style pack; ver seção *Modo roteiro*.

**Única mudança vs. reverter fiel:** **remover toda marca d'água TikTok.** NÃO adicionar nem reproduzir `.tiktok-mark`, `tiktok.svg`, `TikTok`, nome/logo TikTok, TikTok RGB/glitch, search bar TikTok, s6 end card TikTok, ou footer TikTok. Se a referência tiver TikTok, **remover na recriação**. Se uma palavra `@amann.dev`/`@handle` aparecer **dentro** da marca TikTok, removê-la junto; um footer/plain `@amann.dev` **fora** da marca TikTok pode ficar se fizer parte do conteúdo. Não inventar nenhuma marca nova. `@amann.dev` NÃO é marca TikTok.

Antes de editar, carregar `/hyperframes` (contrato + regras) e `/hyperframes-cli`. Mídia → `/media-use`. Não usar `reverse-any-video`; este é a variante **sem marca TikTok**.

## Entrada

**Modo reversão (padrão):** `caminho/ou/url/do/video` (+ `output`, padrão `reverse-clean-hf/`). **Modo roteiro:** ver abaixo.

## Modo roteiro (roteiro → mesmo estilo, sem TikTok)

**Só manda o roteiro.** Estilo padrão embutido em `references/style-pack.md` (sempre este estilo; não precisa reenviar). Exigir, no mínimo:

- **roteiro** (falas/texto por cena, ou áudio pronto; NÃO inventar conteúdo; não regravar áudio existente);
- **estilo de referência**: **padrão `references/style-pack.md`**. Sobrescreve só se mandar um **vídeo exemplo** (`ref.mp4` → reverter 1º e usar como style pack), um **projeto HyperFrames já revertido** (ex.: `caveman-hf/`), ou um **style pack** explícito. Sem override, usar `references/style-pack.md`. **Sem TikTok.**
- **idioma**, **duração**, **1080×1920/30fps**, **áudio** (narração original, narração nova fornecida, ou silencioso — mas esta skill não regrava nem inventa voz), **output**.

**Fluxo modo roteiro:** 1) se houver vídeo exemplo, **reverter (modo reversão) → extrair style pack + cortes + timing**; 2) mapear roteiro em cenas (`start`/`end`, cards, captions palavra-a-palavra); 3) rebuild HyperFrames usando style pack; 4) `npm run check` 0 erros; 5) snapshot vs. exemplo; 6) `render out.mp4`; 7) `REVERSE.md`. **Remover TikTok sempre.**

**Diferença honesta:** modo reversão = fidelidade frame-a-frame ao vídeo original; modo roteiro = novo conteúdo no mesmo **estilo** (style pack padrão `references/style-pack.md`, sobrescrito se você mandar referência), **não** idêntico frame-a-frame.

## Pré-requisitos

`ffmpeg` + `ffprobe`, Node ≥18, `npx hyperframes`. Frames em `ref/frames/`. Temp `%TEMP%/opencode`.

## Workflow

1. **Probe** `ffprobe` (dimensão, fps, duração, áudio, `n_frames`, codec, bitrate, amostragem); medir, não assumir; registrar.
2. **Frames** `ffmpeg -vf fps=1/2` + keyframes + contact sheets; `ref/frames/sNN.png`.
3. **Transcrição** HeyGen scribe-v2 ou whisper → `transcript.json` palavra-a-palavra; idioma detectado; **falas exatas**; áudio original intacto `assets/audio/narration.m4a`; não regravar; só corrigir na tela erros conhecidos (`Cloud Code`→`Claude Code`, etc.).
4. **Estilo** medir fundo, grade, grain, sombras, radius, padding, tipografia, peso, cor, hierarquia, `.key`/`.key-outline`, reveal, blur, ~0.12–0.15s, transições, safe zones, px. **Não incluir TikTok na lista.**
5. **Mapa de cenas** `start`/`end`, objetos, títulos, cards, `data-in`/`data-out`, GSAP, cortes, wipes; corte real→corte; contínuo→uma cena; **sem camada TikTok**.
6. **Rebuild** `npx hyperframes init`; `index.html` + `compositions/sN.html`; **1080×1920**, `data-duration`, `data-start`, `class="clip"`, `data-composition-src`; fontes locais; `window.__timelines["id"]=tl` pausado; determinismo; `isolation: isolate`. **Não criar `.tiktok-mark` nem `tiktok.svg`.** Cards/UI em HTML; assets só mídia real; `isolation: isolate`.
7. **Captions** palavra-a-palavra; `data-in`/`data-out`; `data-t`; `display:none→inline-block`; `.key`/`.key-outline`/`.key-underline`; reveal ~-0.12–0.15s; sem rodapé duplicado.
8. **Verificar** `npm run check` (lint+runtime+layout+motion+contrast+craft+audio); **0 erros**; snapshots `npx hyperframes snapshot --at ... --against ../ref.mp4`; comparar. **Auditar ausência de TikTok**: `grep -ri "tiktok"`, `tiktok.svg`, `.tiktok-mark`. (`@amann.dev` fora da marca TikTok é permitido.)
9. **Render** `npx hyperframes render -o out.mp4` (não só preview); `ffprobe` → 1080×1920, 30fps, duração ~= original, `h264`+`aac`. Copiar para pasta se pedido.
10. **REVERSE.md** original, saída, estrutura, ordem+falas, áudio, comandos, validação, **marca TikTok removida**.

## Não fazer

- NÃO adicionar `.tiktok-mark`, `tiktok.svg`, `TikTok`, logo TikTok, footer TikTok, RGB/glitch TikTok, search bar TikTok, s6 TikTok end card.
- NÃO reproduzir s6 TikTok da referência; end card limpa.
- NÃO inventar marca; NÃO inventar conteúdo/fala; NÃO regravar áudio; modo reversão NÃO alterar falas/áudio; modo roteiro usar roteiro/áudio fornecido; NÃO `Date.now`/`Math.random`; NÃO pular `npm run check`; NÃO entregar só preview; NÃO esquecer `REVERSE.md`; NÃO afirmar ter visto imagens sem suporte (usar `check` + `ffprobe` + snapshots).

## Saída

`reverse-clean-hf/`, `out.mp4`, `REVERSE.md`, **0 erros**, **sem marca TikTok**. Idioma do usuário.
