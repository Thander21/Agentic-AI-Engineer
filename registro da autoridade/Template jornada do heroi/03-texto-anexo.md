# 03. Texto anexo — A classe: engenheiro agêntico

[Etapa da jornada](03-a-classe-engenheiro-agentico.md) · [Índice](README.md) · [Mapa de origem](MAPA_ORIGEM.md)

Este anexo reúne 6 trechos: 2 principais e 4 cópias relacionadas. A organização abaixo identifica o que a conversa já oferece e o que ainda precisa ser aprofundado.

As sínteses são uma leitura editorial do material. Os blocos identificados como fonte preservam literalmente perguntas, respostas, exemplos e versões anteriores; sugestões da outra IA não passam a ser decisões aprovadas ou resultados comprovados por estarem neste anexo.

## Mapa de aprofundamento

| Assunto | O que já temos | O que aprofundar |
| --- | --- | --- |
| [Orquestrar, direcionar e tomar decisões](#assunto-01) | Você pede uma formação orientada à decisão e à condução dos agentes. A IA propõe um comparativo de competências. | Converter a descrição do papel em atividades observáveis, sem assumir como correto todo o contraste com a formação tradicional. |
| [Contexto, avaliações e governança de agentes](#assunto-02) | Há um módulo explícito de engenharia de contexto, avaliações de agentes e rastreabilidade das alterações. | Delimitar se a formação abrangerá apenas desenvolvimento com agentes ou também a construção de sistemas agênticos. |
| [Pré-requisitos para assumir esse papel](#assunto-03) | A revisão da grade aponta leitura, runtime, modelo físico e assincronismo como lacunas relevantes. | Relacionar cada responsabilidade pretendida ao conhecimento e à prática necessários para exercê-la. |

## Texto de referência por assunto

<a id="assunto-01"></a>

### 1. Orquestrar, direcionar e tomar decisões

**O que já temos:** Você pede uma formação orientada à decisão e à condução dos agentes. A IA propõe um comparativo de competências.

**Para aprofundar:** Converter a descrição do papel em atividades observáveis, sem assumir como correto todo o contraste com a formação tradicional.

<a id="fonte-f024"></a>

#### F024 — Pedido de uma grade para orquestrar e decidir

Origem histórica: conversa original, linhas 437–438. Trecho principal desta etapa.

<!-- FONTE: F024 INICIO -->
> Com base no que discutimos e os para mtos levantados análise a grade curricular de um curso de engenharia de software e monte a nossa grade prática retira tópicos de programação já que nessa área o código é gerado pela ia o engeniro tem que entender como orquestrar, responder, direcionar e tomar todas as decisões
> 

<!-- FONTE: F024 FIM -->

<a id="fonte-f032"></a>

#### F032 — Comparação de papéis e competências pretendidas

Origem histórica: conversa original, linhas 540–549. Trecho principal desta etapa.

<!-- FONTE: F032 INICIO -->
> Comparativo: Grade Tradicional vs. Grade Prática do Orquestrador
> Dimensão	Engenharia Tradicional (Foco na Digitação)	Engenharia Moderna (Foco na Decisão)
> Atividade Principal	Escrever código, loops, classes e funções	Especificar requisitos em contratos e avaliar saídas
> Design de Software	Foco em padrões estruturais (ex.: Singleton, Visitor)	Foco em fronteiras de domínio, contratos e resiliência
> Garantia de Qualidade	Testes manuais ou testes unitários triviais de sintaxe	BDD, testes de propriedade e quality gates automatizados
> Dados e Persistência	Normalização até a 3ª forma normal e queries CRUD	Níveis de isolamento, concorrência, idempotência e sincronização
> Papel da IA	Ferramenta de autocompletar na IDE	Agente orquestrado sob restrições estritas de engenharia
> Habilidade Decisiva	Velocidade de digitação e memorização de APIs	Clareza analítica para julgar trade-offs de arquitetura
> Quer que eu monte o plano detalhado do Módulo 1 (Engenharia de Especificação) com exercícios práticos de orquestração de IA?
> 

<!-- FONTE: F032 FIM -->

<a id="assunto-02"></a>

### 2. Contexto, avaliações e governança de agentes

**O que já temos:** Há um módulo explícito de engenharia de contexto, avaliações de agentes e rastreabilidade das alterações.

**Para aprofundar:** Delimitar se a formação abrangerá apenas desenvolvimento com agentes ou também a construção de sistemas agênticos.

<a id="fonte-f031"></a>

#### F031 — Orquestração e governança de agentes

Origem histórica: conversa original, linhas 531–539. Cópia relacionada para este assunto. Destino principal: [anexo 09](09-texto-anexo.md#fonte-f031).

<!-- FONTE: F031 INICIO -->
> Módulo 7: Orquestração de Agentes e Governança de IA
> Objetivo: Dominar o fluxo de comando, supervisão e avaliação contínua de inteligências artificiais trabalhando no ecossistema de engenharia.
> 
> Engenharia de Contexto e Harness de Agentes: Arquitetura de arquivos de contexto, regras de escopo (.cursorrules, instruções de projeto) e limites de atenção de LLMs.
> 
> Pipelines de Avaliação Automatizada (Evals): Criação de testes de regressão que avaliam não apenas o software, mas a própria assertividade dos prompts e especificações dos agentes.
> 
> Governança Técnica e Auditoria: Rastreabilidade de alterações geradas por agentes, verificação de conformidade de licenças de código aberto e auditoria de segurança de artefatos gerados.
> 

<!-- FONTE: F031 FIM -->

<a id="assunto-03"></a>

### 3. Pré-requisitos para assumir esse papel

**O que já temos:** A revisão da grade aponta leitura, runtime, modelo físico e assincronismo como lacunas relevantes.

**Para aprofundar:** Relacionar cada responsabilidade pretendida ao conhecimento e à prática necessários para exercê-la.

<a id="fonte-f034"></a>

#### F034 — Lacuna de leitura e auditoria

Origem histórica: conversa original, linhas 562–579. Cópia relacionada para este assunto. Destino principal: [anexo 10](10-texto-anexo.md#fonte-f034).

<!-- FONTE: F034 INICIO -->
> 1. Literacia de Leitura (Saber Ler Código 
> ≠
> 
> = Saber Digitar Código)
> O Gap: Eliminar a digitação manual de sintaxe não significa eliminar a necessidade de ler e rastrear código fluentemente.
> 
> O Risco na Tomada de Decisão: A IA vai gerar código com bugs sutis de lógica, loops com complexidade assintótica oculta (
> O
> (
> N
> 2
> )
> O(N 
> 2
>  )) ou vazamento de conexões. Se o engenheiro orquestrador não consegue bater o olho em um trecho de código gerado e apontar: "aqui você está abrindo uma transação no banco antes de fazer uma chamada HTTP externa", a spec falha na implementação.
> 
> O que falta: Treinamento deliberado em Auditoria e Leitura Crítica de Código, focado em fluxo de controle, variáveis de escopo e chamadas assíncronas.
> 

<!-- FONTE: F034 FIM -->

<a id="fonte-f035"></a>

#### F035 — Lacunas de máquina, runtime e assincronismo

Origem histórica: conversa original, linhas 580–600. Cópia relacionada para este assunto. Destino principal: [anexo 07](07-texto-anexo.md#fonte-f035).

<!-- FONTE: F035 INICIO -->
> 2. O Modelo Físico da Máquina (Onde a Computação Acontece)
> O Gap: A grade vai direto para conceitos avançados como Circuit Breakers e Concorrência, mas uma pessoa sem base técnica não sabe o que é um processo do sistema operacional.
> 
> O Risco na Tomada de Decisão: Como especificar níveis de isolamento de banco de dados se a pessoa não entende a diferença entre ler um dado na memória RAM (nanossegundos) e buscar um dado no disco ou pela rede (milissegundos)? Decisões de arquitetura são puramente gestão de latência e consumo de recursos.
> 
> O que falta: Computação Pragmática: CPU (ciclos de processamento), Memória (Stack vs. Heap, ponteiros e referências), Disco (escrita sequencial vs. aleatória) e Rede (sockets, latência, perda de pacotes).
> 
> 3. Ambiente de Execução e "Chão de Fábrica" (CLI, Redes e Contêineres)
> O Gap: A grade salta do documento de requisitos para padrões arquiteturais abstratos, ignorando o ecossistema onde o código de fato roda.
> 
> O Risco na Tomada de Decisão: O código gerado pela IA precisará ser executado, testado e empacotado. Se a pessoa não domina terminal (CLI), variáveis de ambiente, portas de rede (TCP/UDP), permissões e contêineres (Docker), ela fica travada no primeiro erro de runtime (Connection Refused, Port 8080 already in use, CORS error).
> 
> O que falta: Engenharia de Runtime: Uso de linha de comando, isolamento com contêineres, inspeção de portas e configuração de ambientes de execução.
> 
> 4. Assincronismo e Gerenciamento de Estado
> O Gap: A maioria das falhas graves de sistemas modernos não decorre de regras de negócio erradas, mas de problemas temporais.
> 
> O Risco na Tomada de Decisão: A IA frequentemente gera códigos que causam deadlocks em bancos de dados ou criam condições de corrida (race conditions) em memória. Uma pessoa sem bagagem técnica tende a achar que o computador executa tudo de forma síncrona e linear, linha após linha.
> 
> O que falta: Entendimento visual e prático de Threads, Event Loops, promessas/tarefas assíncronas e concorrência na vida real.
> 

<!-- FONTE: F035 FIM -->

<a id="fonte-f065"></a>

#### F065 — Definição pessoal da jornada de estudo e autoria

Origem histórica: conversa original, linhas 1092–1094. Cópia relacionada para este assunto. Destino principal: [anexo 01](01-texto-anexo.md#fonte-f065).

<!-- FONTE: F065 INICIO -->
> Sim
> Como o livro vai ser o meu próprio caso de estudo, onde eu vou evoluir e, em consequência, vou documentar e vou escrever e vou exemplificar tudo aquilo que eu estou aprendendo para poder fazer cada capítulo do livro, que é o que eu vou aprender. Eu precisava de uma sequência lógica, estruturada e ordenada, onde uma pessoa técnica, com uma bagagem grande de conhecimento na área de tecnologia, mas com pouca experiência em criação de código, pudesse, eh, seguir essa sequência de estudo e pudesse realmente se tornar, eh, um engenheiro, eh, orquestrador.
> 

<!-- FONTE: F065 FIM -->

---

## Entrevista de elicitação — 2026-12-27 (Edição #03)

## Pergunta 1 — O que você quer ser como engenheiro agêntico? (conduzir desenvolvimento com agentes, construir sistemas agênticos ou combinar os dois?)

> Liberdade de criação entender os fluxo necessário e poder tomar a decisão do que deve ser implementadas sem me restringir usando o que melhor se encaixa para entregar valor e não ferramenta.

Leitura: não é um dos dois escopos isolados; é liberdade de criação com entendimento dos fluxos necessários, decisão do que implementar sem se restringir a ferramenta — escolher o que melhor se encaixa para entregar valor, não a ferramenta pela ferramenta.

## Pergunta 2 — Situação concreta em que ferramenta/fluxo restringiu e a decisão foi pelo valor?

> Sim o primeiro passo que me fez entrar nesse mundo e studar foi o CRM interno da empresa que não atendia os fluxos tendo diversos documentos espalhados e informações em outros sistemas, a ideia de poder juntar tudo em um só lugar sem depender de ninguém ou de sistemas caríssimos que ainda precisariam de adaptação

Leitura: a porta de entrada foi o CRM interno da empresa dele, que não atendia os fluxos: documentos espalhados e informações em outros sistemas. A ideia que o puxou para estudar: juntar tudo num só lugar, sem depender de ninguém nem de sistemas caríssimos que ainda precisariam de adaptação.

## Pergunta 3 — O que fez com a ideia? Estudou o quê, construiu algo?

> O primeiro ponto foi fazer um crm com lowcode integrando outros sistemas com API e lendo planilhas para prtar os dados de todos os lugares, isso ajudou a entender melhor o processo e melhorar pra redesenhar tudo em um local

Leitura: primeiro construiu um CRM em low-code integrando outros sistemas via API e lendo planilhas para importar os dados de todos os lugares. Isso ajudou a entender melhor o processo e a redesenhar tudo num local só.

## Pergunta 4 — O que o CRM low-code resolveu e onde bateu no limite?

> Resolveu a leitura de todos espelhados agora tínhamos os dados dos clientes em um só lugar, o financeiro e os registros, mas ainda faltava mais o suporte, implantação, comercial e isso fazer sozinho era demorado ou caro para contratar uma equipe completa

Leitura: resolveu a leitura espelhada de tudo — dados dos clientes, financeiro e registros num lugar só. Faltavam suporte, implantação e comercial; fazer sozinho era demorado, contratar equipe completa era caro.

## Pergunta 5 — Foi aí que os agentes entraram? Primeiro uso?

> Sim foi aí que usamos o desenvolvimento para criar de forma mais rápida o que faltava e integrar as outras área, fazendo fluxos automatizados onde era devidos e sistemas completos onde era necessário

Leitura: agentes entraram pelo desenvolvimento — criar mais rápido o que faltava e integrar as outras áreas, com fluxos automatizados onde era devido e sistemas completos onde era necessário. Ou seja, os dois escopos, escolhidos caso a caso pelo valor.

## Pergunta 6 — O que não delega ao agente e o que delega sem medo?

> Com o estudo aprofundado e conhecimento de AI como foi falado nos aritofa anterios o harness hoje delego 90% a ia, a minha parte de ler elaborar refazer e explicar além de só aprovar quando está tudo correto e a ia constrói além de validações e testes a cada noa implantacao

Leitura: com estudo aprofundado e o harness (tema dos artigos anteriores), hoje delega 90% à IA. A parte dele: ler, elaborar, refazer e explicar, e só aprovar quando está tudo correto. A IA constrói, com validações e testes a cada nova implantação.

## Pergunta 7 — O que ainda falta aprender/demonstrar? Onde está no começo da árvore?

> Conhecimento avançado, apesar de saber bem sobre diversos pontos do negócio e de tecnologia os pontos mais avançados ainda travam precisando aprender no meio do caminho antes de tomar uma decisão, então só paramos em pontos críticos onde a experiência que ainda não tenho por completo realmente conta, mas o aprendizado é constante

Leitura: falta conhecimento avançado. Sabe bem negócio e tecnologia, mas os pontos mais avançados ainda travam e exigem aprender no meio do caminho antes de decidir. Só para em pontos críticos, onde a experiência que ainda não tem por completo realmente conta. Aprendizado constante.

## Arco da edição (síntese da entrevista, 2026-12-27)

Classe escolhida não é ferramenta: é liberdade de criação e decisão pelo valor. Origem: CRM interno que não atendia os fluxos, documentos e dados espalhados. Primeiro movimento: CRM low-code integrando sistemas via API e planilhas, dados de clientes/financeiro/registros num lugar só. Limite: suporte, implantação e comercial faltando, equipe completa cara demais. Entrada dos agentes: desenvolver mais rápido o que faltava, fluxo automatizado onde é devido, sistema completo onde é necessário. Hoje: 90% delegado à IA com harness, validações e testes; dele ficam ler, elaborar, refazer, explicar e aprovar. Preço do nível: pontos avançados ainda travam e pedem aprendizado no caminho antes da decisão.
