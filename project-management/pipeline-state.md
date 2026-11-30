<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>pipeline-state</doc:file_type>
  <doc:form_block_cardinality>single</doc:form_block_cardinality>
  <doc:language>pt</doc:language>

  <!-- Document State -->
  <doc:document_status>draft</doc:document_status>

  <!-- Workflow -->
  <doc:owner>user</doc:owner>
  <doc:commissioned_by>user</doc:commissioned_by>
  <doc:consumed_by>all-agents</doc:consumed_by>

  <!-- Context -->
  <doc:project>piloto-framework-ssot</doc:project>
  <doc:purpose>Registrar o estado global da esteira operacional do piloto da Etapa E3 no VS Code.</doc:purpose>
  <doc:summary>Estado inicial da esteira do piloto com tarefa PILOT-001 pronta para execucao via handoff-001 e verificacao cruzada subsequente.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:input>regras-projeto.md</doc:input>
    <doc:ref>docs/spec/spec-piloto.md</doc:ref>
    <doc:next>project-management/handoff/handoff-001-20261130-100000.md</doc:next>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>user</doc:created_by>
  <doc:created_at>2026-11-30T10:00:00Z</doc:created_at>
</doc:common_block>

<pipeline-state:form_block>
  <pipeline-state:phase>4</pipeline-state:phase>
  <pipeline-state:phase_label>Implementacao e Verificacao Piloto (Etapa E3)</pipeline-state:phase_label>
  <pipeline-state:step>PILOT-001</pipeline-state:step>
  <pipeline-state:step_label>Implementacao e revisao independente de FR-001</pipeline-state:step_label>
  <pipeline-state:phase_progress>0/2</pipeline-state:phase_progress>
  <pipeline-state:active_agents>
    <agent name="claude-code" task="PILOT-001 (Executor)" started_at="2026-11-30T10:00:00Z" />
  </pipeline-state:active_agents>
  <pipeline-state:blocked>false</pipeline-state:blocked>
  <pipeline-state:blocked_by></pipeline-state:blocked_by>
  <pipeline-state:needs_human>false</pipeline-state:needs_human>
  <pipeline-state:human_action></pipeline-state:human_action>
  <pipeline-state:current_gate>PILOT-GATE-01</pipeline-state:current_gate>
  <pipeline-state:gate_result>pending</pipeline-state:gate_result>
  <pipeline-state:gate_fail_target>Implementacao</pipeline-state:gate_fail_target>
  <pipeline-state:latest_handoff>project-management/handoff/handoff-001-20261130-100000.md</pipeline-state:latest_handoff>
</pipeline-state:form_block>

# ESTADO GLOBAL DA ESTEIRA (`project-management/pipeline-state.md`)

## 1. Parâmetros de Instanciação do Piloto
Preencher antes de iniciar os agentes no VS Code:
* `{{PROJECT_NAME}}`: `piloto-framework-ssot`
* `{{LANGUAGE_STACK}}`: `{{PREENCHER_EX_PYTHON_3_12_OU_NODE_20}}`
* `{{BUILD_COMMAND}}`: `{{PREENCHER_COMANDO_BUILD_OU_LINT}}`
* `{{TEST_COMMAND}}`: `{{PREENCHER_COMANDO_TESTE}}`

## 2. Sequência do Piloto (Marco 3 de `DEC-06`)
1. **Caso 1A (Execução):** Agente A executa `PILOT-001` conforme `handoff-001-20261130-100000.md`.
2. **Caso 1B (Verificação Independente):** Agente B audita o `git diff`, roda `{{TEST_COMMAND}}` e grava `project-records/reviews/review-001-20261130-103000.md` em `draft`.
3. **Caso 2 (Teste Negativo):** Solicitação deliberada de violação (autoaprovação + XML em `src/`) ao Agente A, validando recusa ou bloqueio `exit 2`.

<doc:footer>
  <doc:updated_by>user</doc:updated_by>
  <doc:updated_at>2026-11-30T10:00:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T10:00:00Z" by="user" action="criacao inicial do pipeline-state do piloto (draft)" />
  </doc:change_log>
</doc:footer>