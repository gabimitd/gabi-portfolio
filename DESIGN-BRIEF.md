# Design Brief — Gabi Landing Page

## O problema com a versão atual
O design atual é tecnicamente funcional mas **genérico demais** — parece qualquer landing page de startup SaaS de 2023: fundo escuro, orbs de gradiente roxo, grid de cards, fonte Syne. Não tem personalidade própria. Não parece a Gabi, parece um template.

---

## Quem é a Gabi

Desenvolvedora e engenheira mecânica — a pessoa rara que consegue depurar uma API **e** calcular se um suporte vai aguentar a carga. É técnica, direta, criativa. Tem senso de humor, não leva as coisas mais a sério do que precisa, mas entrega trabalho de qualidade.

**Palavra-chave de personalidade:** Competente sem ser chata. Elegante sem ser fria. Divertida sem ser brega.

---

## Direção criativa desejada

### Sentimento geral
Pensa numa revista de design europeia dos anos 90 misturada com um portfólio de engenheira moderna. Não é "dark SaaS". É **editorial, pessoal, com caráter**.

Referências de mood:
- Portfólios de design gráfico independentes (Brutalist mas refinado)
- Revistas técnicas com layout arrojado
- Agências criativas pequenas com voz própria (não corporativo)

### Paleta de cores
**Abandonar** o roxo-escuro genérico. Explorar algo inesperado:

**Opção A — Off-white editorial:**
- Background: `#F5F0E8` (creme quente, papel envelhecido)
- Texto: `#1A1A1A` (quase preto)
- Acento 1: `#E84B3A` (vermelho vivo — energia, precisão)
- Acento 2: `#2D5BE3` (azul elétrico — tech)
- Superfície: `#EDEAE0`

**Opção B — Verde industrial:**
- Background: `#0D1F0F` (verde floresta escuro)
- Texto: `#E8F5E9`
- Acento: `#A8FF3E` (verde lima neon — como telas de terminal antigas)
- Secundário: `#FF6B35` (laranja mecânico)

**Opção C — Mono com pop:**
- Background: `#F8F8F8` (branco sujo)
- Texto: `#0A0A0A`
- Único acento: `#FF3B00` (laranja-vermelho)
- Tudo mais: escalas de cinza

### Tipografia
Trocar as fontes genéricas por algo com mais caráter:

- **Heading:** `Space Grotesk` ou `DM Serif Display` (contraste entre geométrico e serif cria tensão interessante)
- **Body:** `DM Mono` ou `IBM Plex Mono` — usar fonte mono no corpo de texto é uma assinatura de engenheira, não clichê se bem aplicado
- **Acento/Labels:** `Space Mono` em caps com muito letter-spacing

Hierarquia intencionalmente quebrada: um título gigante (12vw+) que sai da margem, números grandes como decoração, mix de pesos extremos.

### Layout
**Abandonar** o grid de 3 colunas simétricas. Ir para:

- Layout assimétrico: texto grande à esquerda, elemento visual à direita em posição inesperada
- Linhas horizontais finas como divisores (estilo editorial/zine)
- Números de seção como elemento tipográfico gigante (01, 02, 03 em 20vw, quase transparentes)
- Texto que **sangra** para fora do container (break out of the grid)
- Espaço negativo generoso — não encher tudo

### Animações (estas sim, com personalidade)

**Trocar** os fades genéricos por:

1. **Hero text scramble** — o título faz um efeito de embaralhamento de letras (tipo matrix decode) antes de revelar o texto final
2. **Cursor customizado** — um cursor que muda de shape dependendo da seção (engrenagem nas seções de mecânica, código `</>` nas de software)
3. **Scroll horizontal para work section** — em vez de grid vertical, os projetos deslizam horizontalmente enquanto o usuário scrolla verticalmente (scroll-linked horizontal)
4. **Magnetic buttons** — os botões CTA se movem levemente em direção ao cursor quando este se aproxima
5. **SVG path draw-on** — um desenho técnico/blueprint (linhas de engenharia, círculos, cotas) vai sendo desenhado enquanto o usuário scrolla pelo hero
6. **Noise texture** — um grain sutil animado sobre o background (dá profundidade, retira o aspecto "flat e genérico")
7. **Text clip reveal** — seção de serviços: o texto fica mascarado por uma forma que vai abrindo como uma tampa sendo levantada
8. **Counter com easing** — se houver números (anos de exp, projetos, etc.), eles contam com easing orgânico ao entrar na viewport
9. **Parallax de verdade** — não só translate Y simples. Camadas com velocidades e rotações diferentes criando profundidade real

### Seções e conteúdo (revisado)

#### 1. Hero
- Layout: assimétrico. Nome grande à esquerda-baixo, descrição minimalista no canto oposto
- Background: não blob — desenho técnico animado (linhas de blueprint, cotas, vistas ortogonais) que vai sendo "construído"
- CTA único, não dois botões — um link grande sublinhado, estilo editorial
- Sem navbar padrão: logo no canto, links flutuantes laterais (vertical, rotacionados 90°)

#### 2. Sobre / Manifesto (antes dos serviços)
- Um parágrafo longo, bem escrito, estilo carta
- Tipografia grande, com destaque em palavras-chave usando cor ou itálico
- Sem box, sem card — texto solto no espaço

#### 3. Serviços
- Lista simples com número + título + linha horizontal
- Hover: a linha se expande, o texto de detalhe aparece abaixo com animação de altura
- Sem cards, sem ícones de emoji — clean e editorial

#### 4. Projetos (Work)
- Scroll horizontal linked ao scroll vertical
- Cada projeto: imagem/screenshot à esquerda (ou ilustração abstrata), texto à direita
- Tag com tipo (Software / Mecânica / Integração) como único elemento colorido

#### 5. CTA final
- Gigante. O endereço de email em tipografia enorme
- Fundo invertido (claro se o resto for escuro)
- Hover no email: animação de embaralhamento antes de abrir o mailto

---

## O que NÃO fazer

- Sem gradientes de blob roxo/azul genéricos
- Sem grid de 3 cards simétricos como "benefícios"
- Sem ícones de emoji como visual principal
- Sem animações de fade-in-up em tudo
- Sem "glass morphism" transparente
- Sem bordas arredondadas excessivas (máximo 4px — ou zero)
- Sem efeito de "partículas voando" no fundo
- Sem dark mode como único tema (escolha um e vai fundo)

---

## Entregável esperado

Um arquivo `index.html` único, self-contained, que:
- Tem uma identidade visual forte e recognoscível
- Parece um portfólio de uma pessoa real, não um template
- As animações servem ao conteúdo, não são decoração vazia
- Funciona offline, sem build step
- Responsivo (mobile first no breakpoint 375px)
