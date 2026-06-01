# Design System — Confeitaria Tech Elite

> Estética: **caderno de pâtisserie editorial**. Papel creme com textura de grão, tinta espresso, acento framboesa e detalhes táteis (fita adesiva, cartões inclinados, selos). O oposto de um visual corporativo limpo — é caloroso, apetitoso e com personalidade. Fonte da verdade: `execution/static/index.html`.

## Overview

A interface é um painel ao vivo do harness de receitas. A página abre com um **hero** em papel creme: manchete enorme em Fraunces (serifada com personalidade) com uma palavra em itálico framboesa, e ao lado uma **ficha de pedido** que parece um cartão de receita real — levemente torto, com um pedaço de **fita adesiva** ("Durex") colado no topo. Abaixo, o **pipeline** das 10 etapas aparece como cards numerados que acendem um a um (estado "no forno" com brilho framboesa pulsante → "pronto" com selo ✓). Na lateral direita, os resultados de cada agente se acumulam e, ao final, surge o **cartão de receita vintage** — borda dupla, fita, leve rotação, marcadores em mel.

**Características de assinatura:**

- Papel creme (`#FBF3E5`) com **grão de papel** (SVG noise, opacidade \~4,5%) sobre tudo
- Acento **framboesa** (`#B5303C`) como cor de assinatura; **mel/caramelo** (`#CE8B3D`) como secundária; **chocolate** (`#2A1812`) nas faixas escuras
- Tipografia editorial: **Fraunces** (display, com itálicos), **Newsreader** (corpo), **Courier Prime** (mono/etiquetas)
- Detalhes táteis: efeito de **fita adesiva** (`::before`), **cartões inclinados** (`rotate(-1deg)`), **selo de cera** para o badge de modo
- Números de etapa grandes e serifados; marcadores de lista em bolinha de mel; passos em algarismos itálicos framboesa
- **Transparência da LLM**: cada etapa exibe o modelo que a executa (chip "motor")
- A receita final abre em **modal** rico (não inline), agregando todo o contexto do pipeline

## Colors

Definidos como CSS variables em `:root`.

### Papel & superfícies

- **Paper** (`#FBF3E5`): fundo creme quente da página
- **Paper-2** (`#F4E7D2`): superfície mais profunda (inputs, badges, progresso, "no forno")
- **Card** (`#FFFCF5`): cartões claros (ficha, etapas, painel, receita)

### Tinta (texto)

- **Ink** (`#2B1A11`): espresso, texto principal e manchetes
- **Ink-soft** (`#6E5A48`): marrom suave, corpo secundário e legendas
- **Ink-faint** (`#B0997E`): marrom claro, placeholders, números de etapa em repouso

### Acentos

- **Berry** (`#B5303C`): framboesa — acento primário (CTA, estado ativo, ênfases)
- **Berry-deep** (`#8C2230`): hover/pressionado e textos sobre tons claros
- **Berry-soft** (`#F3D9D4`): fundo de selos, anel de foco, segunda linha da borda do cartão
- **Honey** (`#CE8B3D`): caramelo/mel — secundário (fita adesiva, marcadores, gradiente, número concluído)
- **Cocoa** (`#2A1812`): chocolate amargo — faixa promo e elementos escuros

### Fios (bordas/divisórias)

- **Line** (`#E4D2B5`): fio quente padrão (bordas de cards, régua pontilhada)
- **Line-soft** (`#EEE0C8`): divisórias mais discretas

### Atmosfera de fundo

Sobre a cor `paper`, dois gradientes radiais sutis dão profundidade:

- mel no topo-direito: `radial-gradient(1100px 600px at 88% -8%, rgba(206,139,61,.14), transparent 60%)`
- framboesa na esquerda: `radial-gradient(800px 500px at -5% 10%, rgba(181,48,60,.07), transparent 55%)`
- **grão**: overlay fixo `feTurbulence fractalNoise baseFrequency=0.85`, opacidade `.045`, `z-index: 9999`, `pointer-events: none`

## Typography

### Famílias (Google Fonts)

- **Fraunces** (display): serifada editorial, suave e characterful. Usa `font-optical-sizing: auto` e **itálicos** para os destaques. Manchetes, títulos de seção, wordmark, labels, títulos de receita.
- **Newsreader** (corpo): serifada de leitura para texto corrido.
- **Courier Prime** (mono): datilográfica para etiquetas, eyebrows, badges, durações, JSON e o badge de modo. Sempre em UPPERCASE com letter-spacing nas etiquetas.

### Hierarquia

| Uso | Família | Tamanho | Peso | Detalhes |
| --- | --- | --- | --- | --- |
| Manchete hero | Fraunces | `clamp(40px,6.4vw,82px)` | 600 | line-height .98, ls -1.5px; `em` itálico 500 framboesa |
| Título de seção | Fraunces | 30px | 600 | ls -.6px; `em` itálico framboesa |
| Wordmark | Fraunces | 25px | 900 | `em` itálico framboesa |
| Título de receita | Fraunces | 24px | 600 | ls -.5px |
| Subtítulo de bloco (h5) | Fraunces itálico | 16px | 600 | cor framboesa, borda inferior line-soft |
| Label de form | Fraunces itálico | 16px | 400 | — |
| Nome de etapa / result | Fraunces | 18 / 15.5px | 600 | — |
| Corpo | Newsreader | 17px | 400 | line-height 1.6 |
| Subtítulo hero | Newsreader | `clamp(17px,1.8vw,20px)` | 400 | cor ink-soft |
| Eyebrow / kicker / tag / badge / modo / duração | Courier Prime | 10–13px | 400/700 | UPPERCASE, letter-spacing 1–2.5px |

### Princípios

- Manchetes em Fraunces com leading apertado (.98) e letter-spacing negativo.
- Itálico de Fraunces é o gesto de ênfase (palavra-chave, títulos de bloco, labels).
- Toda etiqueta funcional (modo, status, durações, eyebrows) vai em Courier Prime maiúsculo — reforça o clima de "ficha técnica" de receita.

## Layout

### Espaçamento & container

- Container central: `max-width: 1200px`, padding lateral `clamp(18px,4vw,46px)`.
- Hero: grid 2 colunas `1.1fr .9fr`, gap `clamp(30px,5vw,70px)`.
- Workspace: grid `1fr 390px` (pipeline + sidebar), gap 36px, `align-items: start`.
- Pipeline: grid de 2 colunas, gap 16px.

### Régua decorativa

Divisória estilo menu/receita: `repeating-linear-gradient(90deg, line 0 8px, transparent 8px 14px)` (pontilhado).

## Elevation & Depth

Sombras quentes (base em `rgba(43,26,17,...)`), nunca cinza-neutro.

| Nível | Tratamento | Uso |
| --- | --- | --- |
| Cartão padrão | `0 1px 0 var(--line)` | painel, fichas em repouso |
| Cartão flutuante | `18px 22px 50px -24px rgba(43,26,17,.4)` | ficha de pedido inclinada |
| Hover de etapa | `0 12px 26px -18px rgba(43,26,17,.5)` + `translateY(-2px)` | card de etapa |
| Botão | `0 6px 18px -8px rgba(140,34,48,.7)` (framboesa) | CTA primário |
| Borda dupla da receita | `0 0 0 4px var(--card), 0 0 0 5px var(--berry-soft)` + drop | cartão de receita final |
| Anel de foco | `0 0 0 3px var(--berry-soft)` | inputs em foco |
| Glow ativo | `0 0 0 4px var(--berry-soft)` pulsando (`glow`) | etapa "no forno" |

## Shapes

| Token | Valor | Uso |
| --- | --- | --- |
| `--r-sm` | 5px | inputs, notas, blocos de JSON |
| `--r-md` | 9px | ficha de pedido, cartão de receita |
| `--r-lg` | 14px | cards de etapa, painel da sidebar |
| `--r-xl` | 20px | (reserva para painéis maiores) |
| `--r-full` | 999px | botão CTA, badges, selo de modo, barra de progresso |

### Geometria de assinatura

- **Cartões inclinados**: ficha `rotate(-1.1deg)`, receita `rotate(-.5deg)` (desfeitos em mobile).
- **Fita adesiva** (`::before`): retângulo `rgba(206,139,61,.3)` com borda `rgba(206,139,61,.45)`, levemente rotacionado, sobre a borda superior do cartão.

## Components

### Faixa promo

Tira fina superior em `cocoa`, texto Courier Prime maiúsculo `rgba(251,243,229,.72)`; `b` em mel.

### Navegação

Barra sticky `rgba(251,243,229,.88)` com `backdrop-filter: blur(8px)`, altura 70px, borda inferior `line`. Wordmark "Confeitaria *Tech Elite*" (Fraunces 900, *Tech Elite* itálico framboesa) + tag em Courier Prime.

### Badge de modo (selo de cera)

Pílula Courier Prime maiúscula. Variantes:

- repouso: fundo `paper-2`, borda **tracejada** `line`
- `.mock`: fundo `berry-soft`, texto `berry-deep`
- `.live`: fundo `berry`, texto branco

### Ficha de pedido (`.form-card`)

Cartão `card` inclinado com fita no topo. Kicker em Courier Prime, labels em Fraunces itálico. Inputs com fundo `paper`, borda `line`; foco → borda framboesa + anel `berry-soft`.

### Botão primário (`.btn-primary`)

Pílula framboesa, texto branco em Fraunces 600 18px, sombra framboesa. Hover → `berry-deep` + `translateY(-1px)`. Disabled → fundo `paper-2`, texto `ink-faint`, sem sombra.

### Barra de progresso

Trilho `paper-2` com borda `line`; preenchimento em gradiente `linear-gradient(90deg, berry, honey)`, transição `cubic-bezier(.2,.8,.2,1)`.

### Card de etapa (`.agent`)

Número grande serifado (Fraunces) à esquerda, nome (Fraunces 600) + meta, um **chip de motor** e um **selo de status** (Courier Prime) no canto. Estados via `data-state`:

- `pendente`: borda **tracejada**, fundo transparente, número em `line`
- `rodando`: borda framboesa, fundo `#FFF7F2`, **glow pulsante**, número framboesa, selo framboesa "no forno", spinner
- `concluido`: número em **mel**, selo `berry-soft` com prefixo `✓`, meta com resumo + duração (mono)
- `erro`: borda `berry-deep`, selo vermelho-claro

### Chip de motor (`.engine`) — transparência da LLM

Cada card mostra **qual modelo de LLM aquele agente está usando** (`motor: <modelo>`), preenchido a partir do campo `modelo` dos eventos do pipeline (ex.: `gpt-4o-mini` no modo live, `mock (offline)` quando não há LLM). É uma pílula mono discreta (`paper-2` + fio `line-soft`) com um **ponto indicador** (`.eng-dot`): cinza em repouso, framboesa **piscando**quando o agente está rodando, mel quando concluído. O modelo em uso também aparece globalmente no **selo de modo** da nav e em cada resultado na sidebar (`.res-eng`, `⚙ <modelo>`).

### Sidebar de resultados

Painel `card`. Cada resultado (`.res`) tem borda esquerda framboesa, título em Fraunces, resumo em ink-soft e um `<details>` com o JSON cru (Courier Prime, fundo `paper`).

### Receita finalizada — teaser + modal

Ao final do pipeline a receita **não** é renderizada inline na sidebar; em vez disso abre um **modal** dedicado, mais formatado e completo. A sidebar guarda apenas um **teaser**(`.recipe-teaser`) — cartão vintage compacto (borda dupla, fita, leve rotação) com o título e um botão **"Abrir receita ↗"** que reabre o modal a qualquer momento.

**Modal (**`.modal-overlay` **/** `.modal`**)**

- **Overlay**: tela cheia, `rgba(42,24,18,.55)` + `backdrop-filter: blur(5px)`, fade-in. Fecha ao clicar fora, no **✕**, no botão "Fechar" ou com **Esc**. Trava o scroll do body enquanto aberto.
- **Diálogo**: cartão creme `min(800px, 100%)`, `max-height: 90vh`, **borda dupla** (framboesa + anel `berry-soft`), **fita adesiva** no topo, animação `pop` (sobe + escala). Conteúdo em `.modal-scroll` com rolagem.
- **Conteúdo rico** (agrega TODO o contexto do pipeline, não só o cartão básico):
  - Kicker `✦ Receita finalizada ✦`, título grande (Fraunces), e o **pedido original** em itálico.
  - **Faixa de stats** (`.stat-box`): porções, preparo, forno, total, dificuldade e **motor (modelo)**.
  - **Duas colunas**: Ingredientes (`ul.dots`, marcador mel) e Modo de preparo (`ol.steps`, algarismos itálicos framboesa).
  - **Plano de compras** agrupado por categoria; **Verificação** (avisos/ajustes, callout framboesa); **Restrições & substituições** (de → para, alérgenos, callout mel); **Dicas da casa**.
  - **Rodapé** com "Imprimir" (`window.print()`) e "Fechar".
- Em telas &lt; 620px as duas colunas empilham.

## Motion

- **Entrada escalonada** (`rise`): cards sobem com fade; `animation-delay` = índice × 50ms.
- **Glow** (etapa ativa): anel framboesa pulsando 1,4s.
- **Spinner**: rotação framboesa 0,7s.
- **Blink** (`.eng-dot`): ponto do chip de motor piscando enquanto o agente roda.
- **Modal**: overlay com `fade` (.25s) e diálogo com `pop` (.35s — sobe + escala).
- **Progresso/hover**: transições suaves com `cubic-bezier(.2,.8,.2,1)`.
- **Acessibilidade**: `@media (prefers-reduced-motion: reduce)` desliga todas as animações/transições.

## Do's & Don'ts

### Do

- Use **framboesa** como único acento forte; **mel** para detalhes (fita, marcadores, número concluído).
- Mantenha o **grão de papel** e os fundos creme — é o que dá a textura de caderno.
- Use **Fraunces itálico** para ênfase e **Courier Prime maiúsculo** para etiquetas funcionais.
- Preserve os detalhes táteis: fita adesiva, cartões inclinados, selo de cera, borda dupla na receita.
- Sombras sempre quentes (base `rgba(43,26,17,...)` ou framboesa).

### Don't

- Não volte para fontes/layouts genéricos (Inter, Roboto, system, grids previsíveis).
- Não introduza tons frios (azul, teal, roxo) — quebram a paleta quente.
- Não use cinza neutro em sombras ou textos; tudo tende ao marrom/espresso.
- Não endireite os cartões no desktop (a leve rotação é assinatura) — só em telas estreitas.
- Não use emoji em excesso; aqui eles entram pequenos e discretos (ícone da etapa em opacidade reduzida).

## Responsive

| Largura | Mudanças |
| --- | --- |
| ≥ 980px | Hero 2 colunas; workspace pipeline + sidebar 390px; cartões inclinados |
| &lt; 980px | Hero e workspace em 1 coluna; ficha de pedido **sem rotação**; sidebar deixa de ser sticky |
| &lt; 560px | Pipeline em 1 coluna; campos de porções/restrições empilhados |

## Known Gaps

- Sem dark mode definido (a estética é nativamente clara/papel).
- Estados de validação de formulário (erro/sucesso por campo) não especificados.
- Fraunces/Newsreader dependem do Google Fonts; offline caem para `Georgia, serif`.