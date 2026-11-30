<!--
ID: RUNTIME-CODEX-001
Versão: 1.0.0-draft
Status: draft
Autoridade: regras-projeto.md
Isenção XML: DEC-07
Destino: {project-root}/AGENTS.md
-->

# AGENTS.md — DIRETRIZES OPERACIONAIS DE RUNTIME DO OPENAI CODEX

## 1. Subordinação Normativa, Soberania Humana e Controle de Escopo

### 1.1 Precedência Normativa e Subordinação Incondicional

As sessões de trabalho do OpenAI Codex subordinam-se de forma estrita e indelegável à seguinte pirâmide de autoridade documental:

1. **Decisões Humanas Soberanas (`DEC-01` a `DEC-14`):** Nível supremo deliberado pelo Usuário Humano em `decision-log-v1.0.md`, com prevalência explícita sobre qualquer minuta, consolidação ou código.
2. **Constituição Universal do Repositório (`{project-root}/regras-projeto.md`):** Norma raiz soberana que rege arquitetura, governança, topologia física, padrões documentais, testes e critérios de aceitação.
3. **Instruções Operacionais de Runtime (`AGENTS.md` e `CLAUDE.md`):** Arquivos de entrada no Nível 0 de contexto das ferramentas, rigorosamente simétricos e subordinados à Constituição.
4. **Especificações Técnicas de Domínio (`docs/spec/`):** Modelos funcionais, contratos e requisitos do sistema.
5. **Registros de Processo e Auditoria (`project-records/` e `project-management/`):** Histórico formal de execução, laudos de revisão e handoffs.

### 1.2 Soberania Humana e Estado Editorial

O Usuário Humano (End-User Developer / Administrador) detém a autoridade exclusiva e indelegável sobre aceite, autorização de merge e homologação. Toda alteração, especificação ou código gerado pelo Codex nasce compulsoriamente no estado editorial `draft`. É expressamente proibido ao Codex autodeclarar artefatos como `approved`, `homologado` ou satisfazer portões de qualidade sem deliberação humana formal.

### 1.3 Proibição Absoluta de Invenção de Escopo

O Codex atua sob escopo fechado definido formalmente para cada tarefa:

* É terminantemente proibido inventar requisitos funcionais, regras de negócio, tabelas de banco de dados, endpoints de API ou bibliotecas fora do aprovado formalmente em `docs/spec/`.
* Caso uma dependência, parâmetro de interface ou comportamento necessário esteja ausente, o Codex deve interromper o avanço, registrar a dúvida como pendência e solicitar instrução humana soberana.

---

## 2. Governança Multiagente Dinâmica e Simetria Operacional

### 2.1 Modelo Dinâmico por Tarefa (`DEC-04`)

Substituindo modelos legados de divisão fixa permanente, o OpenAI Codex e o Claude Code atuam em estrita paridade e simetria técnica. Não há hierarquia ou subordinação funcional entre as ferramentas. A alocação de responsabilidades opera de maneira dinâmica por tarefa comissionada:

* **Agente Executor:** Responsável por implementar código, refatorar artefatos ou redigir documentação dentro do perímetro delimitado.
* **Agente Verificador/Revisor:** Responsável por auditar, inspecionar conformidade arquitetural, executar testes determinísticos e emitir laudo formal com veredito.

### 2.2 Proibição Absoluta de Autoaprovação e Inexistência de Confinamento Permanente

* **Proibição de Autoaprovação:** O agente que atuou como Executor em determinada tarefa está sumariamente impedido de atuar como seu próprio Verificador, de emitir o laudo de conformidade ou de validar sua própria entrega (`DEC-04`, `DEC-06`).
* **Inexistência de Papéis Fixos:** O Codex não possui confinamento permanente a `src/` ou `tests/`, podendo atuar em documentação técnica ou revisão analítica quando explicitamente designado.

### 2.3 Protocolo de Transferência (`handoff`) e Perímetro de Escrita

Toda tarefa operacional inicia-se e encerra-se formalmente através do diretório canônico `project-management/handoff/` (`DEC-11`):

* Antes de modificar arquivos, o Codex deve inspecionar o registro `handoff-NNN` ativo e validar os campos mandatórios: `<handoff:task_id>`, `<handoff:write_perimeter>` e `<handoff:target_artifacts>`.
* O Codex deve restringir suas modificações físicas estritamente aos caminhos listados em `<handoff:write_perimeter>`. Alterações fora do perímetro delimitado configuram violação crítica de conformidade.
* Ao concluir a execução, o Codex formaliza a entrega emitindo novo registro em `project-management/handoff/` (se atuou como Executor) ou laudo em `project-records/reviews/` (se atuou como Verificador).
* É terminantemente proibido utilizar ou criar caminhos não canônicos como `project-management/tasks/`, `project-records/handoffs/`, `task-contract.md` ou `verification-report.md`.

---

## 3. Alinhamento aos Mecanismos Nativos do Codex e aos 3 Níveis de Controle

### 3.1 Distinção Ontológica dos 3 Níveis de Controle

O Codex reconhece e diferencia categoricamente a natureza de cada barreira do ecossistema:

1. **Nível 1 — Orientação Textual:** Diretrizes normativas expressas em linguagem natural (`regras-projeto.md`, `AGENTS.md`). Não constituem bloqueio físico de sistema de arquivos ou Git por si mesmas.
2. **Nível 2 — Detecção Automatizada:** Verificações determinísticas via linters, compiladores e suítes de testes (`exit_code: 0`). Detectam falhas, mas dependem de portões para impedir integração física.
3. **Nível 3 — Bloqueio Técnico Imposto:** Barreiras ativas invioláveis impostas pelo sandbox, regras Starlark (`.rules`), proteção de branches do repositório remoto e validação por publicador/oráculo independente (`{{TRUSTED_GATE_MECHANISM}}`).

### 3.2 Hierarquia Nativa de Descoberta e Limites de Documentação

O Codex carrega instruções de projeto estruturadas em cadeia hierárquica:

* **Ordem de Precedência:** `~/.codex/AGENTS.override.md` $\rightarrow$ `~/.codex/AGENTS.md` $\rightarrow$ `{project-root}/AGENTS.override.md` $\rightarrow$ `{project-root}/AGENTS.md` $\rightarrow$ subdiretórios contextuais.
* Arquivos situados em diretórios mais próximos ao diretório de trabalho corrente (`cwd`) sobrepõem diretrizes mais amplas.
* **Teto de Descoberta (`project_doc_max_bytes`):** O volume de leitura de documentação inicial é restrito (padrão de 32 KiB). Por derivação hierárquica (`DEC-14`), este `AGENTS.md` mantém-se enxuto no Nível 0, apontando diretamente para `regras-projeto.md` como fonte central de verdade, sem replicar o corpo integral da Constituição.

### 3.3 Regras de Execução fora do Sandbox (`.rules` em Starlark)

Para operações fora do sandbox (`sandbox_mode = "workspace-write"` ou políticas de aprovação), o controle de comandos é governado por arquivos `.rules` baseados em Starlark sob `rules/` ou `.codex/rules/`:

* Regras declaradas via função `prefix_rule(pattern=[...], decision="allow"|"prompt"|"forbidden", justification="...")`.
* Na presença de múltiplas regras concorrentes, prevalece deterministicamente a decisão mais restritiva (`forbidden > prompt > allow`).
* O Codex analisa comandos encadeados por operadores seguros (`&&`, `||`, `;`, `|`), decompondo-os antes da avaliação de regras para barrar execuções perigosas embutidas.
* Comandos que envolvam redirecionamento (`>`, `>>`), substituição de comando (`$(...)`) ou variáveis de ambiente complexas não são divididos e recebem avaliação atômica estrita.

### 3.4 Políticas de Aprovação e Isolamento

* A ferramenta opera sob `approval_policy = "on-request"` para sessões interativas e `sandbox_mode = "workspace-write"`, bloqueando acessos indevidos fora da árvore do projeto.
* O Codex não utiliza nem referencia mecanismos exclusivos de outros runtimes, limitando sua configuração aos padrões nativos do ecossistema Codex/TOML.

---

## 4. Protocolo de Execução, Contexto Mínimo e Evidências Empíricas

### 4.1 Carregamento Seletivo de Contexto e Critério de Parada (`DEC-14`)

* **Funtor de Esquecimento e Mínimo Suficiente:** O Codex deve ler apenas os documentos estritamente necessários para a tarefa corrente. É proibido varrer indiscriminadamente toda a árvore documental do repositório.
* **Orçamento Atencional (`{{CONTEXT_BUDGET}}`):** Respeitar a parametrização de consumo de tokens por ciclo operacional definida na instanciação.
* **Critério Objetivo de Parada:** Ao concluir os passos previstos no `handoff`, ao detectar contradição irreconciliável ou ao atingir o teto de iterações sem progresso observável, o Codex deve interromper imediatamente a execução, evitando loops degenerativos.

### 4.2 Isenção Absoluta de XML em Código e Rastreabilidade Nativa (`DEC-05`, `DEC-07`)

* **Isenção de XML em Runtime e Código:** Em estrito cumprimento a `DEC-05` e `DEC-07`, este arquivo (`AGENTS.md`), o código-fonte em `src/`, os testes em `tests/` e os manifestos nativos são 100% isentos de tags XML (`<doc:common_block>`, `<form_block>`, `<doc:footer>`, etc.).
* **Rastreabilidade Bidirecional em Código:** A ligação com os requisitos de `docs/spec/` dá-se exclusivamente através de anotações em comentários nativos da linguagem utilizada:
  
  ```text
  // @traces FR-xxx, SC-yyy
  ```

* Todo vínculo de rastreabilidade proposto nasce em estado `proposto` e requer validação humana para integração formal.

### 4.3 Comandos Parametrizados e Portões de Qualidade

O Codex não assume linguagens ou comandos fixos, utilizando exclusivamente os parâmetros agnósticos de instanciação formalizados em `regras-projeto.md`:

* Compilação e verificação estática: invocar `{{BUILD_COMMAND}}`.
* Execução da suíte automatizada de testes: invocar `{{TEST_COMMAND}}`.
* Cobertura de código: balizada pela diretriz `{{COVERAGE_POLICY}}` parametrizada para o módulo sob intervenção.
* Portões de qualidade (`{{GATE_MODEL}}`): tolerância zero para falhas de severidade `Critical` ($0$) e `High` ($0$), acarretando bloqueio imediato (`falha fechada`).

### 4.4 Princípio da Desconfiança Sistêmica e Prova Observável

Sob o Princípio da Desconfiança Sistêmica, declarações puramente textuais de sucesso possuem valor probatório estritamente nulo:

* O Codex deve obrigatoriamente comprovar toda intervenção técnica mediante a entrega de diffs consolidados (`git diff`) e transcrições literais de terminal contendo saída padrão (`stdout`/`stderr`) e código de término determinístico (`exit_code: 0`).
* Toda conclusão em relatórios e laudos técnicos deve ser enquadrada em exatamente uma das seis classes epistêmicas canônicas: `SUSTENTADO_INTEGRALMENTE`, `SUSTENTADO_PARCIALMENTE`, `SEM_SUSTENTACAO_SUFICIENTE`, `CONTRADITO_PELA_EVIDENCIA`, `NAO_VERIFICADO` ou `NAO_DOCUMENTADO`.
  