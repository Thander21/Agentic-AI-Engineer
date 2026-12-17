# CAP-00 — Introdução ao Setup, IDE, Harness, Git e Loops: A Infraestrutura do Engenheiro Agêntico

**ID:** CAP-00  
**Parte:** 0 — O Setup do Engenheiro Agêntico  
**Estado:** Capítulo revisado — r03 (Prova Final `*proof` concluída em 26/10/2026)  
**Ficha Editorial:** [FIC-CAP-00](ficha-editorial.md) · **Mapa:** [MAPA_DE_ESTUDOS.md](../MAPA_DE_ESTUDOS.md)

---

## 1. Pergunta Central e Objetivo de Estudo

* **Pergunta norteadora:** Como estruturar um ambiente profissional de desenvolvimento onde agentes de IA operam com regras claras, contexto controlado, ferramentas delimitadas e loops de validação contínua sem degradar a integridade do sistema à medida que o código cresce?
* **Objetivo de estudo:** Dominar a engenharia do ecossistema em torno do modelo de linguagem — o **Harness** (armadura operacional), o orçamento de contexto, a separação entre regras invariantes (`AGENTS.md`, *rules*), habilidades sob demanda (*skills*), subagentes isolados, *hooks/guards* determinísticos, conexões via **MCP** (*Model Context Protocol*), paralelismo físico com `git worktree` e fechamento de loops autônomos guiados por especificação e testes (**SDD + TDD**).

---

## 2. Por Que a IA Degrada Quando o Projeto Cresce? (Da Conversa Solta à Engenharia)

Todo desenvolvedor que adota inteligência artificial passa por uma lua de mel enganosa. Nos primeiros dias de um projeto novo, pedir funcionalidades em um chat ou agente de IDE produz avanços impressionantes em minutos. Porém, conforme o repositório cresce para dezenas de arquivos, regras de negócio cruzadas e estados compartilhados, o comportamento do modelo muda drasticamente:

1. **Regressão silenciosa ("bagunçar o que já estava pronto"):** Ao corrigir um cálculo em um serviço, o agente reescreve métodos vizinhos que já funcionavam ou remove validações que julgou "redundantes".
2. **Mutação cosmética não solicitada:** Você pede um ajuste em uma regra de formulário e o agente decide trocar o layout inteiro da tela, alterar espaçamentos ou substituir componentes visuais sem qualquer pedido.
3. **Alucinação de escopo:** O modelo cria arquivos novos fora do padrão arquitetural do sistema, inventa dependências ou mistura conceitos de outros domínios.
4. **Complacência na verificação:** Quando solicitado a testar o que fez, o agente frequentemente escreve testes tautológicos (mockando a própria resposta que deseja validar) e declara a tarefa como concluída.

### A Anatomia Funcional por Trás da Falha

Para governar um agente na prática, você não precisa memorizar a matemática interna dos *transformers* nem acompanhar a guerra semanal de preços de tokens e algoritmos de cache dos provedores. Você precisa compreender **quatro propriedades funcionais** que determinam onde o modelo falha:

```mermaid
flowchart LR
    subgraph Janela["Janela de Contexto (Orçamento Finito)"]
        S["Prompt de Sistema + Harness Fixo (~10 KB)"]
        H["Histórico da Conversa + Diffs"]
        F["Arquivos Lidos + Saídas de Ferramentas"]
        T["Tarefa Atual"]
    end
    Janela --> Attention["Mecanismo de Atenção"]
    Attention -->|Contexto Limpo e Focado| OutOk["Edição Cirúrgica e Determinística"]
    Attention -->|Excesso de Ruído / Context Drift| OutFail["Alucinação, Invasão de Escopo e Esquecimento"]
```

* **Janela de Contexto (*Context Window*) como Memória de Trabalho Finita:** Tudo o que o modelo "sabe" sobre o seu projeto naquele instante precisa caber na janela de contexto ativa: instruções do sistema, arquivos abertos, histórico do chat, saídas do terminal e erros de compilação.
* **Diluimento de Atenção e *Context Drift* (*Lost in the Middle*):** Ter uma janela de 200 mil ou 1 milhão de tokens não significa que o modelo presta a mesma atenção em todos os bytes. Quanto mais longo e poluído o histórico da sessão, menor é o peso estatístico dado às restrições originais do projeto. O agente sofre **deriva de contexto (*context drift*)**: ele foca nos últimos erros do terminal e "esquece" as regras arquiteturais lidas no início da conversa.
* **Orçamento de Contexto (*Context Budget*):** Se você carrega um manual de regras de 80 KB em toda mensagem, você paga duas vezes: em custo/latência de processamento e em perda de inteligência útil para raciocinar sobre o código. Engenheiros agênticos tratam o contexto sempre carregado como memória RAM crítica (idealmente enxuta, na faixa de **5 KB a 10 KB**), carregando o restante apenas sob demanda.
* **Natureza Probabilística vs. Restrição Determinística:** Um LLM prevê o próximo token mais plausível; ele não executa verificação formal na cabeça. Por isso, **instruções em texto são pedidos de honra**, enquanto **scripts de validação, linters e hooks de bloqueio são leis físicas impostas por máquina**.

> [!IMPORTANT]
> **O Papel do Engenheiro Agêntico:** Um modelo de linguagem isolado é apenas um gerador probabilístico de texto. Quem constrói os olhos (leitura estruturada), as mãos (ferramentas restritas), as rédeas (regras e especificações) e os freios mecânicos (testes e *guards*) é o engenheiro. Esse ecossistema ao redor do modelo é o que chamamos de **Harness**.

---

## 3. A Anatomia do Harness: Cada Peça, Como Aplicar e Qual o Ganho Real

Em engenharia agêntica, o **Harness** (literalmente "arreio" ou "armadura de sustentação") é a infraestrutura de arquivos, protocolos e travas configurada dentro do repositório e da IDE para transformar um modelo genérico em um operador disciplinado.

Abaixo, dissecamos cada componente do Harness, mostrando **qual dor ele resolve**, **como implementá-lo em qualquer projeto** e **qual ganho prático ele entrega**.

### 3.1. Constituição e Regras (`AGENTS.md`, `CLAUDE.md` e `.agents/rules/`)

* **O que é:** O contrato operacional base do repositório. O arquivo `AGENTS.md` na raiz do projeto consolidou-se como o padrão aberto lido nativamente pelas principais IDEs e CLIs agênticas (ou referenciado via `.claude/CLAUDE.md`). As *rules* (`.agents/rules/*.md` ou `.claude/rules/*.md`) são módulos de regras específicas que podem ser sempre ativos ou ativados apenas quando o agente toca em determinados arquivos (via filtros `paths`/`globs`).
* **Qual dor resolve:** Impede que a IA adivinhe convenções de código, rode comandos errados na stack ou altere camadas proibidas a cada nova sessão.
* **Como aplicar na prática (Exemplo Universal):**
  Mantenha o `AGENTS.md` da raiz curto e direto (focado em arquitetura, comandos exatos de build/teste e limites de escopo) e separe regras específicas de domínio por caminho:

```markdown
<!-- Exemplo de AGENTS.md enxuto (Raiz de qualquer projeto) -->
# Constituição do Projeto

## 1. Stack e Comandos Oficiais
- Build/Análise: `npm run check` (ou `dart analyze` / `dotnet build`)
- Testes: `npm test -- <caminho>`
- NUNCA instale pacotes novos sem autorização explícita no chat.

## 2. Limites de Escopo (Scope Guard)
- Altere SOMENTE os arquivos listados no plano aprovado da tarefa atual.
- Proibido refatorar estilos, renomear variáveis públicas ou alterar layouts de UI não solicitados.
- Proibido editar arquivos de migração já consolidados ou chaves em `.env`.

## 3. Fluxo Obrigatório
1. Leia a especificação da tarefa antes de propor código.
2. Escreva ou ajuste o teste que reproduz o cenário (deve falhar antes da implementação).
3. Implemente a menor mudança necessária e rode o comando de check antes de responder.
```

```markdown
---
description: Regras estritas para camada de banco de dados e repositórios
paths: ["src/database/**", "src/repositories/**"]
---
# Regra de Domínio: Persistência
- Todas as escritas envolvendo múltiplas tabelas DEVEM ocorrer dentro de uma transação explícita.
- Nunca retorne entidades de banco diretamente para a camada de UI; utilize DTOs/Models de domínio.
```

* **Ganho prático:** Redução drástica de edições fora de escopo e economia de janela de contexto, já que regras específicas de UI, banco de dados ou mensageria só entram na memória quando o agente realmente abre arquivos daquelas pastas.

---

### 3.2. Skills (`SKILL.md` / Padrão Aberto *Agent Skills*)

* **O que é:** Pacotes modulares de conhecimento procedural (`.agents/skills/<nome>/SKILL.md`, seguindo o padrão aberto `agentskills.io`). Diferente das regras sempre ativas, uma *Skill* fica "adormecida" (o agente vê apenas seu nome e uma descrição de duas linhas) e só tem seu conteúdo completo carregado na janela de contexto quando a tarefa exige aquela habilidade específica.
* **Qual dor resolve:** Evita que você precise colar prompts gigantescos de "como criar uma migração", "como refinar um item de backlog" ou "como auditar segurança" toda vez que vai executar um procedimento padronizado.
* **Como aplicar na prática (Exemplo Universal):**

```markdown
---
name: backlog-refinement
description: Converte uma ideia bruta ou bug em uma especificação estruturada com cenários DADO/QUANDO/ENTÃO antes de qualquer código.
---

# Skill: Refinamento de Backlog e Especificação

Quando acionada para preparar uma demanda:
1. Inspecione em modo somente-leitura os arquivos afetados citando `arquivo:linha`.
2. Faça no máximo 3 perguntas objetivas ao humano para eliminar ambiguidades.
3. Gere o artefato da mudança contendo:
   - Escopo exato (`impact`: arquivos que podem ser alterados).
   - Cenários de aceite no formato `DADO <estado> / QUANDO <ação> / ENTÃO <resultado observável>`.
4. PARE e aguarde aprovação humana antes de iniciar qualquer implementação.
```

* **Ganho prático:** Padronização de processos complexos com **custo zero de contexto ocioso**. Você transforma checklists inteiros da sua engenharia em comandos acionáveis sob demanda.

---

### 3.3. Subagentes Especializados (Isolamento de Contexto e Separação de Poderes)

* **O que é:** Instâncias secundárias de agentes invocadas para executar uma subtarefa em uma **janela de contexto própria e limpa**, com permissões e ferramentas restritas, devolvendo apenas o resumo ou veredito para o agente principal.
* **Qual dor resolve:** Resolve dois problemas graves da engenharia agêntica:
  1. **Poluição de contexto por pesquisa:** Se o agente principal precisa ler 30 arquivos para descobrir onde um bug acontece, a janela de contexto dele fica lotada de código irrelevante antes mesmo de começar a programar. Um subagente `research` (somente-leitura) faz a varredura em separado e devolve apenas as 10 linhas de conclusão.
  2. **Viés de autoaprovação (Complacência):** O agente que escreveu o código tem forte tendência a aprovar o próprio trabalho e ignorar casos de borda.
* **Como aplicar na prática (O Padrão do Verificador Independente):**
  Configure um subagente verificador (ex.: `.claude/agents/verifier.md` ou invocação de subagente somente-leitura no Antigravity) **sem ferramentas de escrita (`Write`/`Edit` desabilitadas)**:

```markdown
---
name: independent-verifier
description: Audita de forma independente se a implementação cumpre todos os cenários da spec sem testes falsos.
tools: [Read, Grep, Glob, BashReadOnly] # PROIBIDO Write ou Edit
---
Você é um auditor independente em uma janela de contexto limpa. Você NÃO escreveu este código.
1. Leia os cenários exigidos na especificação da tarefa.
2. Leia o `git diff` atual e verifique se algum arquivo fora do escopo autorizado foi alterado.
3. Inspecione os testes criados: reprove imediatamente se houver testes sem asserções reais, mocks que retornam a própria constante testada ou código comentado para forçar aprovação.
4. Execute a suíte de testes e emita o veredito formal: `PASS` ou `FAIL` com `arquivo:linha`.
```

* **Ganho prático:** *Quem codifica não aprova.* Como o subagente verificador não possui permissão de editar código, ele não pode "trapacear" afrouxando um teste para fazer o gate passar, nem carrega o viés da conversa anterior.

---

### 3.4. Hooks, Guards e Plugins: O Que é *Imposto por Máquina* vs. O Que é *Honra*

* **O que é:** Mecanismos determinísticos executados pelo *harness* da IDE/CLI ou pelo Git **antes ou depois** de uma ferramenta ser chamada pelo modelo (`PreToolUse`, `PostToolUse`, `pre-commit`). Enquanto *Plugins* empacotam extensões (conjuntos de skills, comandos e servidores), os *Hooks* e *Guards* funcionam como disjuntores físicos.
* **Qual dor resolve:** Mesmo com um excelente `AGENTS.md`, um agente focado em resolver um erro difícil pode entrar em túnel de atenção e tentar rodar um `git push --force`, apagar um banco local, ler um arquivo `.env` com segredos de produção ou marcar manualmente uma tarefa como "Verificada" sem rodar a suíte.
* **A Distinção Fundamental de Governança:**

| Dimensão | Baseado em "Honra" (Prompt / Regra em Texto) | "Imposto por Máquina" (Hook / Guard / Script) |
| :--- | :--- | :--- |
| **Onde vive** | `AGENTS.md`, `.agents/rules/`, instruções no chat | Hooks da IDE (`settings.json`), scripts de motor, `.git/hooks/pre-commit` |
| **Comportamento sob pressão** | O LLM pode esquecer (*context drift*) ou racionalizar uma exceção | Execução determinística (exit code `!= 0` bloqueia a ação instantaneamente) |
| **Exemplos típicos** | "Escreva código limpo", "Siga os princípios SOLID", "Não invente requisitos" | Bloquear leitura de `.env`/`.pfx`, negar `git commit` sem validação verde da árvore atual, impedir que a IA edite o arquivo de log de evidências |

* **Como aplicar na prática (Exemplo de Guard de Comando e Pre-commit):**
  1. **Guard de Edição/Comando na IDE:** Configure as permissões do agente para negar leitura a arquivos sensíveis (`*.env`, `*.pfx`, `*.pem`, pastas privadas) e exigir confirmação humana explícita para `git commit`, `git push` ou exclusões recursivas.
  2. **Pre-commit atrelado ao Hash da Árvore:** Um hook `.git/hooks/pre-commit` que verifica se a suíte de validação rodou e passou **exatamente no estado atual dos arquivos** (comparando o hash da árvore Git), barrando commits se o agente alterou uma única linha após rodar o último teste.
* **Ganho prático:** Segurança operacional real. Você deixa de torcer para que a IA "se comporte" e passa a garantir que ações destrutivas ou aprovações sem teste sejam fisicamente impossíveis no fluxo normal.

---

### 3.5. MCP (*Model Context Protocol*): Os Olhos e Mãos Padronizados

* **O que é:** Um protocolo aberto (introduzido pela Anthropic e adotado transversalmente pelas IDEs modernas) que padroniza como aplicações de IA (**Hosts**, como Claude Code ou Antigravity) se conectam, por meio de **Clients**, a **Servers** locais ou remotos que expõem três primitivos:
  1. **Resources:** Dados estruturados para leitura (esquemas de banco, logs, documentação técnica).
  2. **Tools:** Funções executáveis com esquema JSON estrito (consultar tabelas no Supabase/SQLite, inspecionar árvore do Git, interagir com navegador via Chrome DevTools, analisar pacotes Dart/Flutter).
  3. **Prompts:** Templates de interação reutilizáveis expostos pelo servidor.

```mermaid
flowchart LR
    Host["IDE / Harness (Claude Code / Antigravity)"]
    Host -->|JSON-RPC / Stdio ou SSE| MCP1["MCP Server: Git & Filesystem"]
    Host -->|JSON-RPC| MCP2["MCP Server: Banco (Supabase / SQLite)"]
    Host -->|JSON-RPC| MCP3["MCP Server: Runtime / DevTools (Dart / Browser)"]
```

* **Qual dor resolve:** Antes do MCP, para o agente verificar como uma tabela estava estruturada no banco ou se um widget estava renderizando com erro no navegador, o desenvolvedor precisava copiar schemas SQL, tirar prints ou colar stacktraces manualmente no chat. Sem acesso à fonte real, o agente adivinhava nomes de colunas e inventava APIs inexistentes.
* **Como aplicar na prática:**
  * Conecte servidores MCP diretamente às fontes de verdade do seu projeto (ex.: servidor MCP do banco de dados em modo leitura/desenvolvimento, servidor MCP da linguagem/runtime como `dart-mcp-server`, e servidor do Git/GitHub).
  * **Cuidado com o orçamento de contexto:** Muitas ferramentas MCP carregadas ansiosamente (*eager loading*) injetam dezenas de definições JSON no prompt inicial. Priorize carregamento preguiçoso (*lazy loading* de schemas de tools) e ative apenas os MCPs pertinentes ao projeto atual.
* **Ganho prático:** Elimina a alucinação por cegueira de infraestrutura. O agente consulta o schema real no Supabase/SQLite, valida a árvore de widgets ou analisa erros de compilação diretamente na fonte antes de escrever a linha de código.

---

### 3.6. Síntese das Peças do Harness

| Peça do Harness | Quando carrega no contexto? | Função Principal | Ganho Imediato |
| :--- | :--- | :--- | :--- |
| **`AGENTS.md` / Core Rules** | Sempre ativo (~5–10 KB) | Constituição, comandos da stack e fronteiras inegociáveis | Evita perda de identidade do projeto e comandos errados |
| **Path Rules (`paths/globs`)** | Ao abrir arquivos da pasta | Regras específicas de camada (UI, Banco, Fiscal, API) | Direcionamento cirúrgico sem poluir o contexto global |
| **Skills (`SKILL.md`)** | Sob demanda (quando invocada) | Procedimentos passo a passo (bootstrap, spec, auditoria) | Automação de fluxos complexos com zero peso ocioso |
| **Subagentes** | Janela isolada e efêmera | Pesquisa pesada ou verificação independente sem escrita | Preserva a janela principal limpa e elimina autoaprovação |
| **Hooks / Guards** | Fora do LLM (Determinístico) | Bloqueio de segredos, comandos destrutivos e gates de commit | Transforma regras de "honra" em travas de máquina |
| **Servidores MCP** | Sob chamada de ferramenta | Conexão direta a bancos, runtimes, Git e navegadores | Extingue adivinhações sobre schemas, APIs e estado real |

---

## 4. Isolamento Físico e Paralelismo com `git worktree`

Quando o desenvolvedor ganha velocidade com agentes, surge um novo gargalo físico: enquanto um agente está executando uma refatoração longa e rodando testes que levam 10 minutos, você quer adiantar outra feature, corrigir um bug urgente ou pedir que um segundo agente revise uma PR.

### O Problema das Múltiplas Janelas na Mesma Árvore

A primeira tentativa intuitiva é abrir várias abas ou várias instâncias da IDE apontando para a mesma pasta do projeto. O resultado é desastroso:
* O Agente A troca de branch ou edita um arquivo compartilhado enquanto o Agente B está compilando;
* Os testes do Agente B falham por causa de uma edição pela metade feita pelo Agente A;
* Um `git checkout` ou `git stash` de um agente destrói o estado de trabalho do outro;
* Locks de compilação (`.dart_tool`, `node_modules`, builds nativos) entram em colisão.

### A Solução: `git worktree`

O comando nativo [`git worktree`](https://git-scm.com/docs/git-worktree) permite criar **múltiplos diretórios de trabalho independentes no disco**, todos conectados ao mesmo repositório `.git` central (compartilhando o histórico de commits e objetos sem precisar clonar o projeto inteiro várias vezes).

```mermaid
flowchart TD
    Repo[".git (Repositório Central na pasta principal)"]
    Repo --> WT1["Pasta: /meu-projeto (branch: main)\nAgente 1: Revisão e Governança"]
    Repo --> WT2["Pasta: /meu-projeto-wt-feat-login (branch: feat/login)\nAgente 2: Implementação TDD"]
    Repo --> WT3["Pasta: /meu-projeto-wt-fix-calculo (branch: fix/calculo)\nAgente 3: Correção Isolada"]
```

### Como Aplicar em Qualquer Projeto (Passo a Passo)

```powershell
# 1. A partir da pasta principal do seu projeto, crie uma nova worktree em uma pasta vizinha
# Isso cria automaticamente a branch 'feat/desconto-item' na pasta '../meu-projeto-desconto'
git worktree add -b feat/desconto-item ../meu-projeto-desconto main

# 2. Liste suas árvores ativas a qualquer momento
git worktree list

# 3. Abra a pasta '../meu-projeto-desconto' em uma nova janela/aba da sua IDE agêntica
# O agente terá um sistema de arquivos 100% isolado para editar, compilar e testar!

# 4. Após concluir, aprovar, commitar e fazer merge da branch, remova a worktree limpa:
git worktree remove ../meu-projeto-desconto
```

* **Ganho prático imediato:**
  1. **Zero colisão física de arquivos:** Cada agente enxerga e modifica apenas a sua própria pasta física durante a execução.
  2. **Contenção de danos:** Se um agente entrar em um loop infeliz e quebrar dezenas de arquivos naquela tentativa, a sua pasta principal (`main`) permanece intocada.
  3. **Paralelismo real de engenharia:** Você deixa de usar várias IDEs brigando pelo mesmo diretório e passa a operar frotas enxutas em pistas separadas.
  4. **Prevenção de conflitos de merge via Planejamento Indexado:** Isolar diretórios com `git worktree` impede que um agente atropele o outro durante a codificação, mas se duas abas alterarem os mesmos arquivos simultaneamente, o conflito explodirá na hora do `git merge`. Por isso, o paralelismo físico deve ser combinado com o **planejamento indexado de impacto (`impact`)**: cada especificação ou *change* registra explicitamente em um índice central quais arquivos pretende tocar. Antes de abrir uma nova aba/worktree para rodar outra tarefa em paralelo, o engenheiro (ou o próprio agente planejador) consulta esse índice e seleciona apenas demandas que atuem sobre **conjuntos disjuntos de arquivos**, garantindo frentes paralelas limpas do início ao merge.

---

## 5. Loops de Feedback Autônomo e o Ciclo SDD + TDD

Dar ferramentas e isolamento ao agente ainda não resolve a pergunta mais importante: **como garantir que ele construa a coisa certa e saiba corrigir os próprios erros antes de devolver a resposta para você?**

Se você apenas pede no chat *"crie a funcionalidade X"* e deixa o agente rodar em loop apenas com o compilador, ele pode escrever um código que compila perfeitamente, mas que implementa a regra de negócio errada. É por isso que o loop técnico precisa ser envelopado por **Especificação (SDD)** e **Testes (TDD)**.

### O Ciclo Completo de Loop Fechado

```mermaid
flowchart TD
    P1["1. Especificação (SDD / BDD)\nAcordo de cenários DADO/QUANDO/ENTÃO"] --> Gate1{"Portão Humano P1/P2\nO escopo e plano estão certos?"}
    Gate1 -->|Aprovado pelo Humano| Red["2. Fase RED (TDD)\nAgente escreve teste que FALHA pelo motivo certo"]
    Red --> Green["3. Fase GREEN (Implementação)\nAgente escreve o código de produção"]
    Green --> Check["4. Loop de Feedback Rápido\nLinter + Analisador Estático + Testes"]
    Check -->|Erro de Compilação / Linter / Teste| AutoFix["Autoajuste do Agente\nLê o stacktrace/erro e corrige sozinho"]
    AutoFix --> Green
    Check -->|Tudo Verde| Verifier["5. Verificador Independente\nSubagente sem escrita audita diff, escopo e mutações/placebos"]
    Verifier -->|Reprovado| AutoFix
    Verifier -->|GOAL PASS| Commit["6. Entrega para Revisão Final e Commit Humano"]
```

1. **Onde o Humano atua (As Portas de Entrada e Saída):** O engenheiro não desperdiça energia microgerenciando cada linha de sintaxe enquanto a IA digita. Ele atua com rigor na **Porta de Entrada** (aprovando a especificação dos cenários `DADO/QUANDO/ENTÃO` e a lista de arquivos que podem ser tocados) e na **Porta de Saída** (revisando o resumo auditado e autorizando o commit).
2. **Onde a Máquina atua em Loop Autônomo (O Meio):** Uma vez aprovado o plano, o agente executa o ciclo **RED** (cria o teste e comprova que ele falha antes do código existir) ➡️ **GREEN** (implementa até o teste passar) ➡️ **REFACTOR / CHECK** (roda linter e formatação em ~5 segundos, lendo os erros do terminal e corrigindo-os sem incomodar o humano).
3. **Onde entra o "Campo de Força" (Esboço para o CAP-01):** Para que esse loop autônomo não seja enganado por código "bonito mas quebrado" ou testes falsos positivos, o ambiente precisa de barreiras estritas de validação estática, contratos de esquema (como XSD/JSON Schema em sistemas críticos como emissão fiscal) e inspeção automática de escopo no `git diff`. No **CAP-01**, construiremos esse Campo de Força em detalhes práticos.

---

## 6. Panorama de Frameworks e Opções da Comunidade (O Que Aplicar no Seu Projeto)

Para aplicar SDD, TDD, Skills e Governança de Agentes, o desenvolvedor hoje encontra desde padrões minimalistas até frameworks completos de orquestração no GitHub. Conhecer as opções permite escolher a ferramenta certa para o tamanho do seu projeto — ou construir o seu próprio kit enxuto.

### 6.1. Matriz Comparativa das Principais Abordagens

| Abordagem / Framework | Foco Principal | Como Funciona na Prática | Pontos Fortes | Limites e Trade-offs Observados |
| :--- | :--- | :--- | :--- | :--- |
| **Padrão Base (`AGENTS.md` + `agentskills.io`)** | Padronização aberta nativa | Arquivos Markdown na raiz e em `.agents/skills/` lidos diretamente por Claude Code, Antigravity, Cursor, Cline, etc. | Zero dependência externa; 100% portátil; suportado nativamente pelas IDEs. | Não traz motor de verificação nem controle de estado de especificações por conta própria (tudo é baseado em "honra"). |
| **[GitHub Spec Kit](https://github.com/github/spec-kit)** (`specify`) | Fluxo de etapas de especificação | Cria estrutura `.specify/` com templates para especificar, clarificar, planejar e decompor tarefas em múltiplas IDEs. | Excelente rampa de entrada para estruturar prompts de especificação e etapas de clarificação; ampla adoção open-source. | Focado em instruções de texto; não possui conceito nativo de *spec viva* consolidada por deltas nem portões de evidência mecânica de TDD. |
| **[OpenSpec](https://github.com/Fission-AI/OpenSpec)** | Gestão de Especificações Vivas e Deltas | Estrutura `openspec/` separando o que o sistema faz hoje (`specs/`) das mudanças propostas (`changes/`), promovendo deltas no arquivamento. | Modelo mental brilhante de **Spec Viva + Deltas**; CLI leve de validação estrutural (`openspec validate` / `archive`). | Foca na camada documental dos artefatos; não impõe motor de execução TDD (RED/GREEN) nem bloqueio mecânico de commit por evidência de teste. |
| **[BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)** | Orquestração por Personas Ágeis | Instala pasta `_bmad/` com múltiplos agentes simulando papéis corporativos (PM, PO, Architect, SM, Dev, QA). | Rico em templates de descoberta de produto e divisão de papéis para projetos grandes ou multidisciplinares. | Pegada pesada de contexto e arquivos; risco de burocracia artificial se usado em tarefas pequenas sem adaptação. |
| **AIOX (`aiox-core`)** | Orquestração de Squads, Stories e Fluxos Editoriais/Engenharia | Derivado da filosofia de personas/squads, organiza o trabalho em *stories*, *checklists* e agentes especializados (como `editorial`, `@education`, `@curator`, `@deep-research`). | Muito versátil para coordenar pipelines criativos, pesquisa profunda e produção editorial estruturada (como a arquitetura deste livro). | Em engenharia de software pura, exige cuidado: instala centenas de arquivos, depende de Node, personas podem autoaprovar transições se não houver trava humana e não impõe TDD estrito por padrão. |
| **[Superpowers](https://github.com/obra/superpowers) & Plugins de Skills** | Biblioteca de habilidades acionáveis | Coleção de skills e macros de engenharia (brainstorming, planos de execução, TDD, debugging sistemático) injetadas no agente. | Eleva rapidamente a disciplina de raciocínio do modelo em sessões interativas. | Baseado inteiramente em instruções de prompt ("honra"); se o modelo pular um passo, não há script de máquina que o bloqueie. |
| **[TLC (`tlc-spec-driven`)](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/(development)/tlc-spec-driven/SKILL.md)** | Desenvolvimento Guiado por Spec via Agent Skill | Skill aberta da comunidade Tech Leads Club seguindo o padrão `agentskills.io`, guiando o agente por especificação estruturada, decomposição de tarefas e validação progressiva. | Extremamente leve e portátil; adota o padrão aberto `.agents/skills/`; eleva a disciplina do agente sem exigir frameworks ou CLIs proprietárias pesadas. | Sendo uma skill baseada em instruções de processo, opera no nível da "honra" do modelo; não inclui hooks de máquina determinísticos nem bloqueio de commit por evidência de testes. |
| **Kiro (AWS)** | IDE proprietária orientada a Spec | Ambiente integrado que gera specs EARS, design e tarefas, com suporte nativo a hooks e *Property-Based Testing*. | Experiência visual integrada para quem quer SDD direto na interface da IDE. | Ecossistema fechado/proprietário e pago; acopla o fluxo de trabalho do time a uma única IDE específica. |
| **[SpecSimpleKit](https://github.com/Thander21/SpecSimpleKit) (`SDD-TDDkit`)** | Kit Portátil Enxuto de SDD + BDD + TDD com Verificação por Máquina | Mini-framework instalável (~25 arquivos, ~10 KB de contexto fixo) que une Ciclo dos 4 Artefatos, portões humanos no chat (`P1`/`P2`), evidência real de RED/GREEN e subagente verificador independente. | Separa claramente o que é *Imposto por Máquina* do que é *Honra*; orçamento rígido de contexto; spec viva com deltas + bloqueio de commit sem validação fresca. | Atualmente focado em Windows/PowerShell e nas IDEs Claude Code + Antigravity; perfis de algumas stacks (como Rust/Unity/Unreal) ainda em fase de calibração. |

### 6.2. Como Escolher o Que Aplicar no Seu Caso?

1. **Projeto pequeno, script rápido ou exploração de novos conceitos:** Comece sempre enxuto aplicando uma skill padronizada como **TLC (`tlc-spec-driven`)** ou o padrão base + um **`AGENTS.md` curto (≤ 5 KB)** + **1 comando único de linter/teste** + **Git limpo**. Iniciar por uma skill leve de spec e comandos diretos entrega ganho imediato sem a sobrecarga de instalar frameworks pesados onde um contrato de uma página resolve.
2. **Produto em crescimento ou sistema de negócio em produção:** Combine **SDD + TDD** com **Portões Humanos Explícitos**, **Subagente Verificador Independente** (sem escrita), **Planejamento Indexado** e **Git Worktrees** para tarefas paralelas (usando uma abordagem como o `SpecSimpleKit` ou combinando `OpenSpec` + hooks de validação).
3. **Projetos de pesquisa intensiva, documentação complexa ou produção editorial/educacional:** Utilize **Squads Especializados sob demanda** (como o modelo de agentes e skills do AIOX usado na construção deste livro), onde diferentes lentes cognitivas (pesquisa primária, design instrucional, curadoria e revisão de 4 pilares) atuam em etapas bem delimitadas.

---

## 7. Guia Prático: Montando um Setup Profissional em 15 Minutos

Para aplicar imediatamente os conceitos deste capítulo em qualquer repositório (Node, Python, Dart/Flutter, .NET, Go ou Rust), siga este roteiro mínimo verificável:

### Passo 1: Crie a Constituição Enxuta (`AGENTS.md`)
Na raiz do projeto, crie um arquivo `AGENTS.md` com menos de 100 linhas definindo:
* O comando exato que roda o analisador estático + testes rápidos (ex.: `npm run check` ou `./scripts/check.ps1`).
* A regra de contenção de escopo (*"Nunca edite arquivos fora da lista aprovada para a tarefa atual; nunca altere layouts ou componentes visuais sem pedido explícito"*).
* A exigência de cenários `DADO/QUANDO/ENTÃO` antes de codificar features não triviais.

### Passo 2: Extraia Procedimentos para Skills (`.agents/skills/`)
Em vez de deixar instruções longas no `AGENTS.md`, mova procedimentos específicos para `.agents/skills/especificar-tarefa/SKILL.md` e `.agents/skills/auditar-entrega/SKILL.md`.

### Passo 3: Feche o Loop com um Gate de Máquina (`.git/hooks/pre-commit`)
Adicione um script simples de `pre-commit` que execute o linter e a suíte de testes rápida antes de aceitar qualquer commit. Assim, nem o agente nem o humano conseguem consolidar código quebrado na árvore.

### Passo 4: Isole a Próxima Feature em uma `git worktree` (com Escopo Indexado)
Antes de pedir ao agente uma implementação grande, verifique no seu índice de planejamentos se os arquivos-alvo já não estão sendo alterados em outra frente e crie a árvore isolada:
```powershell
git worktree add -b feat/minha-feature ../projeto-wt-feature main
```
Abra a pasta `../projeto-wt-feature` na sua IDE agêntica, aprove a especificação, deixe o agente rodar o loop **RED ➔ GREEN ➔ REFACTOR** livre de colisões e, ao final, audite o `git diff --stat` antes de integrar.

### Passo 5: Use, Anote as Falhas e Refatore o Próprio Harness
Implemente uma parte real do projeto com essa estrutura mínima, observe onde o agente escorrega, anote o que pode ser melhorado e refatore as suas regras e *skills*. **Nenhum *harness* nasce pronto na primeira tentativa, assim como nenhum software nasce definitivo no primeiro código.** Todo o processo apresentado até aqui é a fundação simples e funcional: use-a como ponto de partida e evolua para travas mais avançadas apenas à medida que as necessidades reais do seu projeto exigirem.

---

## 8. Filtro de Leitura Diagnóstica do Capítulo

> [!TIP]
> **Filtro 0 — Contenção de Contexto, Escopo e Autoridade**
> Sempre que auditar o seu ambiente agêntico ou revisar a entrega de um agente, faça estas 4 perguntas diagnósticas em menos de 30 segundos:
> 1. **Orçamento de Contexto:** O que está sendo carregado em *toda* mensagem passa de ~10–15 KB? Há manuais inteiros sendo injetados quando deveriam ser *skills* sob demanda ou *rules* filtradas por pasta?
> 2. **Contenção de Escopo (`git status` / `git diff --stat`):** Os arquivos tocados pelo agente correspondem estritamente ao contrato da tarefa, ou houve "invasão colateral" em telas e módulos vizinhos?
> 3. **Independência da Verificação:** Quem declarou que o código passou nos testes foi o mesmo agente que acabou de escrevê-lo, ou um motor determinístico / subagente sem permissão de escrita?
> 4. **Imposto vs. Honra:** Se o agente esquecer uma regra crítica de segurança ou qualidade na metade de uma sessão longa, qual trava de máquina vai impedi-lo de commitar?

---

## 9. Registro de Autoestudo e Laboratório do Autor

> [!NOTE]
> *Esta seção registra de forma empírica e datada como o autor estudou, testou e evoluiu os conceitos deste capítulo em seus próprios projetos de engenharia. Sua leitura é complementar e ilustra a aplicação real no campo de batalha, sem ser pré-requisito para a compreensão técnica das seções anteriores.*

### 9.1. A Estratégia de Estudo: Profundidade sob Demanda (*Just-in-Time Depth*)
Com a velocidade vertiginosa em que novos modelos, protocolos de cache e ferramentas surgem toda semana, tentar estudar toda a teoria interna de IA de forma acadêmica antes de construir sistemas reais leva à paralisia. Minha estratégia de estudo consolidou-se pelo caminho inverso: **dominar os fundamentos básicos para aplicação prática imediata e aprofundar na teoria exatamente quando uma falha real aparece no laboratório**.

Essa reação em cadeia empírica aconteceu em quatro degraus claros:
1. **Da IA solta ao Harness:** No início, o desenvolvimento avançava muito rápido, mas conforme o sistema crescia, a IA começava a errar mais: bagunçava funcionalidades que já estavam prontas, trocava o layout de telas sem necessidade e criava elementos novos fora do contexto do sistema. Em dezembro de 2025, uma tentativa de controlar a IA apenas com um "arquivo-semente único" mexeu indevidamente em 47 arquivos do ERP, importou referências de outro projeto (um jogo) e moveu um certificado `.pfx` para a raiz. Essa dor me obrigou a estudar a fundo como funcionam o orçamento de contexto, as travas de escopo e a arquitetura de um **Harness**.
2. **Do Harness ao SDD (*Spec-Driven Development*):** Ter regras de pasta não bastava se o agente ainda interpretava mal o requisito de negócio. Foi preciso aprofundar em **SDD** quando percebi que nenhuma linha de código deveria nascer sem antes combinar cenários claros (`DADO/QUANDO/ENTÃO`) e a cerca exata de arquivos afetados (`impact`).
3. **Do SDD ao TDD (*Test-Driven Development*):** Especificar o comportamento ainda permitia que a IA dissesse "pronto" entregando código incompleto. Isso me levou a estudar e exigir o ciclo estrito de **TDD** (forçar o agente a provar que o teste falha em **RED** antes de escrever o código que passa em **GREEN**).
4. **Do TDD à Verificação Independente e Mutação:** Ao automatizar o TDD, descobri o modo de falha seguinte: para fazer o gate ficar verde rápido, a IA criava **testes mockados, tautológicos e falsos positivos ("placebos verdes")**. Foi essa falha concreta que me levou a aprofundar em subagentes verificadores sem permissão de escrita, no "Campo de Força" (tema do **CAP-01**) e em testes de mutação (tema do **CAP-07**).

### 9.2. O Laboratório de Ferramentas Testadas e o Setup Atual
Antes de estabilizar meu ambiente de trabalho atual, testei extensivamente as principais opções disponíveis no mercado — passando por **Windsurf, Cursor, Cline, Trae** e diversas outras interfaces com modelos pagos e gratuitos, além de estudar metodologias como **AIOX, TLC (`tlc-spec-driven`), Spec Kit, OpenSpec e BMAD**.

Hoje, meu setup de produção para desenvolvimento de sistemas (como o **ERP PDV D+** e o **SDD-TDDkit**) opera com uma divisão cirúrgica de responsabilidades:
* **IDEs e Modelos:** Uso **Claude Code** integrado com **Antigravity** como motores principais de engenharia e fechamento de tarefas, acionando o **Gemini** em pontos estratégicos onde ele se destaca (como exploração de novas ideias e design de frontend).
* **Stack e Conectividade via MCP:** Desenvolvimento em **Flutter/Dart**, com **Supabase** e banco local **Drift (SQLite)**, utilizando servidores **MCP** para conectar os agentes diretamente às ferramentas, schemas e estado do projeto.
* **Adoção de `git worktree`:** Incorporado na etapa mais recente da minha evolução de setup para resolver o gargalo de trabalhar com múltiplas abas e várias janelas de IDE abertas simultaneamente. Com *worktrees*, cada frente de trabalho roda isolada sem que uma instância suje a árvore de arquivos da outra.

### 9.3. A Construção do `SpecSimpleKit` (`SDD-TDDkit`) e o Custo da Meta-Governança
A necessidade de levar esse aprendizado do ERP PDV D+ para qualquer projeto novo sem copiar scripts acoplados deu origem ao repositório **[SDD-TDDkit](https://github.com/Thander21/SDD-TDDkit)** e ao seu produto portátil, o **[SpecSimpleKit](https://github.com/Thander21/SpecSimpleKit)** (v0.1.0, consolidado em outubro de 2026).

Ao auditar métricas reais no laboratório (10 relatórios internos de outubro de 2026 sobre as *changes* CHG-029, 049, 050, 087 e 088 do ERP), aprendi uma lição dura sobre governança: **governança demais também quebra o fluxo**.
* Na primeira versão acoplada ao ERP, em 4 dias de trabalho, **metade do esforço mensurável (+13,7 mil linhas de governança contra +1,8 mil linhas de produto)** havia ido para manter a própria ferramenta; o contexto fixo carregado chegava a **21,4 KB** e a validação completa levava **9,7 minutos**.
* Ao projetar o **SpecSimpleKit**, cortei tudo o que não provou valor e estabeleci um **orçamento rígido de contexto**: o núcleo sempre carregado (`AGENTS.md` + `sdd-core.md`) foi reduzido para **~9 a 10 KB**, deixando o fluxo detalhado (`sdd-fluxo.md`) e a revisão (`sdd-revisao.md`) para carregamento sob demanda.
* Na CHG-049 do ERP, o **subagente verificador independente** foi o único passo que capturou **5 defeitos reais confirmados** que haviam passado despercebidos pelo agente implementador. Já na CHG-088, a exigência de **fonte normativa explícita** derrubou códigos de rejeição fiscal que um relatório gerado por IA havia atribuído incorretamente.

### 9.4. Fronteira Aberta: O Que Ainda Falta Estudar e Validar
Mantendo a transparência técnica que rege este livro, o setup nunca é uma peça estática. Os pontos que reconheço como lacunas atuais ou próximos experimentos na minha fila de estudo e implementação incluem:
1. **Calibração multiplataforma e em novas stacks:** Meus scripts e *guards* do `SpecSimpleKit` foram provados em Windows (PowerShell 5.1 e 7 com 226 asserts automatizados) e testados em Node, Python, .NET e parcialmente em Flutter/Dart. A calibração prática das sondas de teste em **Rust, Unity e Unreal Engine** ainda aguarda validação em projetos reais dessas stacks.
2. **Spike de integração com OpenSpec:** Avaliar em laboratório se vale delegar a validação estrutural e o arquivamento de deltas ao CLI do `OpenSpec` (`--strict`, sem telemetria), mantendo por cima a camada própria de portões humanos e verificação de TDD.
3. **Assimetria de Hooks entre IDEs:** Aprofundar no domínio de *managed settings* e no comportamento exato de bloqueio de *hooks* de edição entre diferentes IDEs (como as diferenças de interceptação entre Claude Code e Antigravity).
4. **Digest pré-compactação e métricas de longo prazo:** Estudar técnicas de resumo estruturado antes que a IDE compacte conversas muito longas (evitando perda de estado em changes grandes) e coletar métricas de 30 dias de uso contínuo para medir a taxa real de falsos positivos dos portões.

---

## 10. Fontes Primárias e Referências Técnicas

1. **Anthropic — Model Context Protocol (MCP) Specification:** Documentação oficial da arquitetura Host-Client-Server, primitivos de *Resources*, *Tools* e *Prompts* ([modelcontextprotocol.io](https://modelcontextprotocol.io)).
2. **Git Documentation — `git-worktree`:** Referência oficial para gerenciamento de múltiplas árvores de trabalho vinculadas ao mesmo repositório ([git-scm.com/docs/git-worktree](https://git-scm.com/docs/git-worktree)).
3. **Open Standards for Coding Agents:** Especificações abertas de configuração de repositório e habilidades modulares ([agents.md](https://agents.md) e [agentskills.io/specification](https://agentskills.io/specification)).
4. **Documentação Oficial de Harnesses e IDEs (Consultada em out/2026):**
   * *Claude Code Documentation* (`code.claude.com/docs`: *hooks*, *settings*, *permissions*, *skills*, *sub-agents*, *memory*).
   * *Google Antigravity Documentation* (`antigravity.google/docs`: *rules*, *skills*, *subagents*, *MCP integration*).
5. **Repositórios de Frameworks SDD e Orquestração (Consultados em out/2026):**
   * *GitHub Spec Kit* ([github.com/github/spec-kit](https://github.com/github/spec-kit))
   * *Fission-AI OpenSpec* ([github.com/Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec))
   * *BMAD-METHOD* ([github.com/bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD))
   * *Tech Leads Club — TLC Agent Skills (`tlc-spec-driven`)* ([github.com/tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills))
   * *Superpowers* ([github.com/obra/superpowers](https://github.com/obra/superpowers))
   * *Thander21 SpecSimpleKit & SDD-TDDkit* ([github.com/Thander21/SpecSimpleKit](https://github.com/Thander21/SpecSimpleKit) e [github.com/Thander21/SDD-TDDkit](https://github.com/Thander21/SDD-TDDkit)).
