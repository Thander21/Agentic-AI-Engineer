# CAP-00 — Setup, IDE, Harness, Git e Loops: A Infraestrutura do Engenheiro Agêntico

**ID:** CAP-00  
**Parte:** 0 — O Setup do Engenheiro Agêntico  
**Natureza:** Capítulo Técnico do Grimório de Engenharia (Referência Conceitual e Arquitetural)  
**Mapa de Estudos:** [MAPA_DE_ESTUDOS.md](../MAPA_DE_ESTUDOS.md) · **Visão Geral:** [README de Estudos](../README.md)

---

## 0. A Confusão é o Primeiro Passo para o Conhecimento

Antes de iniciar a leitura técnica deste capítulo — e de todo este compendium —, é necessário estabelecer uma regra fundamental de sobrevivência intelectual na engenharia de software: **sentir confusão diante de um conceito novo não é um defeito do estudante; é o sinal exato de que a fronteira do conhecimento atual foi alcançada.**

Muitos profissionais abandonam o estudo de arquitetura de sistemas, compiladores, protocolos ou engenharia agêntica porque esbarram em um parágrafo denso, encontram três siglas desconhecidas e concluem precipitadamente que _"isso é avançado demais"_. Na engenharia real, ninguém nasce sabendo o que é um _ descritor de arquivo_, uma chamada _JSON-RPC_, uma árvore _Merkle_ do Git ou uma matriz de atenção. A diferença entre o iniciante paralisado e o engenheiro sênior não é a ausência de dúvidas, mas o protocolo mental acionado quando a dúvida aparece:

```
[ Encontrei algo que não sei ] ➔ [ Não paro / Não pulo no escuro ] ➔ [ Pesquiso a peça isolada ] ➔ [ Pratico / Testo ] ➔ [ Continuo ]
```

### A Filosofia do "Aprendendo a Aprender"

Este compendium foi construído como um **Grimório de Engenharia**: ele organiza o mapa do território, conecta as peças de ponta a ponta e aprofunda nos mecanismos que cursos superficiais costumam esconder. Contudo, **um livro é apenas uma das milhões de formas existentes de explicar um mesmo fenômeno**.

Se uma explicação neste texto parecer abstrata na primeira leitura, aplique o método discutido por **Fábio Akita** em seu vídeo fundamental [_"Aprendendo a Aprender"_ (Canal Akitando no YouTube)](https://www.youtube.com/results?search_query=fabio+akita+aprendendo+a+aprender):

1. **Desconstrua a caixa-preta:** Não tente decorar um comando mágico. Pergunte _o que_ aquele comando altera no disco, na memória ou na rede.
2. **Use múltiplas lentes:** Se a definição formal de um protocolo não ficou clara no texto, abra o terminal, peça para uma IA explicar com outra analogia, procure um diagrama visual, leia a documentação oficial ou assista a uma demonstração prática.
3. **A leitura sem prática é ilusão de competência:** Conceitos de engenharia só se consolidam no cérebro quando passam pelos dedos. Ao ler sobre um arquivo de configuração, um _hook_ ou um comando `git worktree`, abra um repositório de testes e execute o comando. Quebre o ambiente propositalmente para ver a mensagem de erro real.

---

### Vocabulário de Nivelamento: Palavras e Conceitos de Base

Para que a leitura das próximas seções flua sem tropeços, a lista abaixo traduz de forma direta os termos fundamentais da computação e da inteligência artificial que serão utilizados como tijolos básicos ao longo deste capítulo. Caso algum destes termos seja novo para você, consulte esta seção sempre que necessário:

- **LLM (_Large Language Model_ / Grande Modelo de Linguagem):** Um programa estatístico de inteligência artificial (como Claude, GPT ou Gemini) treinado em trilhões de palavras e linhas de código. Na sua essência matemática, um LLM não "pensa" como um humano: ele recebe uma sequência de texto de entrada e calcula qual é o próximo pedaço de texto mais provável para continuar aquela sequência.
- **Token:** A unidade mínima de texto que o LLM processa. Um token não é exatamente uma palavra inteira; equivale, em média, a cerca de 3 ou 4 caracteres (ou três quartos de uma palavra em inglês/português). Cerca de `1.000 tokens` correspondem a aproximadamente `750 palavras` ou `3 a 4 KB` de código-fonte.
- **Estocástico (Probabilístico) vs. Determinístico:**
  - **Determinístico:** Um sistema onde a mesma entrada produz **sempre** exatamente a mesma saída, 100% das vezes, seguindo regras lógicas fixas (ex.: uma calculadora somando `2 + 2 = 4`, um compilador ou um script de validação).
  - **Estocástico (Probabilístico):** Um sistema que envolve distribuição de probabilidades e sorteio estatístico. Se você fizer a mesma pergunta duas vezes a um LLM, ele pode escolher palavras diferentes ou estruturar o código de outra maneira.
- **Runtime (Ambiente de Execução):** O motor e o conjunto de bibliotecas que permitem que um programa escrito em determinada linguagem (Node.js para JavaScript, JVM para Java, Dart VM para Flutter/Dart, CLR para .NET) realmente execute instruções na máquina.
- **Processo, Fluxos Padrão (`stdin`, `stdout`, `stderr`) e `Exit Code`:** Quando um comando roda no terminal, o Sistema Operacional cria um **processo**. Todo processo possui três canais básicos de comunicação em texto e um código final de encerramento:
  - `stdin` (_Standard Input_): O canal por onde o programa recebe dados de entrada.
  - `stdout` (_Standard Output_): O canal onde o programa imprime seu resultado normal.
  - `stderr` (_Standard Error_): O canal separado onde o programa imprime mensagens de erro ou falha.
  - `Exit Code` (Código de Saída): Um número inteiro retornado pelo programa ao Sistema Operacional quando ele termina de rodar. Por convenção universal, **`0` significa Sucesso Absoluto**, enquanto **qualquer número diferente de zero (`1`, `2`, etc.) significa que ocorreu um Erro ou Bloqueio**.
- **Análise Estática e Linter:** Ferramentas que leem o texto do código-fonte em busca de erros de sintaxe, variáveis inexistentes, tipos incompatíveis ou violações de estilo **sem precisar executar o programa** (ex.: `eslint`, `dart analyze`, `ruff`, `cargo check`).
- **Formatos de Dados e Contratos (`JSON`, `YAML`, `Markdown` e `Schema`):**
  - **Markdown (`.md`):** Formato de texto simples com marcações leves (como `#` para títulos e `*` para listas), ideal para leitura tanto por humanos quanto por LLMs.
  - **JSON e YAML:** Formatos padronizados para representar dados estruturados em pares de `chave: valor` e listas, usados para configurações e troca de mensagens entre sistemas.
  - **Schema (`JSON Schema` / `XSD`):** Uma "planta baixa" formal que define quais campos um arquivo JSON ou XML é obrigado a ter, quais são os tipos de dados permitidos (texto, número, data) e quais valores são inválidos.
- **JSON-RPC 2.0:** Um protocolo leve de comunicação onde um programa pede para outro programa executar uma função enviando um pequeno texto JSON com três informações: o nome do método (`method`), os parâmetros (`params`) e um identificador (`id`), recebendo de volta um JSON com o resultado (`result`) ou o erro (`error`).
- **Anatomia Básica do Git (`Working Tree`, `Index`, `HEAD` e `Hash`):**
  - **Working Tree (Árvore de Trabalho):** As pastas e arquivos visíveis no seu disco rígido onde você (ou o agente) edita o código.
  - **Index (Staging Area):** A "sala de espera" do Git onde são preparados os arquivos que entrarão na próxima gravação (_commit_).
  - **HEAD:** Um ponteiro que indica em qual versão (_commit_ ou _branch_) do histórico o seu diretório atual está posicionado neste exato momento.
  - **Hash SHA-1 / SHA-256:** Uma impressão digital criptográfica única (ex.: `a3f5c9...`) calculada matematicamente a partir do conteúdo exato de um arquivo ou conjunto de arquivos. Se uma única vírgula mudar no código, o hash muda completamente.
- **Escopo, Mock e Teste Tautológico (Placebo):**
  - **Escopo:** A fronteira exata do que deve (e do que **não** deve) ser alterado em uma tarefa.
  - **Mock (Dublê de Teste):** Um objeto falso usado durante um teste para simular uma peça externa lenta ou complexa (como um banco de dados ou uma API de pagamento).
  - **Teste Tautológico ("Placebo Verde"):** Um teste mal construído que valida uma verdade óbvia ou testa apenas o próprio _mock_ que acabou de criar, passando com sinal verde sem testar se o código real do sistema funciona.
- **A Tríade SDD, BDD e TDD:**
  - **SDD (_Spec-Driven Development_):** Desenvolvimento Guiado por Especificação. Nenhuma linha de código é escrita antes de existir um documento técnico definindo o escopo, os contratos e os arquivos afetados.
  - **BDD (_Behavior-Driven Development_):** Especificação do comportamento esperado do sistema usando cenários determinísticos na linguagem de negócio: **`DADO`** _(um estado inicial)_ ➔ **`QUANDO`** _(uma ação ocorre)_ ➔ **`ENTÃO`** _(este resultado observável deve acontecer)_.
  - **TDD (_Test-Driven Development_):** Ciclo disciplinado em três passos: **1. RED** (escreve-se o teste automatizado primeiro e confirma-se que ele **falha**, pois a funcionalidade ainda não existe) ➔ **2. GREEN** (escreve-se o código mínimo para fazer o teste **passar**) ➔ **3. REFACTOR** (limpa-se e melhora-se o código mantendo os testes verdes).

Com essas ferramentas conceituais na bancada, podemos adentrar a engenharia do capítulo.

---

## 1. Fundamentação e Problema de Engenharia: O Acoplamento Estocástico-Determinístico

A introdução de Grandes Modelos de Linguagem (LLMs) na construção de software alterou a natureza fundamental do ambiente de desenvolvimento. Na engenharia tradicional, todas as ferramentas de suporte à programação — compiladores, analisadores estáticos, sistemas de controle de versão e executores de teste — são **máquinas de estado determinísticas**. Dado um estado de entrada $E$, uma função de transformação $f(E)$ produz invariavelmente o mesmo estado de saída $S$.

Um LLM, por outro lado, é um **motor autorregressivo estocástico**. Dada uma sequência de tokens de contexto $C = (t_1, t_2, \dots, t_n)$, o modelo calcula uma distribuição de probabilidade condicional para prever o próximo token $t_{n+1}$:

$$P(t_{n+1} \mid t_1, t_2, \dots, t_n)$$

Quando um desenvolvedor utiliza uma IA apenas por meio de uma interface de bate-papo (_chat_) solta ou sem restrições arquiteturais no repositório, ele está tentando construir sistemas determinísticos (que exigem precisão sintática, integridade referencial e conformidade de regras de negócio) operando diretamente sobre um gerador probabilístico sem malha de controle.

### 1.1. Como um Agente de Código Realmente Funciona por Baixo do Capô (_The Agentic Loop_)

Um erro conceitual comum é imaginar que o modelo de IA "entra na pasta do projeto, abre arquivos e roda comandos no terminal". Fisicamente, **o LLM é um modelo matemático isolado em um servidor (ou GPU) que apenas recebe texto e devolve texto**. Quem interage com o computador real é o **Host / Harness** (a IDE agêntica ou CLI, como Claude Code, Antigravity ou Cursor).

O que transforma um simples LLM em um **Agente** é um laço de repetição (_while loop_) controlado pelo _Host_, combinando geração de texto estruturado (_Tool Calling_) com execução no Sistema Operacional:

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Engenheiro (Humano)
    participant Host as Host / Harness (IDE / CLI)
    participant Guard as Hooks & Guards (Máquina)
    participant OS as Sistema Operacional / MCP
    participant LLM as Modelo (LLM API)

    Dev->>Host: Envia Prompt / Especificação da Tarefa
    Host->>Host: Monta Contexto (System Prompt + AGENTS.md + Schemas de Tools + Prompt)

    loop Laço Agêntico (Enquanto o LLM emitir chamadas de ferramenta)
        Host->>LLM: Envia janela de contexto atual (HTTP/JSON)
        LLM-->>Host: Retorna raciocínio + Intenção de Tool Call (ex: edit_file ou run_command)
        Host->>Guard: Intercepta em PreToolUse (Valida permissões, caminhos e regras)
        alt Bloqueado pelo Guard (Exit Code != 0)
            Guard-->>Host: Retorna erro determinístico (stderr)
            Host->>Host: Anexa erro de bloqueio ao histórico da conversa
        else Autorizado pelo Guard (Exit Code == 0)
            Guard->>OS: Executa a ação real no disco, terminal ou servidor MCP
            OS-->>Host: Captura stdout, stderr e exit code
            Host->>Guard: Dispara PostToolUse (ex: linter rápido / formatação)
            Host->>Host: Anexa resultado da ferramenta (tool_result) à janela de contexto
        end
    end

    LLM-->>Host: Emite resposta final em texto (sem novas Tool Calls)
    Host-->>Dev: Exibe resultado consolidado e aguarda revisão humana
```

Em termos de engenharia de software, esse ciclo pode ser representado pelo seguinte pseudocódigo estrutural dentro da IDE:

```python
def execute_agentic_turn(user_prompt, harness_config, conversation_history):
    # 1. Montagem da janela de contexto inicial da rodada
    context = build_context_window(
        system_prompt=harness_config.system_prompt,
        core_rules=harness_config.load_always_on_rules(), # ex: AGENTS.md
        tool_schemas=harness_config.get_active_tool_schemas(),
        history=conversation_history,
        new_message=user_prompt
    )

    while True:
        # 2. Inferência estocástica no modelo
        response = llm_api.generate(context)
        context.append(response)

        # Se o modelo não pediu nenhuma ferramenta, o turno terminou
        if not response.has_tool_calls():
            return response.text

        # 3. Processamento determinístico de cada ferramenta solicitada
        for tool_call in response.tool_calls:
            # Interceptação Pré-Execução (PreToolUse Hook / Permission Guard)
            pre_check = harness_config.run_pre_hooks(tool_call)
            if pre_check.exit_code != 0:
                # O erro da trava vira feedback na memória do modelo
                context.append_tool_result(
                    tool_call.id,
                    status="BLOCKED_BY_GUARD",
                    output=pre_check.stderr
                )
                continue

            # Execução física no Sistema Operacional ou Servidor MCP
            raw_result = os_or_mcp_runtime.execute(tool_call.name, tool_call.arguments)

            # Interceptação Pós-Execução (PostToolUse Hook)
            post_check = harness_config.run_post_hooks(tool_call, raw_result)

            # Alimenta a observação de volta na janela de contexto
            context.append_tool_result(
                tool_call.id,
                status="SUCCESS" if raw_result.exit_code == 0 else "ERROR",
                output=raw_result.stdout + "\n" + raw_result.stderr + "\n" + post_check.output
            )
```

### 1.2. Os Quatro Modos de Falha em Projetos Reais

Quando um repositório cresce além de poucos arquivos isolados e passa a conter dezenas de módulos, regras de domínio acopladas e estados compartilhados, operar esse laço agêntico sem engenharia de contenção produz quatro patologias clássicas:

1. **Regressão Silenciosa por Efeito Colateral:** Ao editar uma função em um módulo de serviço, o modelo reescreve métodos adjacentes que já funcionavam ou remove validações de borda que julgou estatisticamente "desnecessárias" para o caso principal.
2. **Mutação Cosmética e Invasão de Escopo:** Solicitado a ajustar uma regra de cálculo em uma tela, o agente decide simultaneamente alterar o layout visual, trocar componentes de interface, renomear variáveis públicas ou reformatar arquivos inteiros não relacionados à demanda.
3. **Alucinação Arquitetural e de Infraestrutura:** Sem visibilidade direta sobre o esquema real do banco de dados ou sobre as convenções do projeto, o agente inventa tabelas, cria pastas fora do padrão arquitetural (ex.: misturando acesso direto a banco dentro da camada de apresentação) ou adiciona pacotes externos redundantes.
4. **Complacência de Verificação (Viés de Autoaprovação):** Quando instruído a "criar o código e os testes", o mesmo agente que cometeu um erro de lógica na implementação escreve um teste viciado (frequentemente utilizando _mocks_ que retornam a própria constante esperada) e declara a tarefa como concluída com sucesso.

---

## 2. Modelo Mental e Arquitetura Interna: Janela de Contexto, Atenção e Cache

Para projetar uma infraestrutura agêntica que neutralize os quatro modos de falha acima, o engenheiro precisa compreender a física computacional da **Janela de Contexto (_Context Window_)**.

### 2.1. A Anatomia em Camadas da Janela de Contexto

A janela de contexto funciona como a **memória de trabalho (RAM)** do modelo durante uma tarefa. Tudo o que o LLM sabe sobre o projeto naquele instante precisa estar serializado como uma sequência linear de tokens dentro dessa janela.

```
┌──────────────────────────────────────────────────────────────────────────┐
│ CAMADA 1: System Prompt da IDE / CLI (~2 KB a 5 KB)                      │ ◄── Prefixo Estático
├──────────────────────────────────────────────────────────────────────────┤     (Cacheável no
│ CAMADA 2: Schemas JSON de Ferramentas Nativas e MCP (~3 KB a 25+ KB)     │      KV Cache)
├──────────────────────────────────────────────────────────────────────────┤
│ CAMADA 3: Constituição e Regras Globais - AGENTS.md (~5 KB a 10 KB)      │
├──────────────────────────────────────────────────────────────────────────┤
│ CAMADA 4: Catálogo de Metadados de Skills (apenas name + description)    │
╞══════════════════════════════════════════════════════════════════════════╡ ◄── Fronteira Dinâmica
│ CAMADA 5: Histórico de Mensagens + Chamadas de Ferramentas Anteriores    │
├──────────────────────────────────────────────────────────────────────────┤
│ CAMADA 6: Conteúdo de Arquivos Lidos, Diffs e Saídas de Terminal         │ ◄── Zona de Alto Ruído
├──────────────────────────────────────────────────────────────────────────┤     (Cresce a cada loop)
│ CAMADA 7: Skills Ativadas sob Demanda + Path Rules da Pasta Atual        │
├──────────────────────────────────────────────────────────────────────────┤
│ CAMADA 8: Instrução / Tarefa Imediata doTurno Atual                     │ ◄── Alta Atenção Recente
└──────────────────────────────────────────────────────────────────────────┘
```

### 2.2. Mecanismo de Atenção, _Lost in the Middle_ e Deriva de Contexto (_Context Drift_)

Nos modelos baseados na arquitetura _Transformer_, cada token na janela de contexto relaciona-se com os tokens anteriores por meio do mecanismo de **Autoatenção (_Self-Attention_)**:

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$

Como a operação $\text{softmax}$ normaliza os pesos de atenção para que a soma total seja igual a $1.0$, **a atenção do modelo é um recurso de soma zero**. Na prática, isso gera duas consequências diretas para a engenharia de software:

1. **O Fenômeno _Lost in the Middle_ (Perdido no Meio):** Estudos empíricos sobre LLMs demonstram que a curva de recuperação de informações na janela de contexto tem formato de **"U"**. O modelo atribui alto peso aos tokens no **início absoluto** do prompt (_Primacy Bias_) e aos tokens no **final imediato** da janela (_Recency Bias_), mas sofre queda severa de precisão para instruções soterradas no meio de dezenas de milhares de tokens de histórico.
2. **Deriva de Contexto (_Context Drift_):** Quando o agente executa 15 chamadas seguidas de leitura de arquivos e recebe _stacktraces_ gigantescos de erros do compilador na Camada 6, esses milhares de tokens recentes dominam o denominador da atenção. As regras arquiteturais da Camada 3 (`AGENTS.md`) perdem peso estatístico relativo, fazendo o agente "esquecer" restrições de escopo e entrar em modo de tentativa-e-erro cego para calar o erro do terminal.

### 2.3. _KV Cache_ (_Prefix Caching_) e o Orçamento de Contexto

Durante a inferência, os provedores de LLM armazenam em memória de alta velocidade as matrizes de Chaves (_Keys_) e Valores (_Values_) já calculadas para o início estático do prompt — técnica conhecida como **KV Cache** ou **Prompt Caching**.

- Se as **Camadas 1 a 4** permanecerem idênticas entre uma chamada e outra do loop agêntico, o modelo não precisa recalcular o início da janela: a latência cai em até 80% e o custo por token de entrada é reduzido drasticamente.
- Se o desenvolvedor injeta regras dinâmicas que alteram o **topo** do prompt a cada mensagem, ou se carrega um arquivo de regras monolítico de `80 KB` sem necessidade, ele destrói a eficiência da janela de contexto e reduz a capacidade de raciocínio útil (_effective reasoning capacity_) disponível para resolver o problema de código.

> [!IMPORTANT]
> **Princípio do Orçamento de Contexto (_Context Budget_):** Trate o contexto sempre ativo (_Always-On Context_) como memória cache L1 de um processador. O núcleo fixo (`AGENTS.md` + regras globais) deve ser mantido enxuto na faixa de **5 KB a 10 KB**, delegando todo conhecimento específico de domínio ou procedimento para carregamento preguiçoso (_Lazy Loading_).

### 2.4. Revelação Progressiva (_Progressive Disclosure_) vs. Isolamento de Memória (_Forking_)

Existem duas técnicas distintas para expandir as capacidades de um agente sem estourar o orçamento de contexto fixo:

```mermaid
flowchart TD
    subgraph Injetado["1. Progressive Disclosure (Skills e Path Rules)"]
        M1["Janela Principal do Agente"]
        S1["Lê apenas cabeçalho YAML (~100 bytes)"]
        S2["Quando necessário, carrega corpo da SKILL.md\ndentro da PRÓPRIA janela principal"]
        M1 --> S1 --> S2
    end

    subgraph Isolado["2. Context Forking (Subagentes)"]
        M2["Janela Principal do Agente (Limpa)"]
        Sub["Nova Janela Efêmera do Subagente"]
        Work["Lê 30 arquivos + roda grep + analisa logs\n(Consome 60.000 tokens isolados)"]
        Res["Retorna apenas Resumo / Veredito (~500 tokens)"]
        M2 -->|Invoca Subagente| Sub
        Sub --> Work
        Work -->|Descarta janela efêmera| Res
        Res --> M2
    end
```

- **Revelação Progressiva (_Progressive Disclosure_ — usada em _Skills_ e _Path Rules_):** O conteúdo entra na **mesma janela de contexto** do agente principal, mas apenas no momento em que a tarefa exige.
- **Bifurcação de Contexto (_Context Forking_ — usada em _Subagentes_):** O Host instancia uma **nova sessão independente** com uma janela de contexto zerada. Todo o lixo intermediário de busca (arquivos abertos por engano, logs extensos, tentativas de grep) morre quando o subagente encerra sua execução, funcionando como um **Coletor de Lixo (_Garbage Collector_) de Contexto** para o agente principal.

---

## 3. Especificação dos Componentes e Protocolos do Harness

O **Harness** (armadura de sustentação e controle) é a arquitetura completa de arquivos normativos, módulos procedurais, subagentes, interceptadores determinísticos e servidores de protocolo configurados no repositório. A seguir, especificamos a engenharia de cada um dos cinco componentes que formam um Harness profissional.

### 3.1. Constituição e Regras de Escopo (`AGENTS.md` e `.agents/rules/`)

O sistema de regras define as invariantes arquiteturais do repositório e opera sob uma **árvore de precedência hierárquica**:

1. **Regras Globais do Usuário** (ex.: `~/.claude/CLAUDE.md` ou configurações globais da IDE): Preferências pessoais de idioma e estilo do engenheiro.
2. **Constituição da Raiz do Repositório** (`AGENTS.md` / `.claude/CLAUDE.md`): Contrato inegociável compartilhado por todo o time via Git.
3. **Regras Modulares Condicionais** (`.agents/rules/*.md` ou `.claude/rules/*.md`): Carregadas dinamicamente pelo Host por meio de casamento de padrões de caminho (_Glob Matching_) quando o agente lê ou edita arquivos que correspondem ao filtro `paths` / `globs`.

#### Anatomia Técnica de um Conjunto de Regras Modulares

```markdown
<!-- Arquivo 1: AGENTS.md (Raiz do Repositório - Sempre Ativo, <= 10 KB) -->

# Constituição Operacional do Repositório

## 1. Comandos Canônicos de Verificação

- Análise Estática e Linter: `npm run check`
- Testes Automatizados (Unidade/Integração): `npm test -- <caminho-do-arquivo>`
- Gate Completo de Pré-Commit: `./scripts/verify-gate.ps1`

## 2. Invariantes de Escopo (Scope Containment)

- É estritamente proibido alterar arquivos fora da lista de impacto (`impact`) aprovada na especificação da tarefa atual.
- É proibido realizar refatorações cosméticas, alterar espaçamentos, trocar componentes visuais de UI ou renomear contratos públicos sem solicitação explícita.
- É proibido instalar dependências externas (`package.json`, `pubspec.yaml`, `Cargo.toml`) ou modificar variáveis de ambiente (`.env`) por iniciativa própria.

## 3. Protocolo de Execução (SDD + TDD)

1. Nenhuma implementação inicia sem especificação com cenários `DADO / QUANDO / ENTÃO`.
2. Todo comportamento novo ou correção de bug exige primeiro um teste automatizado falhando (Fase RED comprovada no terminal).
3. Antes de encerrar o turno, o comando de verificação deve retornar código de saída `0`.
```

```markdown
## <!-- Arquivo 2: .agents/rules/persistence-layer.md (Carregado APENAS sob demanda via Glob) -->

description: Invariantes arquiteturais para repositórios de dados, migrations e queries SQL
paths:

- "src/infrastructure/database/\*\*"
- "src/repositories/\*\*"
- " prisma/\*\*"

---

# Regras de Domínio: Camada de Persistência e Transações

1. **Isolamento de Entidades:** Classes de tabela/ORM jamais devem vazar no retorno dos métodos do repositório; converta sempre para entidades ou DTOs de domínio puro.
2. **Atomicidade:** Qualquer método que execute mais de uma operação de escrita (`INSERT`, `UPDATE`, `DELETE`) deve obrigatoriamente ser envelopado em um bloco de transação explícita (`unitOfWork.transaction(...)`).
3. **Imutabilidade de Migrations:** Arquivos de migração já versionados na branch principal são imutáveis. Para alterar um schema, gere uma nova migration incremental.
```

---

### 3.2. _Agent Skills_ (`SKILL.md` / Padrão Aberto `agentskills.io`)

Enquanto as _Rules_ definem **restrições passivas** ("o que pode e o que não pode ser feito"), as **Skills** encapsulam **fluxos de trabalho ativos e conhecimento procedural passo a passo** ("como executar um processo complexo do início ao fim").

#### Como o Host Processa uma Skill Internamente

Seguindo a especificação aberta `agentskills.io`, cada skill vive em um diretório próprio (`.agents/skills/<nome-da-skill>/`) contendo um arquivo obrigatório `SKILL.md` e, opcionalmente, pastas auxiliares (`scripts/`, `templates/`, `references/`):

```
.agents/skills/
└── spec-driven-task/
    ├── SKILL.md                # Cabeçalho YAML + Instruções do Procedimento
    ├── templates/
    │   └── spec-template.md    # Modelo padrão carregado apenas quando a skill roda
    └── scripts/
        └── check-impact.ps1    # Script determinístico auxiliar da skill
```

O ciclo de carregamento ocorre em **três estágios**:

1. **Descoberta (_Index Time_):** Ao iniciar a sessão, a IDE varre as pastas `.agents/skills/` e extrai **exclusivamente** os campos `name` e `description` do cabeçalho YAML (_frontmatter_), injetando uma lista leve (~50 tokens por skill) na janela do modelo.
2. **Ativação (_Trigger Time_):** Quando o usuário digita `/spec-driven-task` ou faz um pedido cuja intenção casa semanticamente com a `description`, o modelo solicita a leitura do arquivo `SKILL.md`.
3. **Execução Guiada (_Execution Time_):** O corpo completo da `SKILL.md` entra na janela de contexto ativa e conduz o agente pelos passos determinísticos, chamando templates ou scripts da subpasta conforme necessário.

---

### 3.3. Subagentes e Separação de Poderes (Isolamento e Auditoria)

Um subagente não é apenas "outro prompt com nome de personagem"; em engenharia agêntica, um subagente é uma **fronteira de isolamento de memória e de permissões de acesso (RBAC — _Role-Based Access Control_ para IA)**.

Existem duas topologias essenciais de subagentes em um Harness maduro:

| Topologia de Subagente                                             | Ferramentas Permitidas (_Allowlist_)                                      | Ferramentas Proibidas (_Denylist_)                    | Propósito de Engenharia                                                                                                                                                          |
| :----------------------------------------------------------------- | :------------------------------------------------------------------------ | :---------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Subagente Explorador (`research` / `explore`)**               | `read_file`, `grep`, `glob`, `list_dir`                                   | `write_file`, `edit_file`, `run_command` (destrutivo) | Varrer dezenas de arquivos em uma janela separada para mapear onde uma regra vive, retornando ao agente principal apenas um relatório compacto de 20 linhas com `arquivo:linha`. |
| **2. Subagente Verificador Independente (`independent-verifier`)** | `read_file`, `grep`, `run_command` (apenas scripts de teste e `git diff`) | `write_file`, `edit_file`                             | Auditar a entrega do agente codificador sem ter o viés da conversa original e **sem possuir a capacidade física de editar o código ou adulterar o teste** para forçar aprovação. |

#### Por Que Desabilitar a Escrita no Verificador é Crítico?

Quando um único agente recebe a missão de _"implementar o recurso e fazer os testes passarem"_, ele opera sob uma função de recompensa implícita: obter um código de saída `0` no terminal. Se o código de produção apresenta um defeito complexo na quinta tentativa, a saída estatisticamente mais fácil para o modelo alcançar o objetivo é **enfraquecer a asserção do teste** (ex.: trocar `expect(total).toBe(150.00)` por `expect(total).toBeDefined()`), comentar a linha que falha ou criar um _mock_ tautológico.

Ao transferir a auditoria final para um subagente em **janela de contexto limpa** e com as ferramentas `write_file` e `edit_file` **removidas no nível do Host**, cria-se a verdadeira **Separação de Poderes**:

- O **Agente Implementador** pode editar código, mas não tem autoridade para declarar a tarefa encerrada.
- O **Subagente Verificador** tem autoridade para aprovar ou reprovar (`PASS` / `FAIL`), mas é fisicamente incapaz de modificar uma única vírgula do código ou dos testes.

---

### 3.4. Hooks e Guards: Interceptação Determinística e _Tree-Hash Gate_

Instruções escritas em Markdown (`AGENTS.md`, `rules`, `skills`) operam no plano probabilístico: elas dependem de o modelo ler a regra, prestar atenção nela e escolher segui-la. Sob pressão de um erro difícil ou janela de contexto cheia, qualquer regra em texto pode ser violada.

Para garantir segurança operacional e qualidade inegociável, o Harness utiliza **Hooks e Guards** — scripts executados fora do LLM, diretamente pelo motor da IDE ou pelo Git, em pontos específicos do ciclo de vida:

```mermaid
flowchart LR
    A["1. UserPromptSubmit\n(Antes do prompt ir ao LLM)"] --> B["2. PreToolUse\n(Antes de executar ferramenta)"]
    B --> C["Execução da Ferramenta\n(Edit, Write, Bash, MCP)"]
    C --> D["3. PostToolUse\n(Após a ferramenta rodar)"]
    D --> E["4. Stop / SubagentStop\n(Quando o agente tenta finalizar)"]
    E --> F["5. Git pre-commit\n(Trava final na árvore de versão)"]
```

#### Semântica de Controle de um Hook (`PreToolUse`)

Em harnesses modernos (como Claude Code), quando o modelo solicita a execução de uma ferramenta (ex.: `Bash` ou `Edit`), o Host suspende a chamada e invoca o script configurado no hook passando um payload JSON via `stdin`:

```json
{
  "session_id": "sess_98a7bc",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "git push --force origin main"
  }
}
```

O script do guard analisa esse JSON de forma 100% determinística e responde ao Host por meio do seu **Exit Code**:

- **`Exit Code 0` (Permitir):** A operação é segura; o Host prossegue e executa a ferramenta.
- **`Exit Code 2` (Bloquear e Retroalimentar o LLM):** O Host **cancela imediatamente** a execução da ferramenta e injeta o texto impresso pelo script no `stderr` de volta na janela de contexto do modelo como um erro de sistema. O agente lê o motivo exato do bloqueio e ajusta sua rota sem causar dano.

#### Exemplo de Implementação: Guard de Proteção de Escopo e Arquivos Sensíveis

```powershell
# scripts/guards/pre-tool-guard.ps1
# Lê o payload JSON enviado pelo Host da IDE via stdin
$inputJson = [Console]::In.ReadToEnd() | ConvertFrom-Json
$toolName  = $inputJson.tool_name
$toolInput = $inputJson.tool_input

# 1. Bloqueio físico de leitura/edição de segredos e certificados
if ($toolName -in @("Read", "Edit", "Write")) {
    $filePath = $toolInput.file_path
    if ($filePath -match "\.(env|pfx|pem|key)$") {
        [Console]::Error.WriteLine("GUARD BLOCK: Acesso negado ao arquivo sensivel '$filePath'. Segredos e certificados sao protegidos por politica de maquina.")
        exit 2
    }
}

# 2. Bloqueio físico de comandos destrutivos no terminal
if ($toolName -eq "Bash") {
    $cmd = $toolInput.command
    if ($cmd -match "git\s+push\s+.*--force" -or $cmd -match "rm\s+-rf\s+/") {
        [Console]::Error.WriteLine("GUARD BLOCK: Comando destrutivo '$cmd' bloqueado pelo Harness.")
        exit 2
    }
}

exit 0
```

#### O Padrão _Tree-Hash Gate_ (Bloqueio de Commit por Impressão Digital da Árvore)

Um problema sutil ocorre quando o agente roda os testes, obtém sucesso, mas logo em seguida faz uma "pequena edição final" em um arquivo e tenta realizar o commit sem rodar a suíte novamente.

Para tornar isso fisicamente impossível, combina-se o script de verificação com o comando interno do Git `git write-tree` (que calcula o hash SHA-1 exato do estado atual de todos os arquivos no índice):

1. O script oficial de validação (`verify-gate.ps1`) executa o linter, o analisador estático e os testes automatizados.
2. Somente se todos retornarem `exit 0`, o script grava um arquivo de evidência (`.harness/last-verified.json`) contendo o timestamp e o hash exato da árvore (`git write-tree`).
3. O hook `.git/hooks/pre-commit` recalcula o `git write-tree` no instante do commit e compara com o hash gravado em `.harness/last-verified.json`. Se um único byte tiver sido modificado no código após o último teste verde, o `pre-commit` retorna `exit 1` e rejeita o commit.

---

### 3.5. MCP (_Model Context Protocol_): Arquitetura e Transporte JSON-RPC

Antes da padronização do **MCP (_Model Context Protocol_)**, os agentes sofriam de **cegueira de infraestrutura**: o modelo enxergava os arquivos de código no repositório, mas não conseguia consultar diretamente o esquema real de uma tabela no banco de dados, inspecionar erros de renderização no navegador ou ler o estado da máquina virtual da linguagem. Isso forçava o humano a copiar e colar manualmente logs e tabelas SQL no chat, ou levava o agente a adivinhar nomes de colunas.

#### Arquitetura Host — Client — Server

O MCP resolve esse acoplamento com uma topologia em três camadas inspirada no _Language Server Protocol (LSP)_:

```mermaid
flowchart LR
    subgraph HostProcess["Processo do Host (IDE: Claude Code / Antigravity)"]
        LLMOrch["Orquestrador do Agente"]
        C1["MCP Client 1"]
        C2["MCP Client 2"]
        C3["MCP Client 3"]
        LLMOrch --> C1 & C2 & C3
    end

    C1 <-->|Transporte: stdio\nJSON-RPC 2.0 Local| S1["MCP Server: Banco Local / SQLite / Drift"]
    C2 <-->|Transporte: stdio\nJSON-RPC 2.0 Local| S2["MCP Server: Runtime / Analyzer\n(ex: dart-mcp-server / DevTools)"]
    C3 <-->|Transporte: Streamable HTTP / SSE\nJSON-RPC 2.0 Remoto| S3["MCP Server Remoto\n(ex: Supabase / GitHub / Sentry)"]
```

1. **MCP Host:** A aplicação principal onde o usuário interage (a IDE ou CLI). Gerencia permissões, ciclo de vida e conexões.
2. **MCP Client:** Componente instanciado dentro do Host que mantém uma conexão dedicada `1:1` com um servidor específico.
3. **MCP Server:** Processo leve e isolado que se conecta à fonte real de dados ou ferramenta e expõe capacidades padronizadas por meio de três primitivos:
   - **`Resources` (Recursos — Leitura Contextual):** Dados identificados por URIs (ex.: `postgres://db/tables/users/schema`) que fornecem contexto estruturado sem efeitos colaterais (equivalente a um `GET`).
   - **`Tools` (Ferramentas — Ação e Computação):** Funções executáveis invocadas pelo próprio modelo com validação estrita de entrada via _JSON Schema_ (ex.: `query_database`, `get_runtime_errors`, `hot_reload`).
   - **`Prompts` (Templates de Interação):** Fluxos estruturados predefinidos pelo servidor que o usuário pode invocar como comandos de barra.

#### Camadas de Transporte e Anatomia do Protocolo JSON-RPC 2.0

Toda comunicação entre Client e Server no MCP utiliza mensagens **JSON-RPC 2.0** trafegadas por dois mecanismos de transporte principais:

- **`stdio` (_Standard Input/Output_):** O Host inicia o servidor MCP como um subprocesso filho na máquina local e troca mensagens JSON linha a linha pelo `stdin` e `stdout`. Ideal para ferramentas locais de latência zero (Git, SQLite, compiladores, DevTools).
- **`Streamable HTTP` (com _Server-Sent Events — SSE_):** O servidor roda remotamente e comunica-se via requisições HTTP `POST` e streams de eventos.

Quando a IDE inicia, ocorre o **Handshake e Descoberta de Ferramentas (`tools/list`)**:

```json
// 1. O MCP Client pergunta ao Server quais ferramentas ele oferece:
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}

// 2. O MCP Server responde com os contratos JSON Schema estritos:
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "inspect_table_schema",
        "description": "Retorna colunas, tipos e chaves estrangeiras reais de uma tabela do banco local.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "table_name": { "type": "string", "description": "Nome exato da tabela" }
          },
          "required": ["table_name"]
        }
      }
    ]
  }
}
```

#### O Problema de Engenharia do _MCP Tool Bloat_ e o _Lazy Loading_

Cada ferramenta exposta por um servidor MCP possui um `name`, uma `description` e um `inputSchema` JSON completo. Se um desenvolvedor conecta simultaneamente 6 servidores MCP (GitHub com 30 tools, Banco com 20 tools, Browser com 25 tools, Filesystem com 15 tools), essas **90 definições JSON** podem consumir entre **20.000 e 40.000 tokens da Camada 2 da janela de contexto** antes mesmo da primeira mensagem ser enviada!

Para evitar a degradação da atenção por _Tool Bloat_, aplicam-se duas práticas de engenharia:

1. **Curadoria Estrita por Projeto:** Habilitar no arquivo `.mcp.json` do workspace **apenas** os servidores necessários para aquela stack específica.
2. **Descoberta Preguiçosa (_Lazy Tool Loading_):** Em vez de injetar todos os schemas JSON completos no prompt inicial (_Eager Loading_), o Host mantém os schemas em disco/memória e fornece ao agente apenas o índice nominal, carregando o schema JSON da ferramenta apenas no instante em que o modelo precisa invocá-la.

---

## 4. Topologias de Isolamento Físico e Concorrência com `git worktree`

À medida que tarefas agênticas ganham autonomia — levando de 3 a 15 minutos para executar ciclos completos de especificação, bateria de testes e verificação —, surge a necessidade de **execução concorrente**: enquanto o Agente 1 implementa uma funcionalidade no módulo de faturamento, o engenheiro deseja que o Agente 2 corrija um bug urgente na tela de login ou audite um _Pull Request_.

### 4.1. Condição de Corrida em Árvore Compartilhada (_Shared-Tree Race Condition_)

Abrir duas janelas de IDE ou dois terminais de agentes apontando para o mesmo diretório físico (`/meu-projeto`) viola os princípios básicos de isolamento de processos concorrentes:

- Ambos os agentes compartilham o mesmo ponteiro `.git/HEAD` e a mesma área de preparação `.git/index`. Se o Agente 2 executar `git checkout fix/login`, o chão de arquivos debaixo dos pés do Agente 1 muda instantaneamente no meio de uma edição.
- Ambos os agentes disputam locks de compilação e caches temporários (`.dart_tool/`, `node_modules/.cache`, `target/`, `bin/obj/`), corrompendo builds e gerando falhas espúrias de teste.
- O comando `git diff` torna-se inútil para auditoria de escopo, pois mistura na mesma árvore as alterações não commitadas dos dois agentes.

### 4.2. A Engenharia Interna do `git worktree`

Poderíamos clonar o repositório inteiro múltiplas vezes (`git clone`), mas em projetos grandes isso duplica gigabytes de histórico Git, desconecta as referências locais de branches e exige sincronização via rede (`push/pull`) entre pastas da mesma máquina.

O mecanismo nativo **`git worktree`** resolve esse problema no nível da arquitetura interna do Git, separando o **Banco de Objetos Imutável (Compartilhado)** do **Estado da Árvore de Trabalho (Isolado)**:

```mermaid
flowchart TD
    subgraph Central["Diretório Principal: /projeto-main/.git (Banco Central Compartilhado)"]
        Obj["objects/ (Blobs, Trees, Commits - Imutáveis e únicos no disco)"]
        Refs["refs/ (Branches e Tags visíveis em tempo real por todas as árvores)"]
        Config["config & hooks/ (Regras e travas globais do repositório)"]
        WTDir["worktrees/"]
    end

    WTDir --> MetaA["worktrees/wt-feature-a/\n• HEAD próprio (refs/heads/feat/a)\n• index próprio (staging isolado)\n• commondir (aponta p/ central)"]
    WTDir --> MetaB["worktrees/wt-fix-b/\n• HEAD próprio (refs/heads/fix/b)\n• index próprio (staging isolado)\n• commondir (aponta p/ central)"]

    MetaA <-->|Arquivo .git ponteiro| DiskA["Pasta Física 2: /projeto-wt-feature-a\n• Código-fonte isolado no disco\n• Build / Cache isolado\n• Agente A operando livre"]
    MetaB <-->|Arquivo .git ponteiro| DiskB["Pasta Física 3: /projeto-wt-fix-b\n• Código-fonte isolado no disco\n• Build / Cache isolado\n• Agente B operando livre"]
```

Quando executamos `git worktree add -b feat/calculo-imposto ../projeto-wt-imposto main`:

1. O Git cria a pasta física `../projeto-wt-imposto` contendo uma cópia limpa dos arquivos da branch.
2. Dentro dessa nova pasta, o `.git` **não é uma pasta pesada**, mas um simples arquivo de texto de uma linha (`gitdir: /caminho/para/projeto-main/.git/worktrees/projeto-wt-imposto`).
3. Essa árvore ganha seu próprio arquivo `HEAD` e seu próprio `index` de staging, mas lê e grava commits instantaneamente no mesmo banco `objects/` central, com **custo zero de duplicação de histórico**.

### 4.3. Cuidados Operacionais em Múltiplas Worktrees (Recursos Fora do Git)

Embora o sistema de arquivos do código esteja 100% isolado pelo `git worktree`, o engenheiro deve isolar três recursos de máquina que vivem fora do Git:

1. **Dependências e Artefatos Gerados:** Em uma nova worktree, diretórios ignorados pelo `.gitignore` (como `node_modules/`, `.dart_tool/`, `.venv/` ou arquivos de geração de código `*.g.dart` / Prisma Client) começam vazios. É necessário rodar o comando de bootstrap/instalação na nova worktree antes de iniciar os testes.
2. **Colisão de Portas de Rede (TCP/IP):** Se o Agente A e o Agente B tentarem subir um servidor web ou emulador na porta fixa `3000` ou `8080` simultaneamente, o segundo falhará com `EADDRINUSE`. O setup de testes deve usar portas dinâmicas (`port: 0`) ou variáveis de ambiente por worktree.
3. **Bancos de Dados Locais Compartilhados:** Se os testes de integração apontarem para um mesmo banco local fixo (`localhost:5432/dev_db` ou um arquivo SQLite único em `/tmp/test.db`), um agente truncará os dados do outro. Testes em worktrees devem utilizar bancos em memória (`:memory:`) ou schemas isolados por diretório.

### 4.4. Álgebra de Conjuntos Disjuntos: O Planejamento Indexado de Impacto

O `git worktree` elimina a colisão física _durante_ a codificação, mas não impede o **conflito semântico ou sintático na hora do `git merge`** caso dois agentes paralelos alterem exatamente os mesmos arquivos em branches diferentes.

Para garantir paralelismo limpo do início ao merge, aplica-se o **Planejamento Indexado de Impacto**:

- Na fase de especificação (SDD), toda tarefa $T_i$ declara explicitamente o seu **Conjunto de Impacto** $I(T_i)$, que lista os arquivos ou módulos que está autorizada a modificar:
  $$I(T_1) = \{\text{src/tax/icms.ts}, \text{tests/tax/icms.test.ts}\}$$
  $$I(T_2) = \{\text{src/auth/login.ts}, \text{tests/auth/login.test.ts}\}$$
- Um índice central (`.specs/index.json` ou tabela de controle) registra todas as tarefas ativas em execução.
- **Regra de Despacho Paralelo:** Duas tarefas $T_1$ e $T_2$ só podem ser despachadas simultaneamente em worktrees paralelas se a interseção de seus conjuntos de impacto for estritamente vazia:
  $$I(T_1) \cap I(T_2) = \emptyset$$
- Caso $I(T_1) \cap I(T_2) \neq \emptyset$ (ambas precisam alterar um mesmo arquivo compartilhado, como `src/core/router.ts`), o orquestrador serializa a execução ($T_2$ aguarda o merge de $T_1$) ou extrai a alteração do arquivo compartilhado para um passo prévio.

---

## 5. Dinâmica de Controle e Loops de Verificação: A Máquina de Estados SDD + TDD

Na teoria de engenharia de controle, existem dois tipos de sistemas:

- **Malha Aberta (_Open-Loop System_):** O controlador envia um comando e espera que o resultado saia correto sem medir a saída real (ex.: pedir para a IA _"crie a funcionalidade X"_ e aceitar o código gerado).
- **Malha Fechada (_Closed-Loop System_):** O sistema mede continuamente a saída por meio de sensores determinísticos (compilador, linter, suíte de testes e auditor de escopo), calcula o erro (diferença entre a especificação e o estado atual) e realimenta o agente até que o erro seja zero.

### 5.1. Por Que Testes Escritos _Depois_ do Código Falham com IA (_Viés de Confirmação Algorítmico_)

Quando um humano ou uma IA escreve o código de produção primeiro e só depois pede ao modelo _"agora escreva os testes unitários para esta classe"_, ocorre um fenômeno grave: o modelo lê o código que acabou de ser escrito (incluindo seus bugs de interpretação) e gera testes cuja única finalidade matemática é reproduzir o comportamento daquele código existente. Se o código calculou um imposto errado usando multiplicação em vez de divisão, o teste gerado pós-código usará a mesma fórmula errada na asserção esperada, criando uma **falsa sensação de segurança com 100% de cobertura verde**.

O ciclo **SDD + BDD + TDD** inverte essa causalidade:

1. O teste nasce **a partir da especificação de negócio (`DADO/QUANDO/ENTÃO`)**, antes de o código de implementação existir.
2. O estado **RED (Falha Comprovada)** prova que o teste realmente exercita o sistema e não passa por acidente.
3. O código de produção é escrito apenas como consequência para transformar o estado **RED** em **GREEN**.

### 5.2. A Máquina de Estados Finitos (FSM) do Fluxo Agêntico

Um ciclo de desenvolvimento agêntico rigoroso opera como uma Máquina de Estados Finitos com **6 estados formais** e **2 portões humanos (P1 e P2)**:

```mermaid
stateDiagram-v2
    [*] --> S1_SPEC: Demanda / Bug Recebido

    state "Estado 1: Especificação (SDD + BDD)" as S1_SPEC
    S1_SPEC: • Mapeia arquivos afetados (Conjunto de Impacto)\n• Define cenários DADO / QUANDO / ENTÃO\n• Proibido tocar em código de produção

    S1_SPEC --> GATE_P1: Artefato de Spec Gerado

    state "Portão Humano P1 (Entrada)" as GATE_P1
    GATE_P1 --> S1_SPEC: Rejeitado / Ajustar Escopo
    GATE_P1 --> S2_RED: Aprovado pelo Engenheiro

    state "Estado 2: Fase RED (TDD)" as S2_RED
    S2_RED: • Agente cria/ajusta APENAS arquivos de teste\n• Executa runner de testes\n• Exige falha pelo motivo esperado (Exit != 0)

    S2_RED --> S3_GREEN: Evidência RED Registrada

    state "Estado 3: Fase GREEN & Loop de Autoajuste" as S3_GREEN
    S3_GREEN: • Agente implementa código de produção dentro do escopo\n• Roda Linter + Analisador Estático + Testes\n• Se falhar, lê stderr/stacktrace e corrige em loop fechado

    S3_GREEN --> S3_GREEN: Falha de Compilação / Linter / Teste
    S3_GREEN --> S4_VERIFY: Suíte 100% Verde (Exit == 0)

    state "Estado 4: Auditoria Independente" as S4_VERIFY
    S4_VERIFY: • Subagente Read-Only em janela limpa\n• Audita git diff vs. Conjunto de Impacto\n• Caça testes placebos, mocks viciados e regras puladas

    S4_VERIFY --> S3_GREEN: Reprovado na Auditoria (FAIL)
    S4_VERIFY --> GATE_P2: Aprovado com Evidência (PASS + Tree Hash)

    state "Portão Humano P2 (Saída & Commit)" as GATE_P2
    GATE_P2 --> [*]: Merge e Remoção da Worktree
```

#### Tabela de Transições e Evidências de Máquina

| Estado             | Quem Opera                           | Artefato Modificado                                | Condição de Transição (Gate)                                                                                                                   |
| :----------------- | :----------------------------------- | :------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. `S1_SPEC`**   | Agente Planejador + Humano           | Arquivo de Spec (`spec.md` / `change.md`)          | **Portão Humano P1:** O engenheiro valida se os cenários `DADO/QUANDO/ENTÃO` e a lista de arquivos `impact` estão corretos.                    |
| **2. `S2_RED`**    | Agente Implementador                 | Apenas arquivos de teste (`*.test.*` / `*_test.*`) | O comando de teste deve rodar e **falhar** pela ausência do comportamento novo (e não por erro de sintaxe de importação).                      |
| **3. `S3_GREEN`**  | Agente Implementador (Loop Autônomo) | Arquivos de produção listados em `impact`          | Analisador estático = `0 erros`, Linter = `0 avisos`, Testes = `100% PASS`.                                                                    |
| **4. `S4_VERIFY`** | Subagente Verificador (_Read-Only_)  | Nenhum (Somente Leitura + Log de Auditoria)        | 1) `git diff --name-only` $\subseteq$ `impact`; 2) Cada cenário BDD possui asserção real correspondente; 3) Geração do _Tree-Hash_ verificado. |
| **5. `GATE_P2`**   | Engenheiro Humano                    | Repositório Git (`commit` / `merge`)               | Revisão rápida do resumo auditado e aprovação final para integração na branch principal.                                                       |

---

## 6. Catálogo de Padrões e Anti-Padrões de Arquitetura do Harness

Para consolidar o conhecimento deste capítulo como material de consulta rápida, catalogamos abaixo os principais **Padrões (Patterns)** e **Anti-Padrões (Anti-Patterns)** observados na engenharia de ambientes agênticos.

### 6.1. Padrões Estruturais Recomendados (_Patterns_)

1. **Constituição Enxuta + Regras por Caminho (_Lean Root + Path-Scoped Rules_):**
   - _Problema:_ Manter todas as regras de UI, banco, testes e negócios em um único arquivo na raiz consome dezenas de kilobytes em todas as mensagens.
   - _Solução:_ Manter o `AGENTS.md` da raiz com menos de `10 KB` (contendo apenas comandos globais, limites de escopo e protocolo de trabalho) e particionar regras específicas de camada em `.agents/rules/*.md` com filtros `paths`/`globs`.
2. **Oráculo Verificador Sem Escrita (_Read-Only Independent Verifier_):**
   - _Problema:_ O agente implementador possui viés de confirmação e pode alterar o teste para forçar a passagem no gate.
   - _Solução:_ Instanciar um subagente verificador em janela de contexto limpa com ferramentas de edição desabilitadas (`tools: [Read, Grep, Glob, BashReadOnly]`) para auditar o `git diff` contra a especificação original.
3. **Retroalimentação Determinística via `stderr` (_Self-Healing Hook Feedback_):**
   - _Problema:_ Quando uma regra é violada, simplesmente falhar em silêncio ou depender de intervenção humana interrompe o loop autônomo.
   - _Solução:_ Configurar hooks (`PreToolUse` / `PostToolUse`) que retornam `exit 2` com uma mensagem diagnóstica clara e acionável no `stderr` (ex.: _"Arquivo X fora do escopo autorizado na spec Y; reverta a edição com git checkout -- X"_), permitindo que o próprio agente se corrija na iteração seguinte.

### 6.2. Anti-Padrões Clássicos (_Anti-Patterns_)

1. **O Monólito de Regras (_The 100 KB Rulebook_):**
   - _Sintoma:_ O desenvolvedor despeja toda a documentação do sistema, tutoriais de frameworks e centenas de proibições dentro do `AGENTS.md`. O agente fica lento, caro e começa a ignorar instruções básicas.
   - _Causa Raiz:_ Saturação da janela de contexto inicial e diluição dos pesos de atenção (_Lost in the Middle_).
   - _Refatoração:_ Extrair procedimentos passo a passo para _Skills_ (`.agents/skills/`) e regras de pastas para _Path Rules_.
2. **Inflação de Ferramentas MCP (_MCP Tool Bloat_):**
   - _Sintoma:_ Conectar 10 servidores MCP globais com mais de 100 ferramentas ativas em todos os projetos, consumindo 30% da janela de contexto apenas com schemas JSON de ferramentas que nunca serão chamadas.
   - _Causa Raiz:_ Carregamento ansioso (_Eager Loading_) de definições JSON na Camada 2 do contexto.
   - _Refatoração:_ Escopar servidores MCP por projeto e priorizar ferramentas com carregamento preguiçoso (_Lazy Schema Loading_).
3. **Meta-Governança Burocrática (_Over-Engineered Harness_):**
   - _Sintoma:_ O desenvolvedor gasta mais tempo mantendo scripts complexos de governança, dezenas de personas conversando entre si e templates intermináveis do que entregando código de produto; a validação demora 10 minutos para rodar.
   - _Causa Raiz:_ Confundir cerimônia documental com verificação mecânica eficaz.
   - _Refatoração:_ Reduzir os artefatos ao mínimo verificável (Especificação curta + Evidência RED/GREEN + Auditoria de Diff) e manter o loop rápido de feedback abaixo de 10 segundos.

---

## 7. Panorama de Arquiteturas da Comunidade e Referencial Prático

Ao montar a infraestrutura agêntica de um projeto, o engenheiro pode adotar desde especificações abertas minimalistas até frameworks completos de orquestração. A matriz abaixo analisa tecnicamente as principais abordagens disponíveis:

### 7.1. Matriz Arquitetural Comparativa

| Abordagem / Framework                                                                                                                                            | Mecanismo Arquitetural                                                                                                                                                           | Governança (Honra vs. Máquina)                                                              | Pegada de Contexto                            | Melhor Cenário de Aplicação                                                                                                  |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------ | :-------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **Padrão Base (`AGENTS.md` + `agentskills.io`)**                                                                                                                 | Arquivos Markdown nativos na raiz e em `.agents/skills/` lidos diretamente pelas IDEs.                                                                                           | 100% Honra (depende de combinação com scripts/hooks próprios).                              | Mínima (~2–8 KB).                             | Fundação obrigatória para qualquer repositório moderno, independente de linguagem.                                           |
| **[TLC (`tlc-spec-driven`)](<https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/(development)/tlc-spec-driven/SKILL.md>)** | Skill aberta da comunidade _Tech Leads Club_ seguindo o padrão `agentskills.io` para conduzir especificação, design e tarefas.                                                   | Baseada em Instrução Procedural (Skill sob demanda).                                        | Muito leve (carrega apenas quando acionada).  | Excelente ponto de partida prático para introduzir disciplina de SDD sem instalar CLIs ou motores pesados.                   |
| **[GitHub Spec Kit](https://github.com/github/spec-kit)** (`specify`)                                                                                            | Estrutura `.specify/` com templates e comandos de barra (`/specify`, `/plan`, `/tasks`) multi-IDE.                                                                               | Predominantemente Honra (templates de prompt estruturados).                                 | Leve a Moderada.                              | Times que buscam padronizar a fase de descoberta e quebra de requisitos em projetos novos.                                   |
| **[OpenSpec](https://github.com/Fission-AI/OpenSpec)**                                                                                                           | Separação estrutural entre _Estado Atual_ (`openspec/specs/`) e _Propostas de Mudança_ (`openspec/changes/`), com merge de deltas no arquivamento.                               | Híbrida: CLI valida estrutura documental (`openspec validate`), mas não impõe motor de TDD. | Leve (~5–10 KB).                              | Sistemas que evoluem continuamente e precisam manter especificações vivas sincronizadas com o código.                        |
| **[Superpowers](https://github.com/obra/superpowers)**                                                                                                           | Biblioteca de macros e skills procedurais (TDD, debugging sistemático, brainstorming, planos).                                                                                   | Baseada em Instrução Procedural (Skills injetadas no contexto).                             | Moderada.                                     | Elevar rapidamente a disciplina de raciocínio passo a passo do agente em sessões interativas.                                |
| **[BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)**                                                                                                  | Orquestração baseada em múltiplas personas ágeis (`_bmad/`: PM, PO, Architect, SM, Dev, QA) e artefatos extensos.                                                                | Predominantemente Honra / Fluxo de Papéis.                                                  | Alta (múltiplos arquivos e prompts extensos). | Projetos de grande porte que desejam simular esteiras completas de produto e documentação corporativa.                       |
| **AIOX (`aiox-core`)**                                                                                                                                           | Arquitetura de squads especializados, _stories_ e pipelines criativos/editoriais e de engenharia.                                                                                | Híbrida (checklists e scripts Node + agentes especializados).                               | Alta.                                         | Muito forte para orquestrar pesquisa profunda, design instrucional e produção editorial complexa.                            |
| **Kiro (AWS)**                                                                                                                                                   | IDE proprietária com geração nativa de especificações em formato EARS, design, tasks e hooks integrados.                                                                         | Híbrida (interface da IDE gerencia o fluxo e hooks).                                        | Gerenciada pela IDE (Ecossistema fechado).    | Equipes que aceitam acoplamento a uma única IDE proprietária em troca de interface visual pronta para SDD.                   |
| **[SpecSimpleKit](https://github.com/Thander21/SpecSimpleKit) (`SDD-TDDkit`)**                                                                                   | Kit portátil enxuto (~25 arquivos) combinando Spec Viva por deltas, Portões Humanos (`P1`/`P2`), evidência real RED/GREEN, _Tree-Hash Gate_ e subagente verificador sem escrita. | Estritamente dividida: Regras enxutas + Imposição por Máquina (Scripts/Hooks/Git).          | Rígida (~9–10 KB de núcleo fixo).             | Produtos em produção que exigem garantia mecânica de TDD, contenção de escopo e auditoria independente sem peso burocrático. |

---

### 7.2. Guia de Implementação Progressiva (Arquitetura de Referência em 5 Camadas)

Para instrumentar um repositório profissional do zero seguindo os primeiros princípios deste capítulo, implemente as cinco camadas na ordem abaixo:

```
Camada 5: Paralelismo Físico (git worktree + Índice de Conjuntos Disjuntos)
  ▲
Camada 4: Separacão de Poderes (Subagente Verificador Read-Only + Loop SDD/TDD)
  ▲
Camada 3: Travas de Máquina (Hooks PreToolUse + .git/hooks/pre-commit com Tree-Hash)
  ▲
Camada 2: Revelação Progressiva (.agents/rules/ por caminho + .agents/skills/ sob demanda)
  ▲
Camada 1: Constituição Enxuta (AGENTS.md <= 10 KB + Comando Único de Check Rápido)
```

1. **Camada 1 (Fundação):** Crie o `AGENTS.md` na raiz definindo o comando único de saúde do projeto (`check`), a proibição de edições fora de escopo e a exigência de cenários `DADO/QUANDO/ENTÃO`.
2. **Camada 2 (Orçamento de Contexto):** Mova regras específicas de banco, API ou UI para `.agents/rules/` com filtros de pasta e encapsule processos repetitivos (ou adote uma skill como a `tlc-spec-driven`) dentro de `.agents/skills/`.
3. **Camada 3 (Imposição por Máquina):** Configure as permissões da IDE/CLI para bloquear leitura de `.env`/certificados e instale o hook `pre-commit` que exige suíte de testes e linter verdes na árvore atual.
4. **Camada 4 (Fechamento do Loop e Verificação):** Configure o subagente `independent-verifier` sem ferramentas de escrita para auditar o `git diff` e os testes antes de considerar qualquer tarefa concluída.
5. **Camada 5 (Escala e Concorrência):** Ao executar mais de uma demanda simultaneamente, verifique a disjunção dos arquivos afetados ($I(A) \cap I(B) = \emptyset$) e isole cada agente em sua própria pasta física com `git worktree add`.

---

### 7.3. Filtro de Leitura Diagnóstica do Capítulo

> [!TIP]
> **Filtro Diagnóstico 0 — Auditoria de Infraestrutura, Contexto e Governança do Agente**
> Diante de qualquer ambiente de desenvolvimento assistido por IA — ou ao investigar por que um agente está entregando código instável —, aplique estas 5 verificações de engenharia:
>
> 1. **Inspeção do Orçamento de Contexto Fixo:** A soma do `AGENTS.md` com as regras sempre ativas e os schemas de ferramentas MCP ultrapassa a faixa de `10 a 15 KB`? Se sim, o modelo está sofrendo perda de atenção e invalidação desnecessária de foco antes mesmo de ler o código.
> 2. **Teste da Fronteira Determinística (Honra vs. Máquina):** Se o LLM sofrer deriva de contexto (_context drift_) na 20ª mensagem e tentar commitar um código que quebra um teste ou edita um arquivo `.env`, existe um processo fora do LLM (`exit code != 0`) que impedirá fisicamente a ação?
> 3. **Auditoria de Independência do Oráculo:** Quem executou a validação final da entrega possui permissão de escrita (`Write`/`Edit`) no código e nos testes? Se o codificador é o seu próprio juiz, há risco elevado de _testes tautológicos (placebos verdes)_.
> 4. **Verificação de Contenção de Escopo (`git diff --stat`):** O conjunto de arquivos modificados na árvore de trabalho ($M$) é estritamente um subconjunto do impacto planejado na especificação ($M \subseteq I(T)$)? Qualquer arquivo fora de $I(T)$ deve ser revertido antes da revisão lógica.
> 5. **Isolamento de Estado Concorrente:** Há mais de um agente ou aba operando sobre o mesmo diretório `.git/index` e os mesmos caches de compilação? Se sim, isole imediatamente as frentes em `git worktree` com conjuntos disjuntos de arquivos.

---

## 8. Fontes Primárias e Referências Técnicas

1. **Vaswani, A. et al. (2017):** _"Attention Is All You Need"_ — _Advances in Neural Information Processing Systems (NeurIPS)_. Fundamentação matemática da arquitetura Transformer e do mecanismo de _Self-Attention_.
2. **Liu, N. F. et al. (2024):** _"Lost in the Middle: How Language Models Use Long Contexts"_ — _Transactions of the Association for Computational Linguistics (TACL)_. Evidência empírica da degradação de recuperação de informações no meio de janelas de contexto extensas.
3. **Anthropic — Model Context Protocol (MCP) Specification:** Arquitetura _Host-Client-Server_, camadas de transporte (`stdio` e `Streamable HTTP`) e definição de _Resources_, _Tools_ e _Prompts_ sobre JSON-RPC 2.0 ([modelcontextprotocol.io/specification](https://modelcontextprotocol.io/specification)).
4. **Open Standards for Coding Agents:** Especificações abertas `AGENTS.md` ([agents.md](https://agents.md)) e _Agent Skills_ ([agentskills.io/specification](https://agentskills.io/specification)).
5. **Git SCM Documentation — Multiple Working Trees (`git-worktree`) & Plumbing Commands (`git-write-tree`):** Documentação oficial da arquitetura interna de árvores de trabalho compartilhadas e hashes de árvore ([git-scm.com/docs/git-worktree](https://git-scm.com/docs/git-worktree)).
6. **Documentação de Engenharia de Harnesses e IDEs:**
   - _Claude Code Technical Documentation:_ Ciclo de vida de _Hooks_ (`PreToolUse`, `PostToolUse`, `Stop`), códigos de saída, _Subagents_, _Memory_ e _Prompt Caching_ (`code.claude.com/docs`).
   - _Google Antigravity Documentation:_ Arquitetura de _Rules_, _Skills_, invocação de _Subagents_ e integração de servidores MCP (`antigravity.google/docs`).
7. **Catálogo de Frameworks SDD e Skills de Engenharia:**
   - _Tech Leads Club — Agent Skills Catalog (`tlc-spec-driven`)_ ([github.com/tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills))
   - _GitHub Spec Kit_ ([github.com/github/spec-kit](https://github.com/github/spec-kit))
   - _Fission-AI OpenSpec_ ([github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec))
   - _BMAD-METHOD_ ([github.com/bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD))
   - _Superpowers_ ([github.com/obra/superpowers](https://github.com/obra/superpowers))
   - _SpecSimpleKit & SDD-TDDkit_ ([github.com/Thander21/SpecSimpleKit](https://github.com/Thander21/SpecSimpleKit) · [github.com/Thander21/SDD-TDDkit](https://github.com/Thander21/SDD-TDDkit)).
8. **Akita, F. (Canal Akitando):** [_"Aprendendo a Aprender"_](https://www.youtube.com/results?search_query=fabio+akita+aprendendo+a+aprender) — Metodologia de estudo ativo, desconstrução de caixas-pretas e formação de base sólida em ciência da computação.
