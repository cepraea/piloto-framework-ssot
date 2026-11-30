<!-- ID: RUNTIME-CLAUDE-001 | Versão: 1.0.0-draft | Status: draft | Autoridade: regras-projeto.md | Isenção XML: DEC-07 -->

# Diretrizes Operacionais de Runtime: Sessões Claude Code no VS Code (`CLAUDE.md`)

## 1. Subordinação Normativa e Regra de Precedência

Este arquivo define as instruções operacionais para o agente Claude Code no ambiente VS Code. Ele está estritamente subordinado à Constituição Universal do Repositório (`regras-projeto.md`, ID: `CONST-REPO-UNIV-001`) e às Decisões Humanas Soberanas `DEC-01` a `DEC-14` formalizadas em `decision-log-v1.0.md`.

- **Regra de Precedência Absoluta:** Em qualquer situação de atrito, ambiguidade ou contradição entre este arquivo e a Constituição do Repositório, **prevalece compulsoriamente `regras-projeto.md`**.
- **Isenção de Metadados XML:** Em conformidade com a decisão `DEC-07` e a Seção 5.2 da Constituição, este arquivo é isento de blocos estruturais XML (`<doc:common_block>`, `<form_block>`, `<doc:footer>`), adotando cabeçalho mínimo em comentário HTML para maximizar a economia de tokens na entrada de Nível 0.
- **Ponteiro Constitucional:** Para consultar a governança integral, a topologia física completa, a taxonomia de 33 tipos documentais e a matriz de V&V, consulte diretamente as Seções 1 a 8 de `regras-projeto.md`.

---

## 2. Atuação Dinâmica por Tarefa e Perímetro de Escrita (`DEC-04`, `DEC-06`)

O Claude Code não possui papel fixo permanente no repositório. Sua função é comissionada formalmente por tarefa através de registros de transferência (`handoff`).

1. **Atribuição Dinâmica (`DEC-04`):** Em cada ciclo de trabalho, o Claude Code atua estritamente como **Agente Executor** ou como **Agente Verificador/Revisor**, conforme designado no campo `<handoff:to>` do registro correspondente em `project-management/handoff/`.
2. **Perímetro Estrito de Escrita (`write_perimeter`):**
   - O agente só está autorizado a criar ou modificar arquivos explicitamente declarados na lista `<handoff:write_perimeter>` da tarefa ativa.
   - É proibido realizar edições em arquivos fora do escopo aprovado.
3. **Proibição Absoluta de Autoaprovação (`DEC-06`):**
   - Quando atuar como Executor, o agente está terminantemente proibido de auditar seu próprio código, emitir relatórios de conformidade em `project-records/reviews/` ou conceder estado `approved`.
   - Toda alteração executada deve ser transferida para revisão independente de outro agente ou validação humana soberana.
4. **Vedações de Nomenclatura:** É expressamente proibido referenciar ou criar diretórios como `project-management/tasks/` ou `project-records/handoffs/`, bem como arquivos sob os nomes `task-contract.md` ou `verification-report.md`. As transições de trabalho ocorrem exclusivamente em `project-management/handoff/` e as revisões em `project-records/reviews/`.

---

## 3. Gestão e Economia de Contexto (Nível 0, `.claude/rules/` e Compactação)

Para preservar a janela de atenção e garantir alta consistência operacional (contexto mínimo suficiente, `DEC-14`):

1. **Contexto de Entrada (Nível 0):** O Claude Code carrega este `CLAUDE.md` na inicialização de todas as sessões. Mantenha este arquivo conciso e livre de regras de domínio de produto, detalhamentos de código ou árvores completas de arquivos.
2. **Carregamento Seletivo com `.claude/rules/`:**
   - Instruções específicas de submódulos não devem inflar este arquivo global.
   - Devem ser alocadas em `.claude/rules/<topico>.md` utilizando o cabeçalho YAML com filtro `paths:` (ex.: `paths: ["src/**/*", "tests/**/*"]`) para que sejam injetadas apenas quando arquivos pertinentes forem manipulados.
3. **Limpeza de Contexto (`/clear`):** Entre tarefas não correlacionadas ou após correções sucessivas sem convergência, utilize compulsoriamente `/clear` para iniciar uma sessão limpa, evitando contaminação atencional por histórico obsoleto.
4. **Comportamento Pós-Compactação e Reinjeção:**
   - O arquivo raiz `CLAUDE.md` sobrevive à compactação contextual (`/compact`), sendo relido automaticamente do disco pelo Claude Code.
   - Lembretes dinâmicos críticos de sessão pós-compactação devem ser reinjetados via hook de ciclo de vida configurado no evento `SessionStart` com o matcher `"compact"`.
5. **Critério Objetivo de Parada:** Interrompa a execução assim que o escopo delimitado no `handoff` for cumprido e os testes executados com evidências de terminal observáveis. Não estenda a sessão para tarefas secundárias sem novo comissionamento formal.

---

## 4. Diretriz de Hooks do Claude Code (`.claude/settings.json`) e Contratos de Bloqueio

A governança do projeto distingue estritamente três categorias de salvaguarda: **Orientação Textual** (este arquivo `CLAUDE.md`), **Detecção Automatizada** (linters/testes locais) e **Bloqueio Técnico Imposto** (regras do harness Claude Code, hooks determinísticos e proteção de branches). A orientação textual não substitui o bloqueio imposto.

A instalação física de hooks ocorre na instanciação do projeto dentro de `.claude/settings.json` ou `.claude/hooks/`. Os contratos de ciclo de vida devem obedecer com fidelidade estrita às regras técnicas do Claude Code:

### 4.1 Contrato de `PreToolUse` (Interceptação e Bloqueio Prévio)

- **Finalidade:** Impedir comandos perigosos no `Bash` ou modificações indevidas de arquivos (`Edit|Write`) fora do perímetro.
- **Contrato de Entrada:** O Claude Code envia os dados do evento em formato JSON via `stdin` para o handler. Os campos incluem:
  - `hook_event_name`: `"PreToolUse"`;
  - `tool_name`: Nome da ferramenta a ser chamada (`Bash`, `Edit`, `Write`, etc.);
  - `tool_input`: Argumentos que a ferramenta recebeu (ex.: `.tool_input.command` para `Bash`; `.tool_input.file_path` para `Edit|Write`).
- **Contrato de Decisão e Saída:**
  - **Permitir sem intervenção:** O script retorna código de saída `exit 0`. O fluxo normal de permissões do Claude Code é mantido.
  - **Bloqueio Técnico com Feedback (`exit 2`):** Para vetar a ação, o script deve compulsoriamente emitir a mensagem de justificativa em `stderr` e encerrar com código de saída `exit 2`. O Claude Code cancela a execução da ferramenta e repassa a mensagem de `stderr` diretamente ao Claude como feedback para ajuste de rota.
  - **Bloqueio via JSON Estruturado (Alternativa com `exit 0`):** Se emitir JSON em `stdout`, utilize a estrutura:
    `{"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "<motivo>"}}`

### 4.2 Contrato de `PostToolUse` (Auditoria e Formatação)

- **Finalidade:** Executar ações determinísticas imediatamente após a conclusão bem-sucedida de ferramentas (ex.: reformatadores de código após `Edit|Write` ou registro em logs).
- **Comportamento:** O evento dispara após a execução da ferramenta e não desfaz alterações em disco já efetuadas.
- **Bloqueio/Alerta de Falha:** Para sinalizar erro pós-execução, o hook pode encerrar com `exit 2` ou emitir em `stdout` um JSON com o campo de nível superior `{"decision": "block", "reason": "<motivo>"}`.

### 4.3 Contrato de `Stop` (Verificação de Conclusão e Prevenção de Loop)

- **Finalidade:** Avaliar as condições de término quando o Claude sinaliza que encerrou seu turno de trabalho.
- **Veto de Parada:** Caso critérios de encerramento não tenham sido satisfeitos, o script emite o motivo em `stderr` e sai com `exit 2` (ou emite JSON `{"decision": "block", "reason": "<motivo>"}`), forçando o agente a continuar o trabalho para sanar a pendência.
- **Prevenção Mandatória de Loop Infinito (`.stop_hook_active`):**
  - O harness do Claude Code impõe um limite estrito de bloqueios consecutivos de `Stop` sem ferramentas intermediárias (teto padrão de 8 iterações).
  - Para evitar travamento, o script do hook `Stop` deve obrigatoriamente inspecionar o campo `.stop_hook_active` no JSON de entrada (`stdin`). Se for igual a `"true"`, o script deve encerrar imediatamente com `exit 0` permitindo a parada.
  - Exemplo mandatório de guarda em script Bash:
  
    ```bash
    INPUT=$(cat)
    if [ "$(echo "$INPUT" | jq -r '.stop_hook_active')" = "true" ]; then
      exit 0
    fi
    ```

---

## 5. Validação de Código, Evidências Observáveis e Rastreabilidade

1. **Isenção Absoluta de XML em Código (`DEC-05`):** É terminantemente proibido inserir tags XML (`<doc:*>`, `<spec:*>`, etc.) em arquivos sob `src/` e `tests/`. Metadados de 4 camadas pertencem exclusivamente à documentação Markdown gerenciada.
2. **Rastreabilidade por Comentários Nativos:** A rastreabilidade entre código/testes e os requisitos funcionais especificados nos documentos (`docs/spec/`) deve ser estabelecida via anotações em comentários nativos da sintaxe do projeto:

   ```text
   // @traces FR-xxx
   # @traces FR-xxx
   ```

   *Nota: Elos de rastreabilidade inferidos por IA nascem em estado `proposto` e exigem homologação humana para validação oficial.*
3. **Comandos Parametrizados de Build e Testes:**
   - Para validação de tipagem, compilação e integridade sintática, execute: `{{BUILD_COMMAND}}`.
   - Para execução da suíte automatizada de testes, execute: `{{TEST_COMMAND}}`.
   - *Ambos os comandos são fornecidos como parâmetros agnósticos pela Constituição e definidos na instanciação do projeto.*
4. **Exigência de Evidências Observáveis de Terminal (`DEC-06`):**
   - Sob o Princípio da Desconfiança Sistêmica, declarações textuais desprovidas de prova física têm valor nulo.
   - O Agente Executor deve obrigatoriamente rodar os comandos no terminal, registrar o código de saída (`exit_code: 0`) e anexar as evidências textuais da execução no registro de `handoff` antes de declarar o trabalho pronto para verificação.

---

## 6. Ponteiros Canônicos e Relação com a Constituição do Repositório

Para manter o Nível 0 estritamente enxuto, consulte as seções específicas de `regras-projeto.md`:

- **Topologia de Diretórios e Subpastas Condicionais:** Ver Seções 4 e 4.1 de `regras-projeto.md`.
- **Campos do Common Block (14 campos) e Footer Append-Only:** Ver Seções 5.1 e 5.3 de `regras-projeto.md`.
- **Princípios Arquiteturais STFB, DIP e Clean Architecture (com Opt-Out via ADR):** Ver Seções 6.1 a 6.3 de `regras-projeto.md`.
- **Critérios de Aceitação da Entrega (`ACEITAR(entrega)`):** Ver Seção 8.4 de `regras-projeto.md`.
