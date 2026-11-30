<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>decision</doc:file_type>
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
  <doc:purpose>Formalizar o opt-out de Clean Architecture em 4 camadas para a micro-unidade utilitaria do piloto operacional sob DEC-09.</doc:purpose>
  <doc:summary>ADR-0001 dispensando as 4 camadas concentricas para a funcao pura de validacao kebab-case do piloto, preservando STFB e DIP.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:input>regras-projeto.md</doc:input>
    <doc:ref>docs/spec/spec-piloto.md</doc:ref>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>user</doc:created_by>
  <doc:created_at>2026-11-30T10:00:00Z</doc:created_at>
</doc:common_block>

<decision:form_block>
  <decision:adr_id>ADR-0001</decision:adr_id>
  <decision:adr_status>draft</decision:adr_status>
  <decision:stfb_impact_layer>3</decision:stfb_impact_layer>
  <decision:clean_arch_opt_out>true</decision:clean_arch_opt_out>
</decision:form_block>

# ADR-0001: Opt-Out de Clean Architecture em 4 Camadas para a Micro-Unidade do Piloto

## 1. Status
`draft`

## 2. Contexto e Declaração da Necessidade
O piloto da Etapa E3 implementa exclusivamente uma função utilitária pura (`isValidProjectSlug`) sem banco de dados, adaptadores de rede ou UI. Criar 4 camadas concêntricas artificiais introduziria sobre-engenharia incompatível com `KISS` e `DEC-14`.

## 3. Decisão (Formato Declaração-Y)
No contexto de **um piloto operacional focado em validar governança multiagente sobre uma função utilitária pura**,  
decidimos adotar **estrutura modular plana (`src/slug-validator` + `tests/slug-validator.test`) acionando a cláusula de *opt-out* de `DEC-09`**,  
para alcançar **máxima clareza, baixo custo de tokens e execução rápida do piloto preservando STFB e DIP**,  
aceitando **ausência de camadas de casos de uso e adaptadores neste repositório de ensaio**.

## 4. Alternativas Consideradas e Motivo da Rejeição
* **Alternativa A (Clean Architecture em 4 camadas):** Rejeitada por criar abstrações vazias sem casos de uso nem I/O real.

## 5. Consequências e Trade-Offs (Modelo E/C/A/D/R)
* **Econômicas (E):** Reduz consumo de tokens e tempo de execução do piloto.
* **Complexidade (C):** Mínima; módulo único puro e testável.
* **Arquiteturais (A):** Mantém STFB e DIP (zero dependências externas); exercita na prática a cláusula de *opt-out* de `DEC-09`.
* **Desempenho (D):** Sem sobrecarga de camadas intermediárias.
* **Risco (R):** Nenhum risco residual, pois o repositório destina-se exclusivamente ao ensaio controlado da Etapa E3.

<doc:footer>
  <doc:updated_by>user</doc:updated_by>
  <doc:updated_at>2026-11-30T10:00:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T10:00:00Z" by="user" action="criacao inicial da ADR-0001 (draft) aplicando clausula de opt-out de DEC-09 para o piloto" />
  </doc:change_log>
</doc:footer>