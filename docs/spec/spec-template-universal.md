<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>spec-template</doc:file_type>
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
  <doc:purpose>Consolidar o gabarito canonico universal de especificacao de software (ANMS v0.33 / ANPS) em estrita conformidade com a hierarquia STFB, inversao de dependencias (DIP), Clean Architecture com opt-out via ADR, metadados mecatronicos em 4 camadas XML e DEC-01 a DEC-14.</doc:purpose>
  <doc:summary>Gabarito canonico unificado TMPL-SPEC-ANMS-001 (v1.0.1-draft) contendo regras de estabilidade STFB, balizadores de escala (ANMS, ANPS, ANGS), molde integral de spec-foundation.md (Cap. 1-2), molde integral de spec-architecture.md (Cap. 3-6), molde enxuto de ADR e diretrizes de navegacao sob contexto minimo suficiente.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:input>regras-projeto.md</doc:input>
    <doc:next>docs/spec/spec-foundation.md</doc:next>
    <doc:next>docs/spec/spec-architecture.md</doc:next>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>ai-architect</doc:created_by>
  <doc:created_at>2026-11-30T00:00:00Z</doc:created_at>
</doc:common_block>

<spec-template:form_block>
  <spec-template:id>TMPL-SPEC-ANMS-001</spec-template:id>
  <spec-template:version>1.0.1-draft</spec-template:version>
  <spec-template:target_path>{project-root}/docs/spec/spec-templates.md</spec-template:target_path>
  <spec-template:framework_version>0.33</spec-template:framework_version>
  <spec-template:stfb_compliance>strict</spec-template:stfb_compliance>
  <spec-template:dip_compliance>strict</spec-template:dip_compliance>
  <spec-template:clean_architecture_default>true</spec-template:clean_architecture_default>
  <spec-template:supported_scales>ANMS,ANPS,ANGS</spec-template:supported_scales>
  <spec-template:covered_chapters>1,2,3,4,5,6</spec-template:covered_chapters>
  <spec-template:task_templates_excluded>true</spec-template:task_templates_excluded>
  <spec-template:xml_code_exemption>true</spec-template:xml_code_exemption>
</spec-template:form_block>

# GABARITO CANÔNICO DE ESPECIFICAÇÃO DE SOFTWARE (ANMS v0.33 / ANPS)

Este artefato estabelece a especificação padrão universal e agnóstica de domínio para condução do ciclo de vida de desenvolvimento orientado por especificações (*Specification-Driven Development*). O modelo consolida a topologia unificada de seis capítulos estruturada pelo princípio de estabilidade **STFB** (*Stable Top, Flexible Bottom*), as quatro camadas mecatrônicas de metadados XML, o Princípio de Inversão de Dependências (**DIP**) e o padrão **Clean Architecture** como *default* para aplicações de domínio, sob estrita governança das Decisões Humanas Soberanas `DEC-01` a `DEC-14` e da Constituição Universal do Repositório (`regras-projeto.md`, tipo documental nº 33: `spec-template`).

---

## 1. Princípios de Estabilidade STFB e Balizadores de Escala

### 1.1 O Princípio STFB (*Stable Top, Flexible Bottom*)
Fundamentado na transposição do Princípio das Dependências Estáveis (*Stable Dependencies Principle* — SDP) para a engenharia de requisitos e arquitetura de software, o modelo ANMS v0.33 organiza a documentação em seis capítulos hierárquicos:

```text
┌────────────────────────────────────────────────────────────────────────┐
│             HIERARQUIA DOCUMENTAL STFB (ORDEM DE ESTABILIDADE)         │
├────────────────────────────────────────────────────────────────────────┤
│ Capítulo 1 — Fundamentos (Camada Mais Estável / Estrela do Norte)      │
├────────────────────────────────────────────────────────────────────────┤
│ Capítulo 2 — Requisitos (Camada Estável / Sintaxe EARS)                │
├────────────────────────────────────────────────────────────────────────┤
│ Capítulo 3 — Arquitetura (Camada Moderadamente Estável / Clean Arch)   │
├────────────────────────────────────────────────────────────────────────┤
│ Capítulo 4 — Especificação Concreta (Camada Flexível / Gherkin BDD)    │
├────────────────────────────────────────────────────────────────────────┤
│ Capítulo 5 — Estratégia de Testes (Camada Flexível / Operacional)      │
├────────────────────────────────────────────────────────────────────────┤
│ Capítulo 6 — Conformidade com Princípios de Design (Camada Ortogonal)  │
└────────────────────────────────────────────────────────────────────────┘
```

#### Regras Matemáticas de Propagação e Isolamento de Mudanças
1. **Isolamento Ascendente (Base para o Topo):**
   Refatorações locais, detalhamentos de código, ajustes em esquemas de persistência ou novos cenários de teste nos capítulos inferiores (Capítulos 4 e 5) não afetam nem exigem revisões nos Fundamentos (Capítulo 1) ou Requisitos (Capítulo 2):
   $$\Delta(\text{Capítulo 4} \lor \text{Capítulo 5}) \implies \Delta(\text{Capítulo 1} \lor \text{Capítulo 2}) = \emptyset$$

2. **Propagação Descendente em Cascata (Topo para a Base):**
   Qualquer alteração homologada nos objetivos de negócio, limites de escopo, restrições ou requisitos fundamentais nos Capítulos 1 ou 2 impõe compulsoriamente a revisão em cascata de todos os capítulos inferiores (Capítulos 3 a 6):
   $$\Delta(\text{Capítulo 1} \lor \text{Capítulo 2}) \implies \text{Revisão}(\text{Capítulos 3, 4, 5, 6}) = \text{Mandatória}$$

### 1.2 Balizadores Ontológicos de Transição de Escala
A forma física de armazenamento da especificação divide-se em três níveis progressivos, determinados pela capacidade atencional dos modelos de linguagem e pela complexidade do grafo de dependências:

| Nível / Formato | Balizadores Operacionais de Referência | Estrutura Arquitetural de Armazenamento | Regra de Governança e Custódia |
| :--- | :--- | :--- | :--- |
| **Nível 1: ANMS** *(AI-Native Minimal Specification)* | $\le 20\text{ FR}$, $\le 5\text{ componentes}$, $\le 12.000\text{ tokens}$ | Arquivo Markdown único (ex.: `docs/spec/spec.md`) integrando Capítulos 1 a 6. | Custódia por tarefa designada ao `{{OWNER_AGENT}}` da etapa. |
| **Nível 2: ANPS** *(AI-Native Partitioned Specification)* | $> 20\text{ FR}$ ou $> 5\text{ componentes}$ | Dois arquivos particionados deterministicamente: `spec-foundation.md` (Cap. 1–2) e `spec-architecture.md` (Cap. 3–6). | Segregação estrita por tarefa (`DEC-04`): Executor e Revisor distintos por arquivo. |
| **Nível 3: ANGS** *(AI-Native Graph Specification)* | $> 100\text{ FR}$ com interdependências complexas em rede | Banco de Dados em Grafo (*GraphDB*) modelando `SpecNode` e `SpecEdge`; Markdown atua como *view* renderizada. | Imposição algorítmica de DIP (`source.stfb_layer >= target.stfb_layer`). |

---

## 2. Molde Integral de `spec-foundation.md`

O arquivo `spec-foundation.md` encapsula a camada conceitual e estável do sistema (Capítulos 1 e 2). Quando instanciado na topologia particionada (ANPS), sua localização física obrigatória é `{project-root}/docs/spec/spec-foundation.md`.

````markdown
<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>spec-foundation</doc:file_type>
  <doc:form_block_cardinality>single</doc:form_block_cardinality>
  <doc:language>pt</doc:language>

  <!-- Document State -->
  <doc:document_status>draft</doc:document_status>

  <!-- Workflow -->
  <doc:owner>{{OWNER_AGENT}}</doc:owner>
  <doc:commissioned_by>user</doc:commissioned_by>
  <doc:consumed_by>all-agents</doc:consumed_by>

  <!-- Context -->
  <doc:project>{{PROJECT_NAME}}</doc:project>
  <doc:purpose>Definir a Estrela do Norte, contexto, problemas, objetivos, restricoes e requisitos funcionais e nao funcionais em sintaxe EARS do sistema.</doc:purpose>
  <doc:summary>Especificacao da camada estavel de fundamentos e requisitos (Capitulos 1 e 2) segundo o padrao ANMS v0.33 / ANPS sob governanca de regras-projeto.md.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:input>regras-projeto.md</doc:input>
    <doc:next>docs/spec/spec-architecture.md</doc:next>
    <doc:ref>docs/adrs/</doc:ref>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>{{OWNER_AGENT}}</doc:created_by>
  <doc:created_at>2026-11-30T00:00:00Z</doc:created_at>
</doc:common_block>

<spec-foundation:form_block>
  <spec-foundation:spec_format>ANPS</spec-foundation:spec_format>
  <spec-foundation:fr_count>0</spec-foundation:fr_count>
  <spec-foundation:nfr_count>0</spec-foundation:nfr_count>
  <spec-foundation:completed_chapters>1,2</spec-foundation:completed_chapters>
  <spec-foundation:stfb_layer_min>1</spec-foundation:stfb_layer_min>
  <spec-foundation:stfb_layer_max>2</spec-foundation:stfb_layer_max>
</spec-foundation:form_block>

# ESPECIFICAÇÃO DE FUNDAMENTOS E REQUISITOS (`spec-foundation.md`)

## Capítulo 1. Fundamentos

A **Estrela do Norte** do projeto estabelece a base conceitual perene e imutável perante refatorações de implementação técnica.

### 1.1 Contexto
[Descrição detalhada do estado atual do domínio de negócio, motivação estratégica e contexto operacional em que o software se insere.]

### 1.2 Problemas
1. **[PRB-001]:** [Descrição objetiva da dor ou deficiência do estado atual].
2. **[PRB-002]:** [Descrição objetiva de limitação de escala ou ausência de automação].

### 1.3 Objetivos
1. **[OBJ-001]:** [Definição do estado final desejado e critério de sucesso mensurável].
2. **[OBJ-002]:** [Meta de confiabilidade, tempo de processamento ou conformidade].

### 1.4 Abordagem
[Direção arquitetural de alto nível e estratégia metodológica adotada para satisfazer os objetivos sem violar restrições.]

### 1.5 Escopo
* **Dentro do Escopo (*In-Scope*):**
  * [Capacidade ou fronteira explicitamente atendida pelo sistema].
  * [Serviço ou fluxo suportado na versão corrente].
* **Fora do Escopo (*Out-of-Scope*):**
  * [Capacidade expressamente excluída da solução].
  * [Integração ou interface postergada ou não contemplada].

### 1.6 Restrições
1. **[RST-001]:** [Restrição regulatória, de conformidade legal ou privacidade mandante].
2. **[RST-002]:** [Restrição de licenciamento de dependências externas (ex.: veto a copyleft forte)].
3. **[RST-003]:** [Restrição física ou de fronteira computacional do ambiente].

### 1.7 Limitações
1. **[LIM-001]:** [Concessão consciente e aceita de engenharia entre escopo e restrição].
2. **[LIM-002]:** [Comportamento subótimo temporário homologado perante o cliente].

### 1.8 Glossário (Conforme ISO/IEC 11179)
Dicionário controlado de termos operacionais do domínio:

| Termo do Domínio | Conceito Canônico / Definição Semântica | Regra de Negócio Associada |
| :--- | :--- | :--- |
| `[Termo 1]` | [Definição precisa e inequívoca do elemento de dados conforme ISO/IEC 11179] | [Invariante operacional mandatória] |
| `[Termo 2]` | [Definição precisa e inequívoca do elemento de dados conforme ISO/IEC 11179] | [Invariante operacional mandatória] |

### 1.9 Notação
Em estrita conformidade com as normas RFC 2119 e RFC 8174 do IETF:
* **SHALL / MUST:** Palavra-chave indicativa de obrigação absoluta do sistema.
* **SHOULD:** Palavra-chave indicativa de recomendação técnica forte, admitindo desvio somente com justificativa fundamentada.
* **MAY:** Palavra-chave indicativa de comportamento verdadeiramente opcional.
* *Nota Gramatical:* O termo modal *shall* empregado na sintaxe EARS no Capítulo 2 possui equivalência semântica e normativa estrita a **SHALL / MUST**.

---

## Capítulo 2. Requisitos

Especificação formal das capacidades e restrições de qualidade do sistema.

### 2.1 Requisitos Funcionais (Sintaxe EARS)
Todo requisito funcional é expresso nos padrões canônicos da sintaxe EARS (*Easy Approach to Requirements Syntax*), utilizando identificadores opacos sequenciais:

| ID Opaco | Padrão EARS | Formulação Gramatical Canônica do Requisito | Método de Verificação |
| :--- | :--- | :--- | :--- |
| **FR-001** | Ubíquo | The System shall [capacidade contínua universal do sistema]. | Test / Inspection |
| **FR-002** | Orientado a Eventos | When [evento disparador ocorrer], the System shall [resposta observável]. | Test (Gherkin) |
| **FR-003** | Orientado a Estados | While [o sistema estiver no estado X], the System shall [comportamento restrito]. | Test (Gherkin) |
| **FR-004** | Comportamento Indesejado | If [condição de erro ou violação for detectada], then the System shall [ação segura de contenção]. | Test (Gherkin) |
| **FR-005** | Recurso Opcional | Where [recurso condicional estiver habilitado], the System shall [executar funcionalidade específica]. | Test (Gherkin) |
| **FR-006** | Complexo | When [evento ocorrer], while [no estado Y], the System shall [resposta coordenada]. | Test (Gherkin) |

#### Fórmulas e Regras Matemáticas de Domínio
$$\text{ResultadoOperacional} = f(\text{EntradaParametrizada}) \times \text{FatorNormalizacao}$$

#### Tabela de Decisão / Condições de Contorno
| Condição 1 (Estado) | Condição 2 (Entrada) | Ação Requerida do Sistema | Saída Emitida |
| :---: | :---: | :--- | :--- |
| Válido | Completa | Processar transação | Confirmação (200 OK) |
| Válido | Incompleta | Rejeitar entrada | Erro de Validação (400) |
| Inválido | Qualquer | Bloquear e emitir alerta | Alerta de Segurança (403) |

### 2.2 Requisitos Não-Funcionais (Métricas Quantificáveis)
Requisitos de qualidade formulados com métricas objetivas e verificáveis:

| ID Opaco | Dimensão de Qualidade | Enunciado com Métrica Objetiva e Limiar de Tolerância | Método de Verificação |
| :--- | :--- | :--- | :--- |
| **NFR-001** | Desempenho / Latência | The System shall responder a 95% das consultas de leitura em tempo $\le 100\text{ ms}$ sob carga nominal. | Teste de Carga |
| **NFR-002** | Segurança Lógica | The System shall rejeitar qualquer payload desprovido de token de autenticação assinado criptograficamente. | Teste Automatizado |
| **NFR-003** | Confiabilidade / Tolerância | The System shall recuperar o estado consistente em tempo $\le 5\text{ s}$ após falha transiente de conexão. | Teste de Resiliência |

<doc:footer>
  <doc:updated_by>{{OWNER_AGENT}}</doc:updated_by>
  <doc:updated_at>2026-11-30T00:00:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T00:00:00Z" by="{{OWNER_AGENT}}" action="Emissao inicial da camada de fundamentos e requisitos (draft)" />
  </doc:change_log>
</doc:footer>
````

---

## 3. Molde Integral de `spec-architecture.md`

O arquivo `spec-architecture.md` encapsula a camada técnica, concreta e verificável do sistema (Capítulos 3 a 6). Na topologia ANPS, sua localização física obrigatória é `{project-root}/docs/spec/spec-architecture.md`.

````markdown
<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>spec-architecture</doc:file_type>
  <doc:form_block_cardinality>single</doc:form_block_cardinality>
  <doc:language>pt</doc:language>

  <!-- Document State -->
  <doc:document_status>draft</doc:document_status>

  <!-- Workflow -->
  <doc:owner>{{OWNER_AGENT}}</doc:owner>
  <doc:commissioned_by>user</doc:commissioned_by>
  <doc:consumed_by>all-agents</doc:consumed_by>

  <!-- Context -->
  <doc:project>{{PROJECT_NAME}}</doc:project>
  <doc:purpose>Especificar a arquitetura tecnica, modelos concretos de interface, cenarios BDD rastreaveis a requisitos, estrategia de testes calibrada por risco e auditoria de 25 principios de design.</doc:purpose>
  <doc:summary>Especificacao da camada arquitetural e de verificacao (Capitulos 3 a 6) sob Clean Architecture default, DIP universal, Gherkin rastreavel e governanca de regras-projeto.md.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:input>docs/spec/spec-foundation.md</doc:input>
    <doc:next>project-records/traceability/traceability-matrix.md</doc:next>
    <doc:ref>docs/adrs/</doc:ref>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>{{OWNER_AGENT}}</doc:created_by>
  <doc:created_at>2026-11-30T00:00:00Z</doc:created_at>
</doc:common_block>

<spec-architecture:form_block>
  <spec-architecture:architecture_style>Clean Architecture</spec-architecture:architecture_style>
  <spec-architecture:opt_out_applied>false</spec-architecture:opt_out_applied>
  <spec-architecture:opt_out_adr_ref></spec-architecture:opt_out_adr_ref>
  <spec-architecture:component_count>4</spec-architecture:component_count>
  <spec-architecture:scenario_count>0</spec-architecture:scenario_count>
  <spec-architecture:completed_chapters>3,4,5,6</spec-architecture:completed_chapters>
  <spec-architecture:stfb_layer_min>3</spec-architecture:stfb_layer_min>
  <spec-architecture:stfb_layer_max>6</spec-architecture:stfb_layer_max>
</spec-architecture:form_block>

# ESPECIFICAÇÃO DE ARQUITETURA E VERIFICAÇÃO (`spec-architecture.md`)

## Capítulo 3. Arquitetura

O sistema aplica compulsoriamente os princípios universais **STFB** (*Stable Top, Flexible Bottom*) e **DIP** (*Dependency Inversion Principle*). Módulos de alto nível e regras de domínio jamais dependem de detalhes de entrega, bancos de dados ou frameworks externos; ambos dependem de contratos e abstrações estáveis.

### 3.1 Conceito de Arquitetura (`DEC-09`)
Para aplicações de domínio e sistemas corporativos, o padrão *default* é a **Clean Architecture**, estruturada em quatro camadas concêntricas onde as dependências fluem estritamente de fora para dentro:

```mermaid
graph RL
    subgraph Legend["Legenda das Camadas da Clean Architecture (Direção das Dependências)"]
        direction RL
        L_F["Framework & Drivers"]:::framework -->|"depende de"| L_A["Adaptadores de Interface"]:::adapter
        L_A -->|"depende de"| L_U["Casos de Uso"]:::usecase
        L_U -->|"depende de"| L_E["Entidades de Domínio"]:::entity
    end

    classDef entity fill:#FF8C00,stroke:#333,color:#000
    classDef usecase fill:#FFD700,stroke:#333,color:#000
    classDef adapter fill:#90EE90,stroke:#333,color:#000
    classDef framework fill:#87CEEB,stroke:#333,color:#000
```

| Camada da Clean Architecture | Papel Arquitetural e Responsabilidade | Cor Visual | Código Hex |
| :--- | :--- | :--- | :--- |
| **Entidade** | Regras de negócio essenciais e estruturas de dados corporativas | Laranja | `#FF8C00` |
| **Caso de Uso** | Orquestração de fluxos de negócio específicos da aplicação | Dourado | `#FFD700` |
| **Adaptador de Interface** | Conversores de dados entre casos de uso e agentes externos (gateways, controllers) | Verde Claro | `#90EE90` |
| **Framework & Drivers** | Mecanismos de entrega externa, SGBDs, bibliotecas de UI e ferramentas web | Azul Céu | `#87CEEB` |

#### Bloco Obrigatório de Exceção (*Opt-Out* Justificado via ADR — `DEC-09`)
Caso o projeto instanciado configure um script utilitário CLI, rotina de ETL, biblioteca matemática pura, prova de conceito (PoC) ou repositório de infraestrutura como código (IaC), a imposição de quatro camadas da Clean Architecture constitui sobre-engenharia. Nessas hipóteses:
1. É obrigatório emitir um Registro de Decisão Arquitetural formal em `docs/adrs/NNNN-titulo.md` fundamentando o estilo arquitetural simplificado adotado (ex.: Hexagonal, Camadas Clássicas, Pipeline);
2. Os princípios invariantes **STFB** e **DIP** devem permanecer preservados;
3. O diagrama de arquitetura deve apresentar legenda personalizada com código de cores explícito.

### 3.2 Componentes
Diagrama de componentes do sistema aplicando a paleta oficial:

```mermaid
graph TD
    UI["CLI / Interface Web"]:::framework --> CTRL["Controlador"]:::adapter
    CTRL --> UC["Caso de Uso Principal"]:::usecase
    UC --> ENT["Entidade de Negócio"]:::entity
    UC --> GW["Gateway / Porta Abstrata"]:::usecase
    REPO["Repositório Concreto"]:::adapter -.->|"implementa DIP"| GW
    REPO --> DB[("Banco de Dados")]:::framework

    classDef entity fill:#FF8C00,stroke:#333,color:#000
    classDef usecase fill:#FFD700,stroke:#333,color:#000
    classDef adapter fill:#90EE90,stroke:#333,color:#000
    classDef framework fill:#87CEEB,stroke:#333,color:#000
```

| Componente | Camada | Responsabilidade Primária | Dependências Autorizadas |
| :--- | :--- | :--- | :--- |
| `[NomeComponente1]` | Entidade | Encapsular lógica invariante | Nenhuma dependência externa |
| `[NomeComponente2]` | Caso de Uso | Orquestrar execução transacional | Entidades e Portas Abstratas |
| `[NomeComponente3]` | Adaptador | Converter DTOs e requisições | Casos de Uso e Contratos |
| `[NomeComponente4]` | Framework | Conectar SGBD e infraestrutura | Adaptadores e Bibliotecas Externas |

### 3.3 Estrutura de Arquivos
Mapeamento determinístico dos componentes para a topologia física de diretórios (`DEC-11`):

```text
{project-root}/
├── docs/
│   ├── spec/
│   │   ├── spec-foundation.md
│   │   └── spec-architecture.md
│   └── adrs/
├── src/
│   ├── domain/               <-- Camada Entidade (#FF8C00)
│   ├── application/          <-- Camada Caso de Uso (#FFD700)
│   ├── adapters/             <-- Camada Adaptador (#90EE90)
│   └── infrastructure/       <-- Camada Framework & Drivers (#87CEEB)
└── tests/
```

### 3.4 Modelo de Domínio
Definição estrutural de entidades, agregação e transições de estado do sistema com coloração por camada:

```mermaid
classDiagram
    class EntidadeDominio {
        +UUID id
        +validarEstado() Boolean
    }
    class ObjetoValor {
        +String hash
    }
    EntidadeDominio *-- ObjetoValor
```

### 3.5 Comportamento
Fluxo temporal de processos críticos via diagramas de sequência:

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário / Cliente
    participant A as Adaptador / Controller
    participant UC as Caso de Uso
    participant R as Repositório Abstrato
    U->>A: Disparar Requisição
    A->>UC: Executar Ação (DTO)
    UC->>R: Consultar / Persistir Estado
    R-->>UC: Retorno Consistente
    UC-->>A: Resposta do Domínio
    A-->>U: Resposta Formatada (200 OK)
```

### 3.6 Decisões Arquiteturais
Índice de decisões registradas formalmente no diretório canônico `docs/adrs/` (`DEC-11`), sem duplicar conteúdo textual:

| ID da Decisão | Título Canônico da ADR | Status Corrente | Resumo da Deliberação e Impacto | Link de Navegação |
| :--- | :--- | :--- | :--- | :--- |
| **ADR-0001** | Adoção do Padrão Arquitetural | `draft` | Deliberação sobre Clean Architecture ou opt-out justificado | [ADR-0001](../adrs/0001-adocao-arquitetura.md) |

---

## Capítulo 4. Especificação Concreta

Camada de volatilidade técnica contendo contratos, interfaces e cenários executáveis diretamente traduzíveis em testes automatizados.

### 4.1 Cenários de Aceite (Gherkin BDD Obrigatório)
Todo cenário é redigido na sintaxe BDD com vinculação compulsória ao requisito de origem no formato exato `(traces: FR-xxx)`.

**Vereditos Válidos de Homologação:**
* `PASS`: Critérios de aceite integralmente comprovados por evidência observável.
* `CONDITIONAL`: Aceite temporário com pendência controlada registrada.
* `FAIL`: Violação de critério de aceite; bloqueia integração.
* `SKIP`: Cenário não executado justificadamente no ciclo corrente.

```gherkin
Feature: [Nome da Funcionalidade Concreta]

  Background:
    Given o sistema está operacional e com credenciais de homologação válidas

  Rule: [Nome da Regra de Negócio Primária]

    Scenario: SC-001 [Título do Cenário de Sucesso] (traces: FR-001)
      Given [estado inicial do sistema consistente]
      And [parâmetros de entrada válidos fornecidos]
      When [a operação principal for disparada]
      Then [a resposta esperada deve ser emitida com sucesso]
      And [o novo estado deve ser gravado de forma imutável]
      But [nenhum alerta de segurança deve ser gerado]

    # Resultado: PASS / CONDITIONAL / FAIL / SKIP
    # Observação: [Evidência observável de execução ou pendência registrada]

    Scenario: SC-002 [Título do Cenário de Exceção] (traces: FR-004)
      Given [estado do sistema ativo]
      When [um payload corrompido for recebido]
      Then [o sistema deve rejeitar o processamento com código de erro específico]
      And [um registro de falha de segurança deve ser gerado no log estruturado]

    # Resultado: PASS / CONDITIONAL / FAIL / SKIP
    # Observação: [Evidência observável de execução]
```

### 4.2 Contratos de Interface e Definição de APIs
Especificação agnóstica de endpoints e comandos:

```yaml
endpoint: /api/v1/recurso
metodo: POST
headers:
  Content-Type: application/json
  Authorization: Bearer {{TOKEN}}
requisicao:
  tipo: object
  propriedades_obrigatorias: [identificador, operacao]
resposta_sucesso:
  status: 200 OK
  payload: { status: "processado", timestamp: "ISO-8601-UTC" }
resposta_erro:
  status: 400 Bad Request
  payload: { codigo_erro: "ERR_VALIDACAO", mensagem: "Descricao estruturada" }
```

### 4.3 Esquema de Dados e Persistência
Estrutura tabular e tipos físicos das entidades:

| Campo Físico | Tipo de Dados | Modificadores | Regra de Integridade e Validação |
| :--- | :--- | :--- | :--- |
| `id` | UUID | PK, Not Null | Identificador unívoco gerado deterministicamente |
| `data_registro` | Timestamp UTC | Not Null | Carimbo temporal ISO 8601 com sufixo Z |
| `estado` | String (Enum) | Not Null | Transição controlada conforme máquina de estados |

### 4.4 Tratamento de Erros e Exceções
Mapeamento formal de contingências do sistema:

| Código de Erro Canônico | Severidade | Condição Disparadora | Ação Mitigadora e Resposta Emitida |
| :--- | :--- | :--- | :--- |
| `ERR_PAYLOAD_INVALIDO` | Medium | Entrada com esquema corrompido | Rejeição 400 sem alteração de estado |
| `ERR_CONEXAO_EXPIRADA` | High | Falha transiente na porta de dados | Retry automático exponencial e circuit breaker |

---

## Capítulo 5. Estratégia de Testes

Define a governança de verificação do sistema delegando o detalhamento de casos à IA, condicionada à calibração de risco por tarefa (`DEC-10`).

### 5.1 Matriz de Níveis de Teste
| Nível de Teste | Alvo Arquitetural | Política de Execução | Ferramenta / Mecanismo | Critério de Aceitação no Portão |
| :--- | :--- | :--- | :--- | :--- |
| **Unitário** | Lógica pura de domínio e casos de uso | Automação gerada por IA | Runner nativo da stack | Taxa de aprovação de 100% dos testes unitários |
| **Integração** | Gateways, adaptadores e persistência | Verificação de contratos e fronteiras | Mocks e contêineres de teste | 100% de passagem nos fluxos mapeados |
| **Desempenho** | APIs críticas e gargalos de concorrência | Baseada nas metas dos NFRs (Cap. 2) | Gerador de carga estruturado | Latência e vazão dentro dos limiares NFR |
| **E2E / UAT** | Fluxos transversais de ponta a ponta | Vinculada aos cenários Gherkin (Cap. 4) | Framework de teste ponta a ponta | Todos os cenários com veredito `PASS` |

### 5.2 Parâmetros de Instanciação Calibrados por Risco (`DEC-10`)
* **Diretriz de Cobertura (`{{COVERAGE_POLICY}}`):** Meta referencial de 80% para módulos de domínio crítico, parametrizável por ADR segundo criticidade.
* **Orçamento de Contexto (`{{CONTEXT_BUDGET}}`):** Teto atencional por ciclo operacional para preservar o Funtor de Esquecimento (`DEC-14`).
* **Modelo de Portões de Qualidade (`{{GATE_MODEL}}`):** Bloqueio imediato para achados de severidade *Critical* (0) e *High* (0).

---

## Capítulo 6. Conformidade com Princípios de Design

Checklist de metanível para auditoria da especificação e código contra os 25 princípios consagrados da engenharia de software:

| Categoria | ID | Nome Completo do Princípio | Perspectiva de Auditoria e Verificação | Veredito |
| :--- | :--- | :--- | :--- | :--- |
| **Nomenclatura** | `Naming` | Revelação de Intenção | Nomes expressam propósito e respeitam o vocabulário do Glossário (1.8)? | [ ] Conforme |
| **Dependências** | `Dep-Dir` | Direção de Dependências | O fluxo de dependências aponta estritamente para o núcleo estável? | [ ] Conforme |
| **Dependências** | `SDP` | Princípio das Dependências Estáveis | Módulos voláteis dependem exclusivamente de módulos mais estáveis? | [ ] Conforme |
| **Simplicidade** | `KISS` | *Keep It Simple, Stupid* | Foi adotada a solução funcional mais enxuta sem sofisticação prematura? | [ ] Conforme |
| **Simplicidade** | `YAGNI` | *You Aren't Gonna Need It* | O artefato está livre de recursos especulativos ou código morto? | [ ] Conforme |
| **Simplicidade** | `DRY` | *Don't Repeat Yourself* | Definições de domínio e esquemas de dados residem em fonte única? | [ ] Conforme |
| **Separação** | `SoC` | Separação de Interesses | Aspectos de apresentação, negócio e persistência estão desacoplados? | [ ] Conforme |
| **Separação** | `SRP` | Princípio da Responsabilidade Única | Cada classe, módulo ou arquivo possui apenas uma razão para mudar? | [ ] Conforme |
| **Separação** | `SLAP` | *Single Level of Abstraction Principle* | O nível de abstração dentro de funções e métodos é homogêneo? | [ ] Conforme |
| **SOLID** | `OCP` | Princípio Aberto-Fechado | O módulo está aberto para extensão via contratos e fechado para alteração? | [ ] Conforme |
| **SOLID** | `LSP` | Princípio da Substituição de Liskov | Subtipos preservam o comportamento e as pré/pós-condições do supertipo? | [ ] Conforme |
| **SOLID** | `ISP` | Princípio da Segregação de Interfaces | As interfaces são específicas e coesas, sem forçar métodos não utilizados? | [ ] Conforme |
| **SOLID** | `DIP` | Princípio da Inversão de Dependências | Módulos de alto nível dependem de abstrações e interfaces desacopladas? | [ ] Conforme |
| **Acoplamento** | `LoD` | Lei de Demeter (*Princípio do Mínimo Conhecimento*) | O código interage apenas com colaboradores imediatos sem navegar em cadeias? | [ ] Conforme |
| **Acoplamento** | `CQS` | Separação Comando-Consulta | Métodos modificadores de estado não retornam dados e vice-versa? | [ ] Conforme |
| **Legibilidade** | `POLA` | Princípio da Menor Surpresa | O comportamento do sistema é previsível e alinhado à intuição do operador? | [ ] Conforme |
| **Legibilidade** | `PIE` | *Program Intently and Expressively* | O código comunica claramente sua finalidade técnica e regras de negócio? | [ ] Conforme |
| **Testabilidade** | `Testability` | Verificabilidade Automatizada | O design permite injeção facilitada de dublês de teste (mocks/stubs)? | [ ] Conforme |
| **Pureza** | `Pure/Impure` | Separação entre Funções Puras e Efeitos Colaterais | Funções determinísticas estão isoladas de operações de I/O e mutações? | [ ] Conforme |
| **Transições** | `State-Trans` | Controle Formal de Transição de Estados | Validações de pré-condição ocorrem antes da gravação de transições? | [ ] Conforme |
| **Concorrência** | `Concurrency` | Segurança em Concorrência | Riscos de condição de corrida (*race conditions*) e *deadlocks* foram prevenidos? | [ ] Conforme |
| **Erros** | `Err-Prop` | Propagação Estruturada de Erros | Erros são interceptados, tipados e tratados sem silenciamento espúrio? | [ ] Conforme |
| **Recursos** | `Res-Life` | Ciclo de Vida Pareado de Recursos | Alocação e liberação de memória, arquivos e conexões estão pareadas? | [ ] Conforme |
| **Imutabilidade** | `Immutability` | Preferência por Objetos Imutáveis | Estados persistentes e mensagens são imutáveis após instanciação? | [ ] Conforme |
| **Eficiência** | `Res-Effic` | Eficiência de Recursos Computacionais | O uso de memória, ciclos de CPU e armazenamento é racional e proporcional? | [ ] Conforme |

---

## Apêndice

### A.1 Referências Normativas
* ISO/IEC/IEEE 29148:2018 — *Systems and software engineering — Life cycle processes — Requirements engineering*.
* Martin, Robert C. — *Clean Architecture: A Craftsman's Guide to Software Structure and Design*.
* IETF RFC 2119 & RFC 8174 — *Key words for use in RFCs to Indicate Requirement Levels*.
* Mavin, A. et al. — *EARS: Easy Approach to Requirements Syntax* (IEEE, 2009).

### A.2 Licenças
Informações de licenciamento de dependências e ferramentas instanciadas no projeto.

### A.3 Histórico de Alterações do Documento
Trilha de versões e intervenções mantida no rodapé mecatrônico.

<doc:footer>
  <doc:updated_by>{{OWNER_AGENT}}</doc:updated_by>
  <doc:updated_at>2026-11-30T00:00:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T00:00:00Z" by="{{OWNER_AGENT}}" action="Emissao inicial da camada de arquitetura e especificacao (draft)" />
  </doc:change_log>
</doc:footer>
````

---

## 4. Molde Enxuto de ADR (`docs/adrs/NNNN-titulo.md`)

Todo Registro de Decisão Arquitetural reside em `{project-root}/docs/adrs/NNNN-titulo.md` (`DEC-11`), suportando o índice da Seção 3.6 e a formalização do *opt-out* de Clean Architecture (`DEC-09`).

````markdown
<doc:common_block>
  <!-- Identification -->
  <doc:schema_version>0.0</doc:schema_version>
  <doc:file_type>decision</doc:file_type>
  <doc:form_block_cardinality>single</doc:form_block_cardinality>
  <doc:language>pt</doc:language>

  <!-- Document State -->
  <doc:document_status>draft</doc:document_status>

  <!-- Workflow -->
  <doc:owner>{{OWNER_AGENT}}</doc:owner>
  <doc:commissioned_by>user</doc:commissioned_by>
  <doc:consumed_by>all-agents</doc:consumed_by>

  <!-- Context -->
  <doc:project>{{PROJECT_NAME}}</doc:project>
  <doc:purpose>Registrar deliberacao arquitetural formal e justificada para governanca do repositorio.</doc:purpose>
  <doc:summary>ADR formalizando decisao arquitetural sob padrao Y e consequencias E/C/A/D/R em estrita conformidade com regras-projeto.md.</doc:summary>

  <!-- References -->
  <doc:related_docs>
    <doc:input>docs/spec/spec-architecture.md</doc:input>
    <doc:ref>regras-projeto.md</doc:ref>
  </doc:related_docs>

  <!-- Provenance -->
  <doc:created_by>{{OWNER_AGENT}}</doc:created_by>
  <doc:created_at>2026-11-30T00:00:00Z</doc:created_at>
</doc:common_block>

<decision:form_block>
  <decision:adr_id>ADR-{{ADR_NUMBER}}</decision:adr_id>
  <decision:adr_status>draft</decision:adr_status>
  <decision:stfb_impact_layer>3</decision:stfb_impact_layer>
  <decision:clean_arch_opt_out>false</decision:clean_arch_opt_out>
</decision:form_block>

# ADR-{{ADR_NUMBER}}: [Título da Decisão Arquitetural]

## 1. Status
`draft` | `review` | `approved` | `superseded`

## 2. Contexto e Declaração da Necessidade
[Descrição objetiva do problema técnico, forças atuantes e requisitos que exigem a tomada de decisão arquitetural.]

## 3. Decisão (Formato Declaração-Y)
No contexto de **[contexto de engenharia e forças técnicas atuantes]**,  
decidimos adotar **[opção técnica ou padrão selecionado]**,  
para alcançar **[benefício principal ou requisito atendido]**,  
aceitando **[consequência negativa ou concessão de engenharia conhecida]**.

## 4. Alternativas Consideradas e Motivo da Rejeição
* **Alternativa A:** [Descrição sumária]. Rejeitada devido a [motivo objetivo].
* **Alternativa B:** [Descrição sumária]. Rejeitada devido a [motivo objetivo].

## 5. Consequências e Trade-Offs (Modelo E/C/A/D/R)
* **Econômicas (E):** [Impacto em custo computacional, tokens ou recursos de infraestrutura].
* **Complexidade (C):** [Variação no esforço cognitivo, manutenção ou curva de aprendizagem].
* **Arquiteturais (A):** [Impacto na direção de dependências, acoplamento e contratos de interface].
* **Desempenho (D):** [Variação esperada em latência, taxa de transferência ou consumo de memória].
* **Risco (R):** [Vulnerabilidades técnicas residuais e estratégias de contingência associadas].

<doc:footer>
  <doc:updated_by>{{OWNER_AGENT}}</doc:updated_by>
  <doc:updated_at>2026-11-30T00:00:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T00:00:00Z" by="{{OWNER_AGENT}}" action="Registro inicial de proposta de decisao arquitetural (draft)" />
  </doc:change_log>
</doc:footer>
````

---

## 5. Diretrizes de Navegação sob Contexto Mínimo Suficiente (`DEC-14`)

Para assegurar a máxima economia atencional dos modelos de linguagem e erradicar o desperdício de tokens com marcações redundantes, o endereçamento intra e interdocumental rege-se pelos seguintes critérios determinísticos:
1. **Âncoras Nativas GFM:** Todo título em Markdown (`#`, `##`, `###`) gera deterministicamente um identificador de âncora navegável em conformidade com o *GitHub Flavored Markdown*. É terminantemente proibido inserir tags HTML manuais redundantes (`<a name="..."></a>`) imediatamente adjacentes a títulos Markdown.
2. **Identificadores Canônicos Opacos:** Requisitos, cenários, componentes e ADRs são referenciados univocamente por seus IDs opacos (`FR-xxx`, `NFR-xxx`, `SC-xxx`, `CMP-xxx`, `ADR-xxxx`), permitindo busca vetorial e exata sem dependência de rótulos mutáveis.
3. **Uso Excepcional de Tags HTML:** O emprego de âncoras explícitas `<a name="..."></a>` é admitido estritamente para demarcar parágrafos conceituais, equações isoladas ou células de tabelas extensas que não possuam cabeçalho Markdown próprio.
4. **Rotas Relativas Determinísticas:** Todos os elos entre arquivos utilizam exclusivamente caminhos relativos auditáveis baseados na topologia unificada (`docs/spec/`, `docs/adrs/`, `project-management/handoff/`, `project-records/reviews/`), sendo proibido o uso de caminhos absolutos de sistema operacional.

<doc:footer>
  <doc:updated_by>ai-architect</doc:updated_by>
  <doc:updated_at>2026-11-30T07:40:00Z</doc:updated_at>
  <doc:change_log>
    <entry at="2026-11-30T00:00:00Z" by="ai-architect" action="Consolidacao do gabarito spec-templates.md (v1.0.0-draft) sob DEC-01 a DEC-14" />
    <entry at="2026-11-30T07:40:00Z" by="ai-architect" action="revisao cirurgica 1.0.1-draft: custodia transferida para user, remocao de ref inexistente docs/adrs/0000-template.md, delimitadores de 4 crases nos moldes externos (M4-02), exemplo de ADR em status draft (M4-03) e alinhamento ao 33o tipo spec-template de regras-projeto.md v1.0.2-draft" />
  </doc:change_log>
</doc:footer>