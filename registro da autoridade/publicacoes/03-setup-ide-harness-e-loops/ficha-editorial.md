# Preparação editorial — CAP-00: Setup, IDE, harness, git e loops

**ID:** FIC-CAP-00. **Revisão:** r03 — 26/10/2026. **Origem:** estudo.
**Contrato:** ciclo editorial completo (`*interview`, `*brief`, `*write`, `*review`, `*refine` e `*proof`) executado com aprovação e intervenções autorais em 25–26/10/2026.
**Acompanhamento:** [mapa de estudos](../MAPA_DE_ESTUDOS.md#acompanhamento-e-vínculos). **Base:** [documento-base CAP-00](documento-base.md) e [Parte 0 — O Setup do Engenheiro Agêntico](../README.md#1-visão-geral-das-8-partes-estruturantes).

---

## 1. Intenção, Leitor e Recorte Pedagógico

* **Pergunta central:** Como estruturar um ambiente profissional de desenvolvimento onde agentes de IA operam com regras claras, contexto controlado, ferramentas delimitadas e loops de validação contínua sem degradar a base de código à medida que o sistema cresce?
* **Leitor-alvo:** Desenvolvedor ou engenheiro que já utiliza LLMs/IDEs com IA na prática e busca transição para a **Engenharia Agêntica** — saindo da interação ad-hoc por chat para um ecossistema governado, previsível e reproduzível em qualquer stack.
* **Ponto de partida declarado pelo autor (25/10/2026):** Domínio prático e funcional de todos os componentes do setup (IDEs agênticas, `AGENTS.md`, rules, skills, subagentes, MCP, SDD, TDD e `git worktree`), guiado pela heurística de **aprofundamento sob demanda (*Just-in-Time Depth*)**: devido à alta velocidade de mudança nas ferramentas e modelos, o autor prioriza a aplicação prática e aprofunda nos fundamentos teóricos exatamente quando esbarra em um modo de falha real:
  1. *Avanço rápido inicial vs. degradação na escala:* sistemas cresciam rápido no início, mas a IA passava a errar mais, bagunçar código pronto, alterar layouts de tela sem pedido e criar elementos fora do contexto ➡️ motivou o estudo e adoção do **Harness**.
  2. *Falta de acordo prévio sobre o escopo:* regras soltas não impediam desvios de requisito ➡️ motivou a adoção do **SDD** (*Spec-Driven Development*).
  3. *Especificação sem prova executável:* o agente declarava tarefas prontas sem garantir funcionamento ➡️ motivou a exigência de **TDD** (*RED → GREEN → REFACTOR*).
  4. *Complacência e falsos positivos:* a IA criava testes mockados/tautológicos ("placebos verdes") para satisfazer o loop ➡️ motivou a criação de **Campo de Força**, **Subagentes Verificadores Independentes** (sem permissão de escrita) e auditoria de mutação.
* **Contribuição pretendida (Didática Autônoma — `@education`):**
  * **Understanding by Design (Wiggins):** O leitor deve terminar o capítulo capaz de montar do zero um *harness* mínimo e portátil em qualquer projeto, compreendendo o papel de cada peça, o ganho real que ela entrega e como evitar a sobrecarga de contexto (*context bloat*).
  * **Controle de Carga Cognitiva (Sweller):** Separar claramente (a) a **anatomia funcional** que não envelhece (janela de contexto, perda de foco/*context drift*, isolamento de estado e determinismo vs. probabilidade) de (b) **ferramentas e frameworks específicos**, apresentados em matriz comparativa clara para que o leitor escolha o que aplicar.
  * **Princípios de Merrill:** Estruturar cada componente no ciclo *Problema Real (Dor) → Conceito e Peça → Exemplo Prático Universal → Ganho Obtido e Limites*.

---

## 2. Escopo e Arquitetura do Capítulo (`*brief`)

### O que está incluído no corpo técnico (Agnóstico e Aplicável a Qualquer Projeto)

1. **Da Conversa Solta à Engenharia Agêntica (Por que a IA degrada quando o projeto cresce):**
   * Anatomia funcional do modelo sob a ótica do engenheiro: janela de contexto (*context window*), mecanismo de atenção, perda de foco (*context drift* / *lost in the middle*), custo/latência de tokens e orçamento de contexto (*context budget*).
   * O sintoma clássico de falha sem *harness*: regressões silenciosas, refatorações não solicitadas, alteração indevida de UI e invenção de arquivos fora de contexto.
2. **Anatomia do Harness (As Peças da Armadura e Como Aplicá-las):**
   * Explicação estruturada peça por peça — **O que é**, **Qual falha resolve**, **Exemplo prático universal** e **Ganho real**:
     * **Constitution / Regras de Repositório (`AGENTS.md`, `CLAUDE.md`, `.agents/rules/`):** Regras invariantes sempre carregadas vs. regras carregadas sob demanda por caminho/glob (`paths`).
     * **Skills (`SKILL.md` / Agent Skills):** Empacotamento de fluxos de trabalho repetíveis sob demanda para não poluir o contexto base.
     * **Subagentes Especializados:** Isolamento de janela de contexto e separação de poderes (ex.: agente implementador vs. subagente verificador somente-leitura que não pode editar código para mascarar erro).
     * **Hooks, Guards e Plugins:** Diferença crucial entre o que é **Honra** (instrução em texto que o modelo pode ignorar) e o que é **Imposto por Máquina** (hooks de pré-execução/edição, bloqueio de comandos destrutivos, proteção de segredos e pre-commit).
     * **MCP (*Model Context Protocol*):** Conexão padronizada com banco de dados, sistema de arquivos, documentação viva e ferramentas externas sem gambiarras de prompt.
3. **Isolamento Físico e Paralelismo com `git worktree`:**
   * O problema de usar múltiplas abas/janelas de IDE sobre a mesma árvore de arquivos (colisão de edições, locks, sujeira no *working tree*).
   * Como estruturar `git worktree` na prática para rodar agentes em paralelo (ex.: uma feature, um bugfix e uma revisão acontecendo simultaneamente em diretórios isolados compartilhando o mesmo histórico Git).
4. **Loops Fechados de Automação e Metodologias Guiadas (SDD + TDD):**
   * O ciclo de autoajuste: *Especificação (SDD) ➡️ Teste que falha (RED) ➡️ Implementação (GREEN) ➡️ Linter/Check rápido ➡️ Verificação Independente*.
   * Esboço prático da aplicabilidade do Campo de Força (preparando o terreno para o aprofundamento completo no **CAP-01**).
5. **Panorama de Ecossistemas e Frameworks (O que usar no mercado e em projetos próprios):**
   * Análise comparativa e casos de uso de soluções abertas e autorais:
     * **Padrões Abertos de Base:** `AGENTS.md`, `agentskills.io`.
     * **Frameworks da Comunidade e Mercado:** **GitHub Spec Kit**, **OpenSpec**, **BMAD-METHOD**, **AIOX (`aiox-core`)**, **Kiro**, **Superpowers** e **TCL** (otimização/compressão de contexto e tarefas).
     * **Abordagem de Kit Portátil Enxuto (`SpecSimpleKit` / `SDD-TDDkit`):** Como combinar SDD + BDD + TDD com orçamento estrito de contexto (~10 KB fixos) e portões humanos explícitos.
6. **Registro de Autoestudo e Laboratório do Autor (Seção Empírica Dedicada):**
   * Relato honesto e datado da trajetória experimental do autor:
     * Testes práticos em múltiplas IDEs e agentes (Windsurf, Cursor, Cline, Trae, modelos pagos e gratuitos) até a convergência atual no par **Claude Code + Antigravity**, com **Gemini** aplicado cirurgicamente para ideação e design de frontend.
     * Integração real na stack **Flutter/Dart + Supabase + Drift (SQLite)** conectada via MCPs e adoção de `git worktree` para substituir múltiplas IDEs abertas no mesmo diretório.
     * Lições medidas no laboratório (ERP PDV D+ e `SDD-TDDkit`): o fracasso das "sementes de arquivo único" (como o incidente de dez/2025 que alterou 47 arquivos indevidamente), o custo do excesso de meta-governança quando as regras passam do orçamento, e a distinção prática entre *Imposto por Máquina* e *Honra*.
     * **Fronteira de Estudo Aberta (O que ainda falta aprofundar/aplicar):** calibração em novas stacks (Rust, Unity, Unreal), spike de integração com `OpenSpec` na camada de artefatos, métricas de longo prazo de falsos positivos, digest pré-compactação de contexto e testes de propriedades/mutação avançados.

### O que fica fora deste recorte
* Detalhamento profundo de validação fiscal por XSD/NFC-e e os 3 níveis do Campo de Força no PDV D+ (pertencem ao **CAP-01**).
* Formalização avançada de BDD e pirâmide/troféu de testes (pertencem ao **CAP-04** e **CAP-06**).
* Implementação matemática de testes de mutação e Property-Based Testing (pertencem ao **CAP-07**).
* Governança corporativa em larga escala e suítes de Evals estatísticos (pertencem ao **CAP-19**).

---

## 3. Fontes Primárias e Técnicas Selecionadas

| ID | Fonte / Documentação | Contribuição e Limite no Capítulo |
| :--- | :--- | :--- |
| **TEC00-01** | **Anthropic Model Context Protocol (MCP) Specification** ([modelcontextprotocol.io](https://modelcontextprotocol.io)) | Fundamenta a arquitetura cliente-servidor (Host, Client, Server), recursos, prompts e tools para conexão padronizada de agentes. |
| **TEC00-02** | **Git Documentation — `git-worktree`** ([git-scm.com/docs/git-worktree](https://git-scm.com/docs/git-worktree)) | Fundamenta o isolamento físico de árvores de trabalho compartilhando o mesmo diretório `.git` para execução paralela de agentes. |
| **TEC00-03** | **Padrões Abertos de Agentes (`AGENTS.md` & `agentskills.io`) + Docs Oficiais Claude Code / Antigravity** | Sustentam a distinção técnica entre instruções sempre ativas (`AGENTS.md`/rules), habilidades carregadas sob demanda (`SKILL.md`), subagentes e hooks de execução. |
| **TEC00-04** | **Repositórios de Frameworks SDD/Agênticos (Spec Kit, OpenSpec, BMAD, AIOX, Superpowers)** | Base para a matriz comparativa de abordagens de mercado (artefatos, portões, pegada de arquivos e verificação), conforme levantamento de 11/10/2026. |
| **TEC00-05** | **Acervo Local: `SDD-TDDkit` / `SpecSimpleKit` (`Metodologia SDD.ai`, v0.1.0, 12/10/2026)** | Fonte empírica para o Registro de Autoestudo e exemplos de orçamento de contexto (9–10 KB), Ciclo dos 4 Artefatos e matriz *Imposto por Máquina vs. Honra*. |

---

## 4. Critérios de Qualidade e Evidência Esperada

1. **Autonomia Didática (Pilar 2):** Qualquer desenvolvedor, independentemente de conhecer o autor ou o ERP PDV D+, deve conseguir aplicar o passo a passo de configuração (`AGENTS.md` enxuto + 1 rule modular + 1 skill + 1 guard/hook + fluxo em `git worktree` + loop SDD/TDD) em seu próprio projeto.
2. **Rigor Factual e Não-Alucinação (Pilar 1):** Toda menção às ferramentas do autor (`SpecSimpleKit`, AIOX, PDV D+, testes com Cursor/Windsurf/Cline/Trae/Claude/Antigravity/Gemini) deve refletir estritamente o que foi relatado na entrevista de 25/10/2026 e documentado nas fontes locais, preservando com transparência o que já funciona e o que ainda é fronteira de estudo.
3. **Filtro Diagnóstico em Ação:** Aplicação explícita do *Filtro de Contenção de Contexto e Escopo* (verificar orçamento de contexto, restrição de ferramentas de subagentes e isolamento de árvore via Git).
4. **Conferência de Preservação, Prova Final (`*proof`) e Exportação LinkedIn:** A versão base anterior estava segura no Git (commit `e1b4e59`). Em 26/10/2026, o capítulo passou por revisão dos 4 Pilares (`*review`), integração das adições autorais (`*refine`: Planejamento Indexado na Seção 4, destaque do TCL na Seção 6 e Passo 5 de refatoração contínua do harness na Seção 7) e prova técnica final (`*proof`), gerando também o artefato [`linkedin-artigo-pronto.html`](linkedin-artigo-pronto.html) pronto para copiar e colar no editor de artigos e no feed do LinkedIn sem tags `.md`.

