---
name: Reverse Edit Clean
description: Editar/recriar vídeos como projeto HyperFrames editável (mesmo conteúdo, falas, ordem, timing e estilo) usando a voz fornecida pelo usuário, e renderizar MP4 1080×1920/30fps sem marca d'água TikTok. Modo roteiro: mandar só o roteiro e usar o estilo padrão de `references/style-pack.md`.
---

# Reverse Edit Clean

Recebe um **vídeo de referência** e, normalmente, um **arquivo de voz** já pronto. Recria o vídeo como **projeto HyperFrames editável**, mantendo conteúdo, ordem, falas, timing e estilo, usa a **voz fornecida** e renderiza o **MP4 final**.

**Estilo padrão embutido:** `references/style-pack.md`. Não precisa reenviar estilo; sobrescreve só se o usuário mandar outro vídeo exemplo, projeto revertido ou style pack explícito.

Carregar `/hyperframes` e `/hyperframes-cli` antes de montar o projeto. Mídia → `/media-use`.

## Entrada

| O que | Obrigatório | Uso |
|---|---|---|
| Vídeo de referência (`.mp4/.mov/.mkv/.webm/.gif`/URL) | no modo edição | base de conteúdo, ordem, timing e estilo |
| Voz / áudio (`.mp3/.wav/.m4a`) | **pedir sempre** | entra no lugar do áudio original, sem regravação |
| Roteiro / texto | no modo roteiro | conteúdo das falas e cenas |
| `output` | não | padrão `reverse-clean-hf/` |

**Modos:**
1. **Edição (padrão):** vídeo + voz fornecida → recriar fielmente e sincronizar a voz.
2. **Roteiro:** só roteiro (e voz, se houver) → gerar novo vídeo no mesmo estilo padrão.

**Pedido de vídeo sem voz:** perguntar pelo arquivo de voz **antes** de montar ou renderizar. Não inventar voz, não usar TTS. Se o usuário autorizar usar o áudio do próprio vídeo, seguir; sem essa confirmação, aguardar a voz.

## Regras de ouro

- **Fidelidade:** mesma ordem de cenas, mesmas falas, mesmo timing e mesmo estilo do vídeo de referência.
- **Áudio:** usar o arquivo de voz fornecido, na íntegra. Não regravar, não inventar, não trocar por TTS. Sem voz, pedir; silencioso apenas se pedido.
- **Efeitos sonoros:** usar SFX sutis nas transições e palavras-chave (ver seção *Efeitos sonoros*). Voz sempre por cima.
- **Nada de extras:** renderizar só o conteúdo do vídeo/roteiro. Sem disclaimer, aviso, ressalva, CTA, link, bio, footer ou frase que o usuário não pediu.
- **Regras de produção não viram texto na tela:** nunca escrever `sem TikTok`, `sem áudio`, `silencioso`, `sem marca`, `open source`, `permitido` etc. no vídeo.
- **Sem marca TikTok:** não reproduzir watermark, logo, search bar, glitch RGB ou end card TikTok da referência. Regra silenciosa.
- **Simetria:** grades, cards, colunas e listas alinhados e centralizados, com mesma largura, altura e padding. Nada torto ou desalinhado.
- **Honestidade:** não afirmar que viu imagem/vídeo sem ter lido; não inventar prints, fatos, números ou links.

## Fluxo

1. **Probe** — `ffprobe`: dimensão, fps, duração, áudio, codec, bitrate. Medir, não assumir.
2. **Frames** — `ffmpeg` em `ref/frames/` + contact sheet quando precisar conferir composição.
3. **Falas** — transcrever palavra-a-palavra (`transcript.json`); idioma detectado. Corrigir na tela só erro evidente (`Cloud Code` → `Claude Code`).
4. **Estilo** — medir fundo, grade, grain, cards, radius, sombras, tipografia, cores, `.key`/`.key-outline`, reveals (~0.12–0.15s), transições e safe zones. Sem style pack do usuário → usar `references/style-pack.md`.
5. **Mapa de cenas** — `start`/`end`, objetos, cards, `data-in`/`data-out`, cortes. Corte real → corte; contínuo → uma cena.
6. **Rebuild** — `npx hyperframes init`; `index.html` + `compositions/sN.html`; 1080×1920, `data-start`, `data-duration`, `.clip`, fontes locais, GSAP pausado em `window.__timelines["id"]`, determinismo, `isolation: isolate`. UI em HTML; só mídia real em `assets/`.
7. **Captions** — palavra-a-palavra, `data-in`/`data-out`, `data-t`, `display:none→inline-block`, reveal ~-0.12–0.15s, blur; sem legenda duplicada.
8. **Áudio e SFX** — converter a voz para `assets/audio/narration.m4a` (AAC), ajustar duração/trim para casar com as cenas. **Efeitos sonoros** alinhados a transições e palavras-chave (seção abaixo), mixados sob a voz. Manter volume natural, sem clipping.
9. **Check** — `npx hyperframes check`: **0 erros** (lint, runtime, layout, motion, contrast, craft, audio). Conferir simetria no snapshot.
10. **Render** — `npx hyperframes render -o out.mp4` (não entregar só preview); validar com `ffprobe` (1080×1920, 30fps, h264+aac, duração). **Tamanho alvo padrão: ≤10 MB** (~1 Mbps vídeo + 96 kbps áudio em 1080×1920). Se o usuário pedir outro tamanho, seguir o pedido.
11. **REVERSE.md** — entrada, saída, estrutura, ordem + falas, áudio usado, SFX, validação e comandos.

## Efeitos sonoros (SFX)

- SFX **curtos e sutis**: whoosh/blur nas transições, click/tick em palavra-chave, pop ao entrar card, riser de 0,3–0,6s antes de virada.
- **Mixagem:** voz protagonista; SFX entre **-18 e -24 dB** sob a fala. Nunca cobrir palavra.
- Alinhar no frame exato da transição/palavra (sem atraso perceptível).
- Fontes: assets locais, `/media-use`, ou sintetizar com `ffmpeg` (sine sweep, ruído filtrado) quando não houver arquivo.
- Sem SFX constante ou decorativo; sem SFX para mascarar fala. Se o usuário pedir sem SFX, respeitar.

## Não fazer

- Não inventar fala, cena, marca, print, link ou número.
- Não regravar áudio nem substituir a voz fornecida.
- Não adicionar texto/aviso que o usuário não pediu.
- Não usar `Date.now`/`Math.random` (quebra determinismo).
- Não pular `npm run check`, não entregar só preview, não esquecer `REVERSE.md`.
- Não afirmar ter visto imagens sem suporte.

## Saída

`reverse-clean-hf/` (projeto editável), `out.mp4`, `REVERSE.md`, **0 erros**, idioma do usuário, **1080×1920 / 30fps**, sem marca d'água TikTok.
