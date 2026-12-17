# Harness de Prompts de Imagem — Consistência Visual

**Finalidade:** Modelo de prompt reutilizável para garantir que qualquer modelo gerador de imagem (Imagen 3, DALL-E, Midjourney, Flux) reproduza **exatamente o mesmo personagem, mascote, estilo e diagramação tipográfica** em todas as edições.

---

## 1. A Fórmula Canônica do Harness

Todo prompt de capa de edição (16:9) deve ser montado concatenando os blocos abaixo:

```text
[BLOCO 1: FORMATO E ENQUADRAMENTO]
A 16:9 cinematic cover illustration for a light novel tech series.

[BLOCO 2: O PROTAGONISTA CANÔNICO]
The main character is a charismatic 40-year-old male engineer adventurer with short messy dark brown hair, neat light stubble beard, and brass technical engineering goggles perched up on his forehead. He wears a rugged medieval craftsman leather apron and sturdy traveler vest over a rustic tunic. He has an oversized leather backpack integrated with vintage server hardware, coiled blue ethernet cables, and diagnostic tools.

[BLOCO 3: O FAMILIAR DE IA]
Beside him hovers a small spherical AI familiar with an antique brass chassis, glowing cyan core, tiny translucent holographic fairy wings, and a curved digital visor screen displaying a humorous glowing emoticon.

[BLOCO 4: A CENA E O PARADOXO ESPECÍFICO DA EDIÇÃO]
{INSERIR AQUI A CENA DA HISTÓRIA: ex: em pé no topo da escadaria da masmorra / forjando na bigorna / depurando terminal}

[BLOCO 5: TIPOGRAFIA E TEXTOS DA CAPA]
In a clean, stylish typographic layout in the negative space:
At the top in small neat letters: 'REENCARNEI NO REINO DOS AGENTES • EDIÇÃO #{NN}'
Main bold prominent title: '{TITULO EM MAIÚSCULAS}'
Subheading: '{GANCHO DE LEITURA CURTO}'

[BLOCO 6: ILUMINAÇÃO E ESTILO GRÁFICO]
High-end anime isekai digital art style with rich textures and polished painting. Dynamic dual lighting: warm fiery forge embers and torchlight contrasting against brilliant neon cyan and blue electrical circuit glow. High contrast, sharp focus, perfectly readable typography, premium tech magazine cover aesthetic.
```

---

## 2. Parâmetros Negativos Padrão
Para evitar deformações e inconsistências:
`deformed hands, distorted face, extra limbs, modern business suit, generic wizard hat, messy unreadable typography, blur, artifacting`.

