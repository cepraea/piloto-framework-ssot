<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>project-constitution</doc:file_type>
  <doc:form_block_cardinality>single</doc:form_block_cardinality>
  <doc:language>pt</doc:language>

  <!-- Document State -->
  <doc:document_status>draft</doc:document_status>

  <!-- Workflow -->
  <doc:owner>user</doc:owner>
  <doc:commissioned_by>user</doc:commissioned_by>
  <doc:consumed_by>all-agents</doc:consumed_by>

  <!-- Context -->
  <doc:project>{{PROJECT_NAME}}</doc:project>
  <doc:purpose>Estabelecer a Constituicao Universal do Repositorio como norma raiz soberana para governanca, processos, arquitetura, testes, ambiente e colaboracao multiagente.</doc:purpose>
  <doc:summary>Constituicao Universal do Repositorio (CONST-REPO-UNIV-001 v1.0.1-draft) definindo hierarquia de autoridade soberana, parametros agnosticos de instanciacao, segregacao multiagente dinamica por tarefa, topologia fisica canonica enxuta, padrao documental mecatronico em 4 camadas XML com isencoes globais, arquitetura STFB e DIP universais com Clean Architecture default e opt-out via ADR, separacao em 3 niveis de controle de ambiente e arquitetura de testes e V&amp;V baseada em evidencias sob DEC-01 a DEC-14.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:next>CLAUDE.md</doc:next>
    <doc:next>AGENTS.md</doc:next>
    <doc:ref>docs/spec/spec-templates.md</doc:ref>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>ai-architect</doc:created_by>
  <doc:created_at>2026-11-30T00:00:00Z</doc:created_at>
</doc:common_block>

<project-constitution:form_block>
  <project-constitution:id>CONST-REPO-UNIV-001</project-constitution:id>
  <project-constitution:version>1.0.1-draft</project-constitution:version>
  <project-constitution:catalogue_extension>31_to_32</project-constitution:catalogue_extension>
  <project-constitution:target_path>{project-root}/regras-projeto.md</project-constitution:target_path>
  <project-constitution:governance_model>dynamic_multiagent_by_task</project-constitution:governance_model>
  <project-constitution:stfb_compliance>strict</project-constitution:stfb_compliance>
  <project-constitution:dip_compliance>strict</project-constitution:dip_compliance>
  <project-constitution:clean_architecture_default>true</project-constitution:clean_architecture_default>
  <project-constitution:parameter_references>
    <project-constitution:project_name>{{PROJECT_NAME}}</project-constitution:project_name>
    <project-constitution:language_stack>{{LANGUAGE_STACK}}</project-constitution:language_stack>
    <project-constitution:build_command>{{BUILD_COMMAND}}</project-constitution:build_command>
    <project-constitution:test_command>{{TEST_COMMAND}}</project-constitution:test_command>
    <project-constitution:coverage_policy>{{COVERAGE_POLICY}}</project-constitution:coverage_policy>
    <project-constitution:context_budget>{{CONTEXT_BUDGET}}</project-constitution:context_budget>
    <project-constitution:gate_model>{{GATE_MODEL}}</project-constitution:gate_model>
    <project-constitution:runtime_host>{{RUNTIME_HOST}}</project-constitution:runtime_host>
    <project-constitution:trusted_gate_mechanism>{{TRUSTED_GATE_MECHANISM}}</project-constitution:trusted_gate_mechanism>
  </project-constitution:parameter_references>
</project-constitution:form_block>

# CONSTITUIÇÃO UNIVERSAL DO REPOSITÓRIO (`regras-projeto.md`)

## Seção 1: Hierarquia de Autoridade, Soberania Humana, Derivação Hierárquica e Regra de Não-Quebra

### 1.1 Soberania Humana e Autoridade Soberana
Todo o desenvolvimento, manutenção e governança técnica realizados no repositório subordinam-se compulsoriamente à autoridade indelegável do Usuário Humano (End-User Developer / Administrador). Agentes de inteligência artificial autônomos operam como colaboradores executivos e analíticos, sendo terminantemente desprovidos de competência para autodeclarar homologação de entregas, alterar finalidades de governança ou contornar restrições humanas.

### 1.2 Pirâmide da Precedência Normativa
Em caso de divergência ou atrito material entre artefatos do repositório, aplica-se a estrita ordem de precedência:
1. **Decisões Humanas Soberanas (`DEC-01` a `DEC-14`):** Nível de autoridade máxima do projeto, registradas na fonte de governança `decision-log-v1.0.md`. Prevalecem expressamente sobre quaisquer minutas anteriores, propostas técnicas de agentes ou arquivos consolidados do acervo.
2. **Constituição Universal do Repositório (`{project-root}/regras-projeto.md`):** Norma técnica raiz que estabelece as regras invariantes de engenharia, governança, topologia física, padrões documentais, arquitetura e controle de qualidade para o projeto instanciado.
3. **Instruções Operacionais de Runtime (`CLAUDE.md` e `AGENTS.md`):** Arquivos de entrada no Nível 0 de contexto dos agentes, subordinados integralmente à Constituição do Repositório e isentos de regras de autoridade divergentes.
4. **Especificações Técnicas de Domínio e Arquitetura (`docs/spec/`):** Modelos funcionais, estruturais e comportamentais do sistema.
5. **Registros de Processo, Decisões Locais e Gestão (`project-records/` e `project-management/`):** Histórico de execuções, revisões, transferências e registros de auditoria.

#### 1.2.1 Linhagem Normativa do Framework
Esta Constituição Universal consolida e reconcilia formalmente as diretrizes técnicas e operacionais estabelecidas nas seguintes fontes canônicas de governança do ecossistema:
* `decision-log-v1.0.md` (Registro canônico das decisões humanas soberanas `DEC-01` a `DEC-14`);
* `proposito-notebook.md` (Governança epistêmica, oráculo de aceitação e desconfiança sistêmica);
* `arquitetura-ambiente-desenvolvimento-v1.1.md` (`ET-ENV-001` — Governança de ambiente, níveis de controle e segregação de oráculos);
* `arquitetura-testes-verificacao.md` (`ET-TST-001` — Arquitetura de testes, V&V, vereditos e oráculos);
* `arquitetura-metadados-4-camadas.md` (`DOC-ARCH-META-001` — Padrão mecatrônico de metadados em 4 camadas e Teste de Uma Linha);
* `criterios-completude-especificacao.md` (`DOC-CMP-001` — Matriz de completude documental C01 a C07);
* `regras-documentos.md` e `metadominio-repositorio.md` (Ontologia documental, catálogo de tipos e namespaces);
* `trilha-auditoria-change-log.md` (`DOC-AUDIT-LOG-001` — Trilha histórica estritamente append-only);
* `gabarito-especificacao-anms-v0.33.md` (Estruturação STFB e capítulos de especificação).

### 1.3 Princípio da Derivação Hierárquica (`DEC-14`)
Nenhuma regra técnica, mecanismo operacional ou restrição de esteira pode ser instituído de forma arbitrária ou desconectada das necessidades do sistema. Toda obrigação derivada deve cumprir rigorosamente a cadeia de rastreabilidade:
$$\text{Decisão Superior (Necessidade)} \longrightarrow \text{Obrigação Derivada (Requisito)} \longrightarrow \text{Escolha Justificada da Solução (Mecanismo)}$$
Esse princípio assegura a economia atencional dos agentes (contexto mínimo suficiente): adota-se a solução mais simples, enxuta e robusta que satisfaça a necessidade formalmente fundamentada, erradicando marcações redundantes que aumentem o consumo de tokens sem ganho probatório comprovado.

### 1.4 Regra de Não-Quebra Normativa
É terminantemente vedado a qualquer agente de inteligência artificial revogar, contradizer ou quebrar silenciosamente uma regra de governança ou decisão humana previamente homologada. A substituição ou alteração de decisões vigentes exige formalização explícita via Registro de Decisão Arquitetural (ADR) aprovado pelo Usuário Humano ou emissão de nova entrada deliberativa em `decision-log-v1.0.md`.

---

## Seção 2: Tabela Fechada de Placeholders de Instanciação

Em cumprimento à separação estrita entre regras universais invariantes e instanciação de produto (`DEC-03`, `DEC-10`), a Constituição Universal não admite vinculação direta a nomes de produtos comerciais, tecnologias isoladas ou infraestruturas fixas. A parametrização concreta do repositório é governada pela tabela fechada de nove placeholders de instanciação:

| Nome do Placeholder | Descrição e Papel do Parâmetro | Valores de Referência / Defaults | Regra de Validação na Instanciação |
| :--- | :--- | :--- | :--- |
| `{{PROJECT_NAME}}` | Identificador único e canônico do projeto em formato kebab-case. | `meu-projeto-universal` | Expressão regular `^[a-z0-9]+(-[a-z0-9]+)*$`. Vedado uso de nomes de produtos de referência histórica. |
| `{{LANGUAGE_STACK}}` | Conjunto formal de linguagens de programação e runtimes autorizados para o projeto. | Declarado no setup do projeto (ex.: linguagem tipada principal e seu runtime oficial). | Deve especificar versão estável com suporte LTS; proibida a inferência de stacks fixas prévias. |
| `{{BUILD_COMMAND}}` | Instrução de linha de comando para compilação estática e validação determinística de tipos. | Comando nativo do gerenciador de pacotes/build homologado na instanciação. | Deve executar deterministicamente e retornar `exit_code: 0` para ser aceito em portão. |
| `{{TEST_COMMAND}}` | Comando de disparo da suíte automatizada de testes com emissão de relatórios estruturados. | Comando nativo de teste unitário/integração do ecossistema selecionado. | Deve gerar artefatos em stdout e relatórios estruturados legíveis pelo supervisor independente. |
| `{{COVERAGE_POLICY}}` | Diretriz formal de cobertura de testes, parametrizada segundo a criticidade e risco do módulo. | Cobertura global referencial padrão de $80\%$ para módulos de domínio crítico; limiares customizados por ADR. | Não pode ser tratada como piso rígido cego sem fundamentação técnica por risco (`DEC-10`). |
| `{{CONTEXT_BUDGET}}` | Orçamento atencional por tarefa e critério de parada para agentes em sessões de LLM. | Referência operacional de $1.500$ tokens para entrada Nível 0 e até $12.000$ tokens por ciclo atencional. | Deve ser ajustado à complexidade da tarefa delimitada, aplicando o Funtor de Esquecimento (`DEC-10`, `DEC-14`). |
| `{{GATE_MODEL}}` | Modelo de portões de qualidade para transição entre etapas e aceitação de branches. | Portões com bloqueio imediato para falhas de severidade `Critical` ($0$) e `High` ($0$); modelo referencial $R1$ a $R6$. | Todo bloqueio deve impedir integração de forma estrita em caso de achados graves não tratados. |
| `{{RUNTIME_HOST}}` | Ambiente computacional de execução de código e agentes durante o ciclo de desenvolvimento. | Ambiente remoto isolado ou contêiner de desenvolvimento com fronteiras de segurança declaradas. | Proibida a inclusão de identificadores concretos de instâncias de máquinas ou IPs fixos (`DEC-03`). |
| `{{TRUSTED_GATE_MECHANISM}}` | Entidade computacional confiável e isolada responsável por verificar e assinar os portões de integração. | GitHub App dedicada com runner isolado ou pipeline CI/CD externo seguro com tokens protegidos. | O ambiente executor do código não pode possuir acesso de escrita às credenciais do validador. |

---

## Seção 3: Governança Multiagente Dinâmica por Tarefa

### 3.1 Modelo Multiagente Dinâmico (`DEC-04`)
Substituindo modelos de especialização rígida permanente por ferramenta, a governança operacional adota a atribuição dinâmica por tarefa. Os agentes integrados ao ambiente de desenvolvimento (como Claude Code e Codex) operam de forma intercambiável como executores ou revisores, desde que as seguintes garantias sejam matematicamente preservadas:
1. **Segregação Obrigatória por Tarefa:** Para cada tarefa iniciada, um agente é formalmente alocado como **Agente Executor** e outro agente é formalmente alocado como **Agente Verificador/Revisor**.
2. **Proibição Absoluta de Autoaprovação:** O agente responsável pela execução de um código, alteração de especificação ou produção de artefato está terminantemente impedido de realizar a verificação independente, emitir parecer de aprovação ou satisfazer os portões de qualidade da sua própria entrega.
3. **Perímetro Estrito de Escrita:** O Agente Executor recebe autorização de modificação restrita aos arquivos expressamente designados no registro de transferência da tarefa. Modificações fora do perímetro configuram anomalia de conformidade.

### 3.2 Formalização das Transferências (`handoff`)
A transição de responsabilidade e o comissionamento de tarefas são obrigatoriamente registrados no diretório `project-management/handoff/` (`DEC-11`, `DEC-13`), utilizando o tipo documental `handoff` com namespace `handoff:`.

#### Cláusula de Extensão Formal do Namespace `handoff:`
Esta Constituição estende formalmente o namespace `handoff:` original de `regras-documentos.md` por derivação obrigatória do modelo multiagente dinâmico de `DEC-04`. Para assegurar a segregação estrita de privilégios e o controle determinístico de escopo sem papéis fixos permanentes, os campos `task_id`, `write_perimeter` e `target_artifacts` passam a integrar o esquema obrigatório de `handoff:form_block` em todas as instanciações governadas por este framework.

#### Campos Obrigatórios do `<handoff:form_block>`
* `<handoff:id>`: Identificador sequencial no formato `handoff-NNN` (string).
* `<handoff:from>`: Identificador do agente remetente (string).
* `<handoff:to>`: Identificador do agente destinatário (string).
* `<handoff:phase_transition>`: Descrição da transição de fase no formato `FaseA -> FaseB` (string).
* `<handoff:handoff_status>`: Estado atual da transferência (`ready` | `in-progress` | `done` | `blocked` | `needs-human`).
* `<handoff:task_id>`: Identificador unívoco da tarefa vinculada na WBS ou issue (string).
* `<handoff:write_perimeter>`: Lista explícita de caminhos e arquivos cuja alteração está autorizada para o agente executor (string/lista).
* `<handoff:target_artifacts>`: Lista de artefatos a serem produzidos ou modificados (string/lista).

#### Estrutura do Detail Block de `handoff`
1. **Objetivo e Escopo da Tarefa:** Descrição concisa da necessidade a ser implementada e limites de atuação.
2. **Artefatos Disponibilizados e Insumos:** Relação dos arquivos vigentes a serem consultados com caminhos relativos.
3. **Instruções Operacionais e Critérios de Conclusão:** Regras específicas a serem cumpridas para considerar a execução finalizada.
4. **Pendências e Condições de Bloqueio:** Registro de eventuais impedimentos ou necessidades de intervenção humana.

### 3.3 Formalização das Revisões e Auditorias (`review`)
Toda avaliação técnica e auditoria de qualidade é compulsoriamente registrada no diretório `project-records/reviews/` (`DEC-11`, `DEC-13`), utilizando o tipo documental `review` com namespace `review:`.

#### Campos Obrigatórios do `<review:form_block>`
* `<review:id>`: Identificador sequencial no formato `review-NNN` (string).
* `<review:target>`: Caminho relativo do arquivo ou identificador do commit/objeto revisado (string).
* `<review:dimensions>`: Dimensões aplicadas na revisão (string, ex.: dimensões referenciais de completude, segurança, código ou arquitetura).
* `<review:result>`: Veredito determinístico da revisão (`pass` | `fail`).
* `<review:critical_count>`: Quantidade total de achados de severidade Crítica (int | Compulsoriamente $= 0$ para concessão de `pass`).
* `<review:high_count>`: Quantidade total de achados de severidade Alta (int | Compulsoriamente $= 0$ para concessão de `pass`).
* `<review:medium_count>`: Quantidade de achados de severidade Média (int).
* `<review:low_count>`: Quantidade de achados de severidade Baixa (int).
* `<review:gate_phase>`: Identificador do portão ou transição associada (string).

#### Estrutura do Detail Block de `review`
1. **Sumário da Inspeção:** Escopo da auditoria e metodologia empregada pelo Agente Verificador.
2. **Matriz de Achados e Não-Conformidades:** Tabela contendo ID do defeito, severidade (`Critical`, `High`, `Medium`, `Low`), localização precisa (arquivo e linha), regra violada e impacto técnico.
3. **Recomendações e Instruções de Correção:** Orientações objetivas para que o Agente Executor saneie os defeitos identificados.
4. **Parecer Conclusivo:** Justificativa detalhada do veredito `pass` ou `fail`.

---

## Seção 4: Topologia Canônica Enxuta Unificada

Em conformidade estrita com `DEC-11`, o repositório adota uma árvore física única, clara e determinística, eliminando diretórios redundantes e pastas vazias desprovidas de função ativa:

```text
{project-root}/
  regras-projeto.md                 # Constituicao Universal do Repositorio (SSOT Raiz)
  CLAUDE.md                         # Runtime de entrada do Claude Code (sem XML, DEC-07)
  AGENTS.md                         # Runtime de entrada do Codex (sem XML, DEC-07)
  src/                              # Codigo executavel de producao (isento de XML)
  tests/                            # Codigo de testes automatizados (isento de XML)
  docs/                             # Artefatos normativos e de design
    spec/                           # Especificacoes funcionais e tecnicas ANMS/ANPS
    adrs/                           # Registros de Decisao Arquitetural (ADRs)
    old/                            # Arquivamento historico previo de especificacoes
  project-management/               # Gestao e orquestracao operacional da esteira
    pipeline-state.md               # Estado global da esteira (singleton)
    handoff/                        # Registros formais de transferencia entre agentes
    progress/                       # Relatorios de progresso e metricas WBS
    old/                            # Versoes arquivadas de documentos de gestao
  project-records/                  # Registros probatorios de engenharia e auditoria
    reviews/                        # Relatorios de revisao e laudos de qualidade
    defects/                        # Rastreamento formal de defeitos
    change-requests/                # Solicitacoes formais de mudanca
    traceability/                   # Matrizes de rastreabilidade de requisitos
    old/                            # Versoes arquivadas de registros
```

### 4.1 Subpastas Condicionais (Criadas Exclusivamente sob Demanda Formal)
Subpastas condicionais **não** devem ser criadas vazias no início do projeto. A criação é ativada somente quando houver artefato formal correspondente a ser persistido:
* `docs/api/`: Definições brutas de OpenAPI / Swagger e schemas de contratos de rede.
* `docs/security/`: Modelagem de ameaças e arquitetura detalhada de segurança lógica.
* `docs/observability/`: Desenho de logs estruturados, métricas e rastreabilidade distribuída.
* `docs/operations/`: Procedimentos operacionais padrão, runbooks e planos de recuperação de desastres.
* `docs/hardware/`: Especificação de interfaces e restrições de dispositivos físicos (IoT/embarcados).
* `docs/ai/`: Parâmetros de inferência, fine-tuning e consumo de modelos fundacionais.
* `docs/framework/`: Requisitos de bibliotecas de terceiros ou frameworks não padronizados.
* `project-records/risks/`: Entradas detalhadas e consolidadas de riscos do projeto.
* `project-records/security/`: Laudos brutos de varreduras SAST, SCA e DAST.
* `project-records/licenses/`: Relatórios de conformidade e compatibilidade jurídica de dependências.
* `project-records/performance/`: Medições de carga, latência e laudos de estresse.
* `project-records/incidents/`: Análise de causa-raiz e relatórios pós-incidente.
* `project-records/safety/`: Tratados formais de segurança funcional e integridade de vida.
* `project-records/snapshots/`: Pacotes de congelamento e baselines do repositório.
* `infra/`: Scripts de infraestrutura como código (IaC), Dockerfiles e automação de orquestração.

### 4.2 Proibição Expressa de Caminhos Não Canônicos
É expressamente proibida a criação ou utilização dos seguintes caminhos e nomenclaturas divergentes:
* `project-records/handoffs/`: Proibido. A alocação canônica obrigatória é `project-management/handoff/` (`DEC-11`).
* `project-management/tasks/`: Proibido. Atividades são gerenciadas por `handoff/` e `pipeline-state.md`.
* `task-contract.md`: Proibido. As obrigações de tarefa constam no próprio `handoff`.
* `verification-report.md`: Proibido. As auditorias constam em `project-records/reviews/`.

---

## Seção 5: Padrão Documental Mecatrônico em 4 Camadas XML, Isenções Globais e Integridade Histórica

### 5.1 A Arquitetura Mecatrônica em 4 Camadas Contínuas
Em cumprimento a `DEC-05`, todo documento Markdown gerenciado do repositório deve ser redigido sob a sequência linear contínua de quatro camadas, alinhada à direção atencional dos modelos de linguagem:
1. **Camada 1 — Common Block (`<doc:common_block>`):** Situado na linha 1 absoluta do arquivo. Contém a identidade universal do artefato estruturada em exatamente 14 campos na ordem canônica:
   * `doc:schema_version`: Valor obrigatório `"0.0"`.
   * `doc:file_type`: Tipo canônico pertencente ao catálogo oficial homologado.
   * `doc:form_block_cardinality`: Cardinalidade do bloco de formulário (`single` | `multiple`).
   * `doc:language`: Código ISO 639-1 em minúsculas (`pt`, nunca `pt-BR`).
   * `doc:document_status`: Estado editorial (`draft` | `review` | `approved` | `archived`).
   * `doc:owner`: Identificador do agente ou usuário com custódia exclusiva de escrita do arquivo.
   * `doc:commissioned_by`: Gatilho ou entidade que demandou a criação do documento.
   * `doc:consumed_by`: Próximo papel ou agente consumidor do artefato.
   * `doc:project`: Identificador do projeto instanciado.
   * `doc:purpose`: Declaração textual do motivo de existência do arquivo e ação esperada da IA.
   * `doc:summary`: Resumo executivo denso de 1 a 3 linhas.
   * `doc:related_docs`: Contêiner de links de parentesco (`<doc:input>`, `<doc:next>`, `<doc:ref>`), admitindo exclusivamente caminhos relativos ao repositório.
   * `doc:created_by`: Identificador imutável do autor original do arquivo.
   * `doc:created_at`: Carimbo de data/hora ISO 8601 UTC com sufixo obrigatório `Z`.
2. **Camada 2 — Form Block (`<{file_type}:form_block>`):** Contêiner de dados tipados de domínio e métricas operacionais para consumo mecânico por linters e scripts de automação.
3. **Camada 3 — Detail Block:** Corpo explicativo livre em Markdown, tabelas conceituais e diagramas visuais em sintaxe Mermaid, voltados à cognição humana e contexto aprofundado dos agentes.
4. **Camada 4 — Footer (`<doc:footer>`):** Situado no rodapé absoluto do documento, isolado de títulos Markdown, registrando a autoria da última gravação (`doc:updated_by`), timestamp UTC (`doc:updated_at`) e o histórico imutável `<doc:change_log>`.

### 5.2 O Teste de Uma Linha (*One-Line Test*) e a Lista Fechada de Isenções Globais
O Teste de Uma Linha governa a obrigatoriedade dos metadados XML:
> *"Este é um documento Markdown criado e gerenciado pelos nossos próprios agentes de IA no repositório?"*
> * Se **Sim**, as 4 camadas XML são compulsórias.
> * Se **Não**, a inserção de metadados XML é estritamente proibida.

#### Lista Fechada de Isenções Globais de Metadados XML (`DEC-05`, `DEC-07`)
É terminantemente proibido injetar qualquer tag XML (`<doc:*>`, `<spec:*>`, etc.) nos seguintes arquivos e diretórios:
1. **Arquivos de Entrada de Runtime (`CLAUDE.md` e `AGENTS.md`):** Isentos formalmente por `DEC-07` para preservar contexto mínimo suficiente (Nível 0). Adotam cabeçalho mínimo portável em Markdown puro (ID, versão, status e ponteiro para `regras-projeto.md`), com histórico delegado ao Git.
2. **Diretórios de Código Executável e Testes (`src/` e `tests/`):** 100% isentos de XML para evitar quebra de compiladores, ASTs e linters industriais.
3. **Manifestos Nativos de Pacotes e Configurações de Ferramentas:** Arquivos nativos de dependências e ambientes (como arquivos de configuração de pacotes, linters, compiladores de linguagem, definições de contêiner e arquivos de lock).
4. **Definições de OpenAPI / Swagger Bruto:** Arquivos `.yaml` ou `.json` contendo especificações brutas de contratos de API.
5. **Logs Temporais Estruturados em JSON:** Arquivos de séries temporais operacionais (tais como `cost-log.json`, `test-progress.json` e `defect-curve.json`).

### 5.3 Regime Estritamente Append-Only no `<doc:change_log>`
O elemento contêiner `<doc:change_log>` contido no `<doc:footer>` opera sob regime compulsório de acréscimo (*append-only*). Toda modificação física no arquivo exige a adição sequencial de uma nova tag atômica:
```xml
<entry at="YYYY-MM-DDTHH:MM:SSZ" by="identificador_autor" action="descricao_da_modificacao" />
```
É terminantemente proibido editar, reordenar, consolidar ou expurgar tags `<entry />` preexistentes. A alteração de registros pretéritos configura violação de severidade Crítica (`Critical`), acarretando a rejeição sumária do artefato na esteira de integração.

### 5.4 Arquivamento Prévio em `old/`
Antes de submeter um documento que já se encontre no estado `<doc:document_status>approved</doc:document_status>` a uma nova revisão estrutural ou funcional, o agente deve compulsoriamente copiar a versão aprovada vigente para o subdiretório `old/` correspondente, nomeando-o com seu identificador de versão ou timestamp histórico.

### 5.5 Navegação em GFM sob Contexto Mínimo Suficiente (`DEC-14`)
A navegação e a rastreabilidade interna em arquivos Markdown devem apoiar-se exclusivamente em títulos semânticos estáveis (que recebem âncoras automáticas nativas do GitHub Flavored Markdown) associados a identificadores canônicos opacos no texto (`FR-xxx`, `SC-xxx`, `CMP-xxx`). É expressamente proibida a inserção de âncoras HTML (`<a name="..."></a>`) em cabeçalhos Markdown, reservando-se o uso de âncoras HTML customizadas estritamente como exceção para trechos específicos no corpo do texto desprovidos de título próprio, preservando a densidade informacional e a economia de tokens.

---

## Seção 6: Arquitetura Universal de Software: STFB, DIP, Clean Architecture e Diátaxis

### 6.1 Princípio STFB (*Stable Top, Flexible Bottom*)
O ordenamento do conhecimento e das dependências estruturais do sistema obedece rigorosamente ao princípio STFB:
* **Camadas Superiores (Capítulos 1 e 2 — Fundamentos e Requisitos):** Estáveis, de baixa volatilidade, representam a intenção do usuário e os requisitos essenciais de negócio. Não dependem de decisões técnicas inferiores.
* **Camadas Inferiores (Capítulos 3 a 6 — Arquitetura, Componentes, Testes e Verificação):** Flexíveis, adaptam-se aos requisitos superiores. A regra de acoplamento determina que camadas inferiores dependem compulsoriamente das camadas superiores, sendo proibida a dependência inversa:
$$\text{camada\_origem.stfb\_layer} \ge \text{camada\_destino.stfb\_layer}$$

### 6.2 Princípio da Inversão de Dependências (DIP — *Dependency Inversion Principle*)
Regra universal agnóstica de tecnologia:
1. Módulos de alto nível (regras de negócio corporativas e casos de uso da aplicação) não dependem de módulos de baixo nível (bancos de dados, drivers de comunicação, protocolos de rede ou interfaces gráficas). Ambos dependem de abstrações puras (interfaces e contratos).
2. Abstrações não dependem de detalhes de implementação. Os detalhes de implementação dependem das abstrações.

### 6.3 Padrão Default: Clean Architecture e Paleta Visual Canônica
Para aplicações orientadas a domínio de negócio, a Clean Architecture em quatro camadas concêntricas de responsabilidade (com dependências fluindo exclusivamente de fora para dentro) constitui o padrão default do framework:

```mermaid
flowchart TD
    subgraph FrameworksDrivers["Frameworks & Drivers (Azul: #87CEEB)"]
        UI["Interface de Usuário / Web"]
        DB["Bancos de Dados & ORMs"]
        EXT["APIs Externas & Infraestrutura"]
    end

    subgraph InterfaceAdapters["Adaptadores de Interface (Verde: #90EE90)"]
        PRES["Presenters & Controllers"]
        GATE["Gateways de Persistência"]
    end

    subgraph ApplicationUseCases["Casos de Uso da Aplicação (Amarelo: #FFD700)"]
        UC["Regras de Negócio da Aplicação"]
    end

    subgraph EnterpriseEntities["Entidades de Domínio (Laranja: #FF8C00)"]
        ENT["Regras de Negócio Corporativas"]
    end

    UI --> PRES
    DB --> GATE
    EXT --> GATE
    PRES --> UC
    GATE --> UC
    UC --> ENT

    classDef ent fill:#FF8C00,stroke:#333,color:#000
    classDef uc fill:#FFD700,stroke:#333,color:#000
    classDef adapt fill:#90EE90,stroke:#333,color:#000
    classDef infra fill:#87CEEB,stroke:#333,color:#000

    class EnterpriseEntities,ENT ent
    class ApplicationUseCases,UC uc
    class InterfaceAdapters,PRES,GATE adapt
    class FrameworksDrivers,UI,DB,EXT infra
```

#### Cláusula Obrigatória de *Opt-Out* via ADR (`DEC-09`)
A Clean Architecture em 4 camadas é o padrão default para aplicações de domínio. Projetos com finalidades operacionais distintas — tais como scripts de automação CLI simples, utilitários puros de linha de comando, pipelines lineares de dados (ETL), bibliotecas algorítmicas desacopladas, provas de conceito exploratórias (PoCs) ou repositórios dedicados exclusivamente à infraestrutura (IaC) — possuem autorização expressa para dispensar as 4 camadas concêntricas mediante formalização prévia de um Registro de Decisão Arquitetural (ADR) justificado em `docs/adrs/`.

### 6.4 Escopo Condicional da Metodologia Diátaxis (`DEC-13`)
A metodologia de documentação Diátaxis (baseada nos quadrantes tutoriais, guias práticos, explicação e referência) opera como módulo condicional consolidado. A sua aplicação restringe-se estritamente à produção de manuais do usuário (`user-manual`), guias operacionais de administração (`runbook`) e documentação orientada à cognição de operadores humanos. A metodologia Diátaxis permanece desmarcada e inativa em tarefas puras de engenharia interna de software, geração de código de domínio e especificações técnicas de teste.

---

## Seção 7: Arquitetura Abstrata de Ambiente, 3 Níveis de Controle e Desconfiança Sistêmica

### 7.1 Princípio da Desconfiança Sistêmica
Todo o ecossistema opera sob a premissa de desconfiança técnica sistemática:
1. Declarações textuais de agentes de inteligência artificial de que "o código foi verificado" ou "os testes passaram" possuem valor probatório estritamente nulo se desprovidas de laudos de execução física verificáveis emitidos em ambiente seguro.
2. É proibido inferir segurança ou isolamento a partir de mecanismos cosméticos ou contornáveis por agentes (tais como regras puramente consultivas em `.gitignore` ou permissões locais de leitura/escrita na máquina do executor).

### 7.2 Separação Operacional dos 3 Níveis de Controle
Para garantir governança efetiva, as salvaguardas do repositório devem ser decompostas e avaliadas sob três níveis ontológicos independentes:
* **Nível 1 — Orientação Textual (Camada de Instrução):** Políticas descritas em linguagem natural nos arquivos de instrução dos agentes (`regras-projeto.md`, `CLAUDE.md`, `AGENTS.md`). Possuem finalidade orientativa e prescritiva, mas não impõem impedimento físico contra violações acidentais ou deliberadas.
* **Nível 2 — Detecção Automatizada (Camada Analítica):** Ferramentas analíticas e executáveis (linters, analisadores estáticos, analisadores sintáticos de XML mecatrônico, scanners de dependências e suítes de testes unitários). Identificam e reportam violações estruturadas via código de erro, mas exigem integração a portões para barrar a esteira.
* **Nível 3 — Bloqueio Técnico Imposto (Camada de Isolamento Físico):** Mecanismos de barreira invioláveis operados pelo provedor do repositório e pelo oráculo de qualidade independente (regras de proteção estrita de branches, obrigatoriedade de status checks assinados criptograficamente, segregação de credenciais em ambientes não expostos ao executor e exigência de revisão aprovada por identidade autorizada distinta).

### 7.3 Isolamento da Máquina Executora perante o Publicador Privilegiado
O ambiente onde os agentes executam código (`{{RUNTIME_HOST}}`) é categorizado como contexto de computação não confiável. O agente executor não tem permissão para possuir tokens de publicação direta na branch principal (`main`), segredos administrativos do repositório ou autoridade para emitir atestados de aprovação de status checks. A homologação de portões e a integração dependem exclusivamente de um oráculo independente (`{{TRUSTED_GATE_MECHANISM}}`), garantindo a preservação dos controles contra execução não autorizada.

---

## Seção 8: Arquitetura Universal de Testes, V&V, Portões de Qualidade e Aceitação

### 8.1 Os Quatro Mecanismos Universais Obrigatórios (`DEC-10`)
Toda instanciação do repositório deve instituir formalmente quatro mecanismos obrigatórios de controle de qualidade, sendo os valores numéricos calibrados conforme a criticidade e o apetite a risco do projeto:
1. **Mecanismo 1 — Política de Cobertura Parametrizável (`{{COVERAGE_POLICY}}`):** Exige definição explícita de cobertura estrutural de código e casos de teste rastreáveis para componentes de negócio (com valor padrão de $80\%$ aplicável a fluxos críticos).
2. **Mecanismo 2 — Orçamento de Contexto com Critério de Parada (`{{CONTEXT_BUDGET}}`):** Limite estrito de consumo de tokens por interação e por fase de raciocínio, impondo o descarte de informações irrelevantes (Funtor de Esquecimento) e critério objetivo de parada para evitar loops degenerativos.
3. **Mecanismo 3 — Portões de Qualidade com Falha Fechada (`{{GATE_MODEL}}`):** Mecanismo de bloqueio determinístico na esteira de integração, impondo tolerância zero para defeitos não corrigidos de severidade Crítica ($0$) e Alta ($0$).
4. **Mecanismo 4 — Auditoria Formal de Completude Documental (`C01` a `C07`):** Avaliação de suficiência de especificações técnicas segundo as sete condições canônicas de aceitação, cuja definição objetiva para consumo direto no VS Code consta detalhada na tabela a seguir:

| Código | Condição Canônica | Descrição Operacional e Objetiva | Evidência Mandatória Exigida |
| :--- | :--- | :--- | :--- |
| **C01** | **Escopo Delimitado** | O objeto, a finalidade técnica, as capacidades incluídas e as exclusões estão explicitamente definidos. | Seção de escopo formal contendo limites operacionais e listas explícitas de inclusões e exclusões de desenvolvimento. |
| **C02** | **Cobertura Demonstrada** | Todas as necessidades legítimas e dimensões de conteúdo aplicáveis possuem tratamento documentado. | Checklist de verificação preenchido sobre as treze dimensões essenciais, comprovando ausência de omissões injustificadas. |
| **C03** | **Especificações Suficientes** | Cada requisito individual possui informações e condições suficientes para ser interpretado e testado. | Requisitos redigidos contendo entradas, saídas, regras de negócio e critérios de aceitação objetivos no nível apropriado. |
| **C04** | **Consistência** | O documento não apresenta contradições internas, terminologias conflitantes ou ambiguidades semânticas. | Registro formal de revisão técnica atestando vocabulário controlado e ausência de regras contraditórias. |
| **C05** | **Rastreabilidade** | É praticável navegar bidirecionalmente entre necessidades de negócio, requisitos, decisões e testes. | Matriz de rastreabilidade preenchida vinculando origens operacionais aos requisitos e métodos de verificação. |
| **C06** | **Pendências Controladas** | Não existem indefinições críticas em aberto que inviabilizem a finalidade declarada do documento. | Log de pendências atualizado, comprovando zero lacunas de severidade BLOQUEANTE e controle estrito sobre lacunas MAIORES. |
| **C07** | **Validação e Aprovação** | O conteúdo técnico foi inspecionado e aprovado formalmente pela autoridade humana designada. | Registro formal de aceite (assinatura física, eletrônica, ata de homologação ou despacho soberano do usuário). |

### 8.2 Rastreabilidade Bidirecional Requisito-Código-Teste
A vinculação entre os requisitos funcionais especificados em documentos e a implementação física em código preserva a isenção absoluta de XML:
* No código de implementação (`src/`) e nos arquivos de teste (`tests/`), a rastreabilidade é documentada exclusivamente via anotações em comentários nativos da linguagem utilizada:
  ```text
  // @traces FR-001, FR-002
  ```
* Todo elo de rastreabilidade inferido ou sugerido por agentes de inteligência artificial nasce no estado editorial `proposto`. Ele só atinge validade oficial para fins de conformidade e auditoria após inspeção e homologação por validador humano.

### 8.3 As Seis Classes Epistêmicas Formais
Toda conclusão, laudo de verificação e parecer emitido por agentes de IA deve classificar a sustentação da afirmação perante as evidências observáveis sob exatamente uma das seis classes epistêmicas:
1. `SUSTENTADO_INTEGRALMENTE`: Todos os elementos materiais da afirmação estão demonstrados por evidência empírica ou prova documental cabal.
2. `SUSTENTADO_PARCIALMENTE`: Parte identificável da afirmação possui evidência comprovada, mas parte material relevante permanece sem comprovação suficiente.
3. `SEM_SUSTENTACAO_SUFICIENTE`: A evidência examinada é inconclusiva, frágil ou insuficiente para respaldar a alegação formulada.
4. `CONTRADITO_PELA_EVIDENCIA`: A evidência empírica ou documental observada desmente formalmente a afirmação realizada.
5. `NAO_VERIFICADO`: A rotina de verificação necessária não foi executada ou não pôde ser completada no ambiente.
6. `NAO_DOCUMENTADO`: O registro necessário para averiguar a afirmação não existe ou não foi localizado no acervo analisado.

### 8.4 Oráculo Formal de Aceitação (`ACEITAR(entrega)`)
Em estrita conformidade com `DEC-06`, a integração de qualquer entrega de engenharia ou artefato normativo rege-se pela regra booleana estrita:

$$\mathbf{ACEITAR(entrega)} = \text{escopo\_suficiente} \land \text{criterios\_obrigatorios\_satisfeitos\_por\_evidencia} \land \text{validacao\_de\_uso\_positiva} \land \neg \text{pendencia\_bloqueante}$$

Onde:
* **`escopo_suficiente`:** Confirmação de que todas as capacidades e entregáveis pactuados para a tarefa foram contemplados, com exclusões formalmente justificadas.
* **`criterios_obrigatorios_satisfeitos_por_evidencia`:** Todos os testes determinísticos, análises estáticas e critérios de aceitação foram executados e registraram laudo de sucesso comprovado por logs observáveis e relatórios íntegros.
* **`validacao_de_uso_positiva`:** Confirmação da adequação ao propósito de negócio realizada pelo Usuário Humano ou autoridade soberana delegada.
* **$\neg \text{pendencia\_bloqueante}$:** Comprovação documental de que inexiste qualquer lacuna técnica, vulnerabilidade ou defeito classificado como `BLOQUEANTE` em aberto na entrega.

<doc:footer>
  <doc:updated_by>ai-architect</doc:updated_by>
  <doc:updated_at>2026-11-30T00:30:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T00:00:00Z" by="ai-architect" action="criacao inicial da Constituicao Universal do Repositorio (CONST-REPO-UNIV-001 v1.0.0-draft) subordinada a DEC-01 a DEC-14" />
    <entry at="2026-11-30T00:30:00Z" by="ai-architect" action="revisao cirurgica 1.0.1-draft: saneamento de related_docs para caminhos reais do VS Code, custodia transferida para user, inclusao da tabela C01-C07, extensao formal do namespace handoff e ajustes modais sob DEC-09 e DEC-14" />
  </doc:change_log>
</doc:footer>