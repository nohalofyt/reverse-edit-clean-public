# Style pack padrão — "reverse-edit-clean" (sempre este estilo)

Estilo padrão do **Modo roteiro**. Se o usuário **não** mandar outro vídeo exemplo/style pack, **usar este**. Só manda o **roteiro**; não precisa reenviar estilo. **Sem TikTok, sem marca d'água TikTok.**

## Formato

- **1080×1920** vertical, **30 fps**, HyperFrames, **1080×1920**; duração = roteiro; cortes limpos; blur nas transições; áudio preservado/fornecido; idioma do usuário (padrão pt-BR).

## Fundo / textura

- Fundo **bege/creme** (`var(--cream)`, ~#f2f0e9/#f6f4ee); cenas escuras em roxo-noturno (`#1a0f2b`,`#120a20`,`#221238`); fundo escuro `#0e1014`.
- **Grade desenhada à mão** `assets/img/grid.jpg`, `background-size: 450px 540px`, `repeat`, clara em claro / `screen` em escuro; **grain** sutil; sombras `blur(70px)`; vignette; radial-gradient sutil.

## Cards

- Cards **escuros arredondados** (~radius 24–30px), fundo `#16171d`/`#0e0f13`, sombra `0 30px 60px rgba(...)`, border `1px rgba(255,255,255,.075)`; cards claros brancos radius ~26px; padding interno; `isolation: isolate`; `.clip` + `data-start`.

## Tipografia

- **Inter** (sem serifa, 600/700/800/900) para tudo; **Instrument Serif Italic** para **uma palavra** destacada e termos serif; **JetBrains Mono** para code/terminal/labels; letter-spacing apertado (`-.028em`/`-.03em`); fontes locais.
- **Título grande palavra-a-palavra no topo** (`62px`/`54`/`47`, `.phrase-line`, `.long`/`.xlong`, `.dark`); espaço em branco; caption `top 288px`; `left/right 50px`; altura 150px.

## Highlight / key

- **Uma palavra por linha**; `.key` = **caixa amarela preenchida** (`--yellow` ~#f6d84b/#f8e58a, `var(--yellow)`, `#fffdf4`, ink `#2e2812`, padding, radius 4px, rotate -0.4deg, serif itálica); **`.key-outline`** = **caixa vazada** borda amarela + **8 handles** (`.h1`–`.h8`) em **fundo escuro**; `.key-underline`; `.selection`. Em cena clara `.key` amarela cheia; em escuro `.key-outline`.
- Reveal palavra-a-palavra; `display:none→inline-block`; `data-in`/`data-out`; `data-t`; **reveal ~-0.12–0.15s**; blur `blur(13px)→0`; `y 18→0`; saída `blur(12px)`, `end-0.12`; GSAP pausado; `isolation:isolate`.

## Falas / conteúdo

- Roteiro **exato**; não inventar; não regravar; palavra-a-palavra na tela; **`@amann.dev` NÃO é marca TikTok**, footer opcional neutro; **nunca TikTok**. "Cloud Code"→"Claude Code" só na tela se aplicável.

## Referência concreta deste estilo

Projeto `caveman-hf/` (exemplo revertido `Caveman`, `1080×1920`, `63,8s`): s1 repo `JuliusBrussee/caveman` rock; s2 63 vs 20 tokens ASD-STE100 code `letra por letra.` `alerta`; s3 `Agora,`; s4 `Tokens de saída` `claude-opus-5-5` `Ultra 35% a mais` card `chinês`; s5 `npx @caveman-ai/cli@latest` `Claude Code` `Codex` `Gemini` share `@amann.dev`; s6 end card **sem TikTok**. Ver `caveman-hf/REVERSE.md`. **Remover qualquer `.tiktok-mark`, `tiktok.svg`, `TikTok`, footer TikTok.**
