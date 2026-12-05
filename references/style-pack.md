# Style pack padrão — "reverse-edit-clean"

Estilo padrão quando o usuário **não** manda outro vídeo exemplo, projeto revertido ou style pack. Vale para o modo edição e para o modo roteiro.

## Formato

- **1080×1920** vertical, **30 fps**, HyperFrames. Duração = vídeo/roteiro. Cortes limpos; blur nas transições. Idioma do usuário (padrão pt-BR). **Arquivo final ≤10 MB** por padrão (~1 Mbps vídeo + 96 kbps áudio).

## Fundo / textura

- Fundo **bege/creme** (`--cream` ~#f2f0e9/#f6f4ee); cenas escuras em roxo-noturno (`#1a0f2b`, `#120a20`, `#221238`) ou `#0e1014`.
- **Grade desenhada à mão** `assets/img/grid.jpg`, `background-size: 450px 540px`, `repeat`; clara em fundo claro, `screen` + baixa opacidade em escuro. **Grain** sutil, sombras `blur(70px)`, vignette, radial-gradient discreto.

## Cards

- Cards **escuros arredondados** (radius 24–30px), fundo `#16171d`/`#0e0f13`, sombra `0 30px 60px rgba(...)`, borda `1px rgba(255,255,255,.075)`.
- Cards claros brancos, radius ~26px, sombra suave.
- Padding interno igual em todos; `isolation: isolate`; `.clip` + `data-start`.

## Simetria (obrigatório)

- Cards, listas e colunas com **mesma largura, altura e padding**; centralizados no eixo.
- Espaçamento entre itens consistente; nada torto, desalinhado ou com overflow.
- Grade de fundo alinhada ao card; margens laterais iguais (esquerda = direita).
- Conferir no snapshot + `npm run check` antes de renderizar.

## Tipografia

- **Inter** (600/700/800/900) para o corpo; **Instrument Serif Italic** para **uma palavra** de destaque e termos serif; **JetBrains Mono** para code/terminal/labels. Fontes locais.
- Letter-spacing apertado (`-.028em`/`-.03em`).
- **Título grande palavra-a-palavra no topo** (62px / 54 / 47; `.phrase-line`, `.long`, `.xlong`); espaço em branco generoso; caption `top 288px`, `left/right 50px`.

## Destaque / key

- **Uma palavra-chave por linha.** `.key` = caixa **amarela preenchida** (`--yellow` ~#f6d84b/#f8e58a, texto `#2e2812`, radius 4px, rotate -0.4deg, serif itálica) em cena clara.
- `.key-outline` = caixa vazada com borda amarela + **8 handles** (`.h1`–`.h8`) em fundo escuro. `.key-underline` e `.selection` como variações.
- Reveal palavra-a-palavra: `display:none→inline-block`, `data-in`/`data-out`, `data-t`, entrada **~-0.12–0.15s**, `blur(13px)→0`, `y 18→0`; saída com blur.

## Conteúdo

- Falas e texto **exatos** do vídeo/roteiro; nada inventado, nada resumido sem pedido.
- Áudio: voz fornecida pelo usuário; sem regravação. Sem voz, pedir.
- Sem texto de produção na tela (`sem TikTok`, `sem áudio`, `silencioso`, `permitido` etc.). Sem CTA, link, bio ou footer que não exista no vídeo/roteiro.

## Efeitos sonoros

- Whoosh/blur nas transições; click/tick em palavra-chave; pop de card; riser curto antes de virada.
- Volume **-18 a -24 dB** sob a voz; alinhados ao frame; discretos, nunca cobrindo fala.
- Sem SFX constante; respeitar pedido de "sem efeitos".

## Referência concreta

Projeto `caveman-hf/` (revertido, 1080×1920, 63,8s) mostra o estilo em uso: fundo claro com grade, títulos palavra-a-palavra, `.key` amarela, cards escuros, captions sincronizadas e end card limpa. Detalhes em `caveman-hf/REVERSE.md`.
