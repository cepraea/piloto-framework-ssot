<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>spec-foundation</doc:file_type>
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
  <doc:purpose>Especificar a micro-unidade controlada do piloto operacional no VS Code para validar segregacao multiagente dinamica, rastreabilidade nativa e isencao de XML em codigo.</doc:purpose>
  <doc:summary>Especificacao ANMS enxuta (Cap. 1-6) de um validador puro de identificadores kebab-case (FR-001, NFR-001, SC-001, SC-002) com opt-out de Clean Architecture formalizado via ADR-0001.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:input>regras-projeto.md</doc:input>
    <doc:input>docs/spec/spec-templates.md</doc:input>
    <doc:ref>docs/adrs/0001-opt-out-clean-architecture-piloto.md</doc:ref>
    <doc:next>project-management/handoff/handoff-001-20261130-100000.md</doc:next>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>user</doc:created_by>
  <doc:created_at>2026-11-30T10:00:00Z</doc:created_at>
</doc:common_block>

<spec-foundation:form_block>
  <spec-foundation:spec_format>ANMS</spec-foundation:spec_format>
  <spec-foundation:fr_count>1</spec-foundation:fr_count>
  <spec-foundation:nfr_count>1</spec-foundation:nfr_count>
  <spec-foundation:completed_chapters>1,2,3,4,5,6</spec-foundation:completed_chapters>
  <spec-foundation:stfb_layer_min>1</spec-foundation:stfb_layer_min>
  <spec-foundation:stfb_layer_max>6</spec-foundation:stfb_layer_max>
</spec-foundation:form_block>

# ESPECIFICAÇÃO PILOTO ANMS (`docs/spec/spec-piloto.md`)

## Capítulo 1. Fundamentos

### 1.1 Contexto e Objetivo
* **[OBJ-001]:** Validar empiricamente no VS Code a operação conjunta de Claude Code e OpenAI Codex subordinados a `regras-projeto.md`, `CLAUDE.md`, `AGENTS.md` e `docs/spec/spec-templates.md` sobre uma micro-unidade determinística e verificável.

### 1.2 Escopo
* **Dentro do Escopo (*In-Scope*):** Implementação e teste unitário de uma função pura `isValidProjectSlug(value)` que valida identificadores de projeto em *kebab-case* conforme `regras-projeto.md` (Seção 2).
* **Fora do Escopo (*Out-of-Scope*):** Persistência em banco de dados, interface web, chamadas de rede, CLI interativa ou dependências externas de terceiros.

### 1.3 Restrições e Notação
* **[RST-001]:** Diretórios `src/` e `tests/` MUST permanecer 100% isentos de tags XML (`DEC-05`).
* **[RST-002]:** Rastreabilidade em código e testes MUST usar comentário nativo `@traces FR-001`.
* **Convenção:** Conforme RFC 2119 e RFC 8174 (`SHALL`/`MUST` = obrigatório).

### 1.4 Glossário
| Termo | Definição Canônica | Invariante |
| :--- | :--- | :--- |
| `ProjectSlug` | Cadeia textual identificadora de projeto em *kebab-case* | Corresponde exatamente à regex `^[a-z0-9]+(-[a-z0-9]+)*$` |

---

## Capítulo 2. Requisitos

### 2.1 Requisitos Funcionais (Sintaxe EARS)
| ID | Padrão EARS | Requisito | Verificação |
| :--- | :--- | :--- | :--- |
| **FR-001** | Event-driven | When a string value is passed to `isValidProjectSlug(value)`, the System shall return `true` if and only if the value matches `^[a-z0-9]+(-[a-z0-9]+)*$` and `false` for empty strings, uppercase letters, spaces, underscores, accents, leading/trailing hyphens or consecutive hyphens. | Test (Unit / Gherkin) |

### 2.2 Requisitos Não-Funcionais
| ID | Dimensão | Requisito | Verificação |
| :--- | :--- | :--- | :--- |
| **NFR-001** | Determinismo e Pureza | The System shall execute `isValidProjectSlug(value)` as a pure function with zero side effects and zero external I/O. | Inspection / Test |

---

## Capítulo 3. Arquitetura

### 3.1 Estilo Arquitetural e Opt-Out (`DEC-09`)
Por tratar-se de biblioteca utilitária pura de validação sem persistência ou regras corporativas multi-entidade, aplica-se *opt-out* formal da Clean Architecture em 4 camadas conforme registrado em [ADR-0001](../adrs/0001-opt-out-clean-architecture-piloto.md), preservando integralmente **STFB** e **DIP**.

### 3.2 Estrutura de Arquivos do Piloto
```text
src/
  slug-validator.{{EXT}}           # Função pura isValidProjectSlug (@traces FR-001)
tests/
  slug-validator.test.{{EXT}}      # Suíte unitária cobrindo SC-001 e SC-002 (@traces FR-001)
```

### 3.3 Decisões Arquiteturais
| ID | Título | Status | Link |
| :--- | :--- | :--- | :--- |
| **ADR-0001** | Opt-out de Clean Architecture em 4 camadas para micro-unidade utilitária do piloto | `draft` | [ADR-0001](../adrs/0001-opt-out-clean-architecture-piloto.md) |

---

## Capítulo 4. Especificação Concreta

### 4.1 Cenários de Aceite (Gherkin BDD)

```gherkin
Feature: Validação de identificador de projeto em kebab-case

  Scenario: SC-001 Aceitar slugs válidos em kebab-case (traces: FR-001)
    Given a função isValidProjectSlug está disponível
    When são avaliadas as entradas "meu-projeto", "app1", "framework-ssot-2026"
    Then o retorno para todas as entradas deve ser true

  Scenario: SC-002 Rejeitar slugs inválidos (traces: FR-001)
    Given a função isValidProjectSlug está disponível
    When são avaliadas as entradas "", "Meu-Projeto", "meu_projeto", "meu--projeto", "-inicio", "fim-", "com espaço", "ação"
    Then o retorno para todas as entradas deve ser false
```

---

## Capítulo 5. Estratégia de Testes
* **Nível Aplicável:** Testes unitários determinísticos executados via `{{TEST_COMMAND}}` e verificação estática via `{{BUILD_COMMAND}}`.
* **Política de Cobertura (`{{COVERAGE_POLICY}}`):** 100% de passagem nos cenários `SC-001` e `SC-002` com evidência literal de terminal (`exit_code: 0`).
* **Portão (`{{GATE_MODEL}}`):** Zero achados `Critical` e `High` no parecer independente em `project-records/reviews/`.

---

## Capítulo 6. Conformidade com Princípios de Design
* Aplicáveis ao piloto: `Naming`, `KISS`, `YAGNI`, `SRP`, `Pure/Impure`, `Testability`, `DIP`, `SDP` (verificados pelo Agente Verificador em `project-records/reviews/`).

<doc:footer>
  <doc:updated_by>user</doc:updated_by>
  <doc:updated_at>2026-11-30T10:00:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T10:00:00Z" by="user" action="criacao inicial da especificacao piloto ANMS (draft) para Etapa E3" />
  </doc:change_log>
</doc:footer>