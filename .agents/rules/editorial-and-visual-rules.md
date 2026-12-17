# Diretrizes Editoriais e Visuais do Projeto

Esta regra estende as diretrizes do `AGENTS.md`, do agente `editorial` do AIOX e do Design System canônico em `registro da autoridade/design-system/`.

---

## 1. Chamadas de Redes Sociais (LinkedIn)

- **Nunca resumir:** Arquivos `chamada-linkedin.md` jamais devem ser resumos, sinopses executivas ou listas ponto a ponto dos fatos do artigo.
- **Texto independente e magnético:** Construa uma reflexão autoral original sobre a dor prática, o paradoxo ou o choque de realidade enfrentado, gerando curiosidade visceral para direcionar o leitor ao artigo completo via CTA claro.
- **Invariantes para Posts de Feed no LinkedIn:**
  - **Teto Absoluto:** 3.000 caracteres com espaços.
  - **Faixa Recomendada:** 2.500 a 2.800 caracteres (margem de segurança contra truncamento).
  - **Gancho Inicial:** Até 140 caracteres (visível antes do botão "...ver mais" no feed mobile).

---

## 2. Direção de Arte, Design System 3D e Prompts de Imagem

- **Estilo Canônico Unificado: Animação 3D Estilizada (Pixar / DreamWorks / Octane Render 3D):**
  - Todas as ilustrações do projeto (Jornada do Herói e Bastidores Reais) adotam renderização 3D dimensional com iluminação global suave, texturas táteis de couro/metal e profundidade cinematográfica, eliminando traços 2D/anime planos genéricos.
  
- **Model Sheets 3D Canônicos Obrigatórios:**
  - Toda nova geração deve consultar e herdar obrigatoriamente as âncoras fisionômicas salvas em `registro da autoridade/design-system/modelos-3d/`:
    1. `modelo-aventura-turnaround.jpg`: Protagonista de corpo inteiro em estilo 3D (óculos de latão repousados na testa, avental de artesão em couro com fivelas sobre túnica rústica, mochila com mini-rack de servidores e LEDs acesos, cabos azuis RJ45 e multímetro amarelo no cinto).
    2. `modelo-casa-turnaround.jpg`: Protagonista em roupa casual de casa (camisa flanela xadrez aberta sobre camiseta cinza, jeans, pés descalços/meias, acompanhado carinhosamente por seus furões de estimação).
    3. `modelo-robo-agent-ai.jpg`: O robô "Agent AI" (esfera de latão/ouro polido com asas holográficas translúcidas em ciano elétrico, anéis de propulsão e visor OLED preto com emoticons luminosos: `^‿^`, `^_-`, `-_-`, `o_o`).

- **O Robozinho "Agent AI" como Presença Permanente:**
  - O robô esférico dourado com asas azuis é o co-protagonista oficial da jornada e deve estar sempre presente ao lado do protagonista ou inspecionando sistemas e projetando hologramas.

- **Padrão de Capas Editoriais (Tech Cover Card — 16:9):**
  - Capas de artigos e edições da newsletter devem conter tipografia embutida em área de respiro (safe zone):
    - Selo superior: `REENCARNEI NO REINO DOS AGENTES • EDIÇÃO #XX`
    - Título principal em caixa alta e peso bold.
    - Subtítulo / Gancho provocativo (resumindo o paradoxo técnico ou a dor do artigo).

- **Geração de Imagens Prontas:**
  - Sempre que for solicitada uma publicação com imagem, além de criar o `prompt-imagem.md`, deve-se acionar o subagente `image-generator` para renderizar a imagem e salvá-la em formato `.jpg` na própria pasta da publicação.

- **Regra de Imagem Única por Edição (Eficiência de Acervo):**
  - Para Artigos e Edições de Newsletter, **produz-se apenas uma única imagem oficial em 16:9** (`capa-edicao-NN.jpg`). O fluxo de publicação do LinkedIn já gera automaticamente a postagem de feed com o card social embutido aproveitando a imagem de capa. Não se criam imagens duplicadas (quadradas ou stubs) para artigos que já possuem capa 16:9.
  - Imagens quadradas (1:1) são reservadas estritamente para:
    1. A Logo oficial da Newsletter (`logo-newsletter.jpg`).
    2. Posts nativos de feed sem artigo associado (ex: anúncios curtos de produto ou humor).

---

## 3. Governança e Restrições de Newsletters no LinkedIn

- **Descrição da Newsletter:** Teto estrito de **120 caracteres** no formulário do LinkedIn (redigir sempre opções entre 85 e 95 caracteres para leitura limpa sem corte).
- **Logo da Newsletter (1:1):** Emblema circular metálico de ferro forjado e titânio com rebites, contendo o protagonista 3D, o robô dourado, a placa PCB com chip de IA e os textos em relevo mecânico na borda: `REENCARNEI NO REINO DOS AGENTES` (topo) e `AGENTIC AI ENGINEER` (base).
- **Fluxo de Edições:** Criar e publicar sempre como nova edição dentro da newsletter para disparar a notificação push e e-mail para 100% da rede de conexões. Não é possível vincular artigos avulsos retroativamente.
