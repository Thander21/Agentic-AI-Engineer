# Publicação 05 — O Teste de Fogo do FlutterGuard AI: Vida Real e Dogfooding Impiedoso

> **ID da Peça:** PUB-006  
> **Formato:** Post nativo para o feed do LinkedIn (sem artigo longo).  
> **Revisão:** r01 (Versão Inicial Completa).  
> **Métricas:** 2.785 caracteres (com espaços) / 466 palavras / Gancho inicial com 104 caracteres.  
> **Teto do LinkedIn:** Máximo de 3.000 caracteres (uso de ~92,8% do limite, com margem segura de 215 caracteres).  
> **Repositório Oficial:** [https://github.com/Thander21/FlutterGuard-AI](https://github.com/Thander21/FlutterGuard-AI)

---

## 🔍 Relatório Editorial & Estrutura de Narrativa

1. **Autenticidade e Conexão Humana (O Gancho):**
   - Quebra da pose de perfeição corporativa: a admissão honesta de perder o prazo de um hackathon global da Meta por causa das demandas reais da vida (família, filhos, rotina e até o furão de estimação).
   - O contraste entre o "software de palco de hackathon" (que só roda em cenários perfeitos de brinquedo) e o "software de chão de loja" (ERP de missão crítica com emissão de cupom fiscal e regras duras de negócio).

2. **Engenharia Baseada em Evidências (Dogfooding Transparente):**
   - Transparência radical ao rodar a ferramenta contra o código real de produção (`lib/` do ERP, 694 arquivos Dart).
   - Apresentação crua dos limites atuais: incompatibilidade de parser (Dart 3.13 vs analyzer Dart 3.3 em 63% dos arquivos), estouro de buffer do Windows no `dart format` e falsos positivos de semântica moderna (Riverpod, `ref.onDispose`, `context:` textual).

3. **Visão Estratégica de Futuro (Além do Campo de Força):**
   - Demonstração de senioridade ao rejeitar o `init` prematuro na base de produção.
   - Posicionamento da ferramenta: substituição do antigo "campo de força" artesanal não por regras superficiais de linter, mas pelo verdadeiro diferencial: **Mutation Testing** (regras fiscais e caixa) e barramento agêntico via **MCP (Model Context Protocol) e Plugins**.

---

## 📋 Texto Pronto para Copiar e Colar no LinkedIn (r01)

Perdi o prazo do hackathon da Meta. Crianças, rotina de casa, furão aprontando... a vida real aconteceu.

E quer saber? Para a engenharia do projeto, foi a melhor coisa.

Hackathons adoram o "caminho feliz": projetos de vitrine, dados sintéticos e aplausos no palco. Só que eu não quero um software de demonstração. Quero um validador para um ERP que emite nota fiscal e opera no chão de loja.

Assim que a poeira baixou, fiz o teste de fogo no FlutterGuard AI: dogfooding impiedoso.

Rodei a ferramenta clonada direto contra os 694 arquivos de lib/ do nosso ERP em produção. Sem atalhos, sem init e sem alterar uma única linha.

O resultado? Uma surra pedagógica da realidade:

1. O abismo das versões (63% de falha no projeto):
440 dos 694 arquivos nem foram lidos. O ERP usa os construtores primários do Dart 3.13 (new(this._ref);). A ferramenta travava no analyzer ^6.0.0 (Dart 3.3). Sem entender a sintaxe, nenhuma regra rodou e sobraram 2.587 erros sintáticos fantasmas.

2. O choque do SO:
A regra de formatação tentou passar centenas de arquivos num único comando dart format. No Windows, estourou o buffer da linha de comando e quebrou.

3. Semântica não é só regex:
Nos arquivos lidos, choveram falsos positivos:
- Tratou Providers do Riverpod como listeners soltos de UI.
- Só aceitou dispose(), ignorando o ref.onDispose do Notifier.
- Confundiu context: 'sessão' (String) com BuildContext.
- Disparou mais de 100 alertas em arquivos gerados (*.g.dart).

Mas em meio ao ruído, um sinal real:
Achou três blocos catch (_) {} vazios em um arquivo de conexão. Uma falha de disciplina que passou pelo linter antigo e que já corrigimos.

O que essa medição prova?
Hoje, o FlutterGuard AI ainda não agrega ao ERP, e instalar agora geraria atrito. O motivo não é falta de visão: é compatibilidade e maturidade técnica.

Nosso antigo "campo de força" artesanal já cobria quase tudo. Mas o salto de nível está por vir:
O mutation testing (para regras fiscais e de caixa) e a evolução para MCP e plugins — atuando como guardião inteligente de contexto para agentes de IA antes do commit.

Plano de ação:
1. Atualizar o analyzer para Dart 3.13 (destrava 63% do código);
2. Dividir a formatação em lotes no Windows;
3. Ignorar arquivos gerados (*.g.dart);
4. Ensinar semântica de Riverpod às regras AST;
5. Focar no runner de mutação acoplado aos testes.

O hackathon passou, mas o FlutterGuard AI continua a todo vapor. A diferença entre um projeto de fim de semana e uma ferramenta de produção é a coragem de encarar os dados crus da sua base real.

Você já tomou um choque desses ao rodar uma ferramenta nova na sua base de código? Como você separa o hype de palco da engenharia do dia a dia?

#FlutterDev #DartLang #SoftwareEngineering #Dogfooding #AgenticAI #OpenSource #DevOps #QualityAssurance #BuildInPublic

