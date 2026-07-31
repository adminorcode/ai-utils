# Tutorial de instalação para agentes de IA

Este guia instala a base GlobalAI em um projeto consumidor. As instruções usam PowerShell, mas a mesma estrutura pode ser copiada por qualquer sistema operacional.

## 1. Escolha o perfil aplicável

Não instale tudo indiscriminadamente.

| Tipo de projeto | Rules recomendadas | Skills recomendadas |
|---|---|---|
| Qualquer projeto | `Rules/Project` | `write-kanban-tickets`, `implement-feature-ticket` |
| .NET / C# | `Rules/Project` + `Rules/C#` | as skills gerais necessárias ao fluxo |
| Angular | `Rules/Project` + `Rules/Angular` | as skills gerais necessárias ao fluxo |
| .NET + Angular | todos os grupos | todas as skills |
| Projeto com ClickUp | `Rules/Project` | `pr-to-clickup` e `merge-and-close-ticket` |

## 2. Configure os dados do projeto consumidor

Antes de ativar as rules e skills, defina no repositório consumidor:

1. Onde ficam os planos, por exemplo `Plans/{numero}-{slug}/`.
2. A convenção de ticket e branch, por exemplo `{numero}-{slug}`.
3. A branch de integração e a estratégia de merge.
4. Os comandos reais de build, lint e testes.
5. O sistema de tickets e, se aplicável, a lista/projeto ClickUp.
6. As ferramentas autorizadas para criar PRs, comentar tickets, fazer merge e alterar status.

Não grave tokens, credenciais, IDs privados ou URLs privadas na base GlobalAI. Registre essas informações apenas na configuração segura do projeto ou do conector.

## 3. Instalar no Cursor

O Cursor usa rules em `.cursor/rules/` e skills em `.cursor/skills/`.

No PowerShell, substitua `$Target` pelo caminho do projeto consumidor:

```powershell
$Base = 'C:\Users\lucas\source\repos\GlobalAI'
$Target = 'C:\caminho\do\projeto-consumidor'

New-Item -ItemType Directory -Force -Path "$Target\.cursor\rules", "$Target\.cursor\skills" | Out-Null

# Obrigatórias para qualquer projeto
Copy-Item "$Base\Rules\Project\*.mdc" "$Target\.cursor\rules\" -Force

# Instale somente as stacks usadas pelo projeto
Copy-Item "$Base\Rules\C#\*.mdc" "$Target\.cursor\rules\" -Force
Copy-Item "$Base\Rules\Angular\*.mdc" "$Target\.cursor\rules\" -Force

# Copie apenas as skills necessárias
Copy-Item "$Base\Skills\write-kanban-tickets" "$Target\.cursor\skills\" -Recurse -Force
Copy-Item "$Base\Skills\implement-feature-ticket" "$Target\.cursor\skills\" -Recurse -Force
Copy-Item "$Base\Skills\pr-to-clickup" "$Target\.cursor\skills\" -Recurse -Force
Copy-Item "$Base\Skills\merge-and-close-ticket" "$Target\.cursor\skills\" -Recurse -Force
```

Reinicie o Cursor ou inicie uma nova conversa após a instalação. Em seguida, abra uma tarefa e confirme que as rules e skills aparecem no contexto disponível.

## 4. Instalar no Codex

No Codex, regras persistentes de repositório pertencem a `AGENTS.md`, e skills de repositório pertencem a `.agents/skills/`.

### 4.1 Rules no `AGENTS.md`

Crie ou atualize `AGENTS.md` na raiz do projeto consumidor. Copie para ele o **corpo** das rules aplicáveis — ou seja, o conteúdo após o front matter YAML inicial.

Exemplo de estrutura:

```md
# Instruções do repositório

## Base GlobalAI

[corpo de Rules/Project/project.mdc]
[corpo de Rules/Project/scope-guardian.mdc]
[corpo de Rules/Project/tickets-plans-branches.mdc]

## Convenções locais

- Planos: `Plans/{numero}-{slug}/`
- Integração: `develop`
- Testes: `dotnet test` e `npm test`
```

Para áreas especializadas, crie um `AGENTS.md` mais próximo do código, como `app/AGENTS.md` para instruções Angular ou `src/AGENTS.md` para C#. O Codex combina a orientação da raiz com a orientação mais próxima da pasta de trabalho.

### 4.2 Skills em `.agents/skills`

```powershell
$Base = 'C:\Users\lucas\source\repos\GlobalAI'
$Target = 'C:\caminho\do\projeto-consumidor'

New-Item -ItemType Directory -Force -Path "$Target\.agents\skills" | Out-Null
Copy-Item "$Base\Skills\*" "$Target\.agents\skills\" -Recurse -Force
```

Reinicie o Codex se uma nova skill não aparecer. As skills podem ser selecionadas automaticamente pela descrição ou invocadas pelo nome, por exemplo: `$implement-feature-ticket`.

Para uso pessoal em todos os repositórios, instale as skills em `$HOME/.agents/skills/`. Para distribuição mais ampla, empacote as skills em um plugin.

## 5. Instalar no TRAE

No TRAE, rules podem ser criadas pela interface em **AI Management > Rules**. Para cada projeto consumidor, crie uma regra de projeto e cole o corpo das rules selecionadas, sem o front matter YAML.

Recomendação de composição:

1. Criar uma regra-base com `Rules/Project/project.mdc`, `scope-guardian.mdc`, `plans-no-optional.mdc` e `tickets-plans-branches.mdc`.
2. Criar uma regra de stack com o grupo `Rules/C#` e/ou `Rules/Angular` aplicável.
3. Criar uma regra curta de configuração local com caminhos de planos, branch de integração, comandos de teste e sistema de tickets.

Mantenha cada regra objetiva. O TRAE estabelece limite de 20.000 bytes para rules e prioriza, nesta ordem: instrução do usuário, prompt de agente customizado, regra do usuário e regra do projeto.

As skills reutilizáveis podem ser disponibilizadas no diretório `.agents/skills/`, que o TRAE suporta para plugins de skill:

```powershell
$Base = 'C:\Users\lucas\source\repos\GlobalAI'
$Target = 'C:\caminho\do\projeto-consumidor'

New-Item -ItemType Directory -Force -Path "$Target\.agents\skills" | Out-Null
Copy-Item "$Base\Skills\*" "$Target\.agents\skills\" -Recurse -Force
```

Reabra o projeto ou inicie uma nova conversa depois da configuração. Para ações de ClickUp, conecte o MCP ou ferramenta autorizada no TRAE antes de usar as skills de PR e merge.

Referências: [boas práticas de Rules do TRAE](https://www.trae.ai/blog/trae_tutorial_0825?v=1) e [changelog do TRAE](https://www.trae.ai/changelog?trk=organization_guest_main-feed-card-text).

## 6. Instalar em outro agente

Se o agente não possuir suporte nativo a rules ou skills:

1. Use `Rules/Project` como instruções de sistema ou instruções do repositório.
2. Adicione o grupo de stack correspondente (`C#` e/ou `Angular`).
3. Forneça a `SKILL.md` adequada como procedimento quando o objetivo do usuário corresponder ao workflow.
4. Mantenha os dados específicos do projeto em um arquivo local de instruções, separado da base.

## 7. Configurar o fluxo ClickUp

As skills `pr-to-clickup` e `merge-and-close-ticket` pressupõem que o agente tenha acesso autorizado ao ClickUp e ao provedor Git.

Antes de usá-las, confirme:

- o conector ou MCP do ClickUp está disponível e autenticado;
- o agente pode pesquisar, comentar e atualizar tickets;
- o agente pode consultar e criar Pull Requests;
- a lista/projeto ClickUp, a branch-alvo e a estratégia de merge estão documentadas no repositório;
- a ação externa foi solicitada pelo usuário.

Essas skills não devem adivinhar ticket, lista, branch ou permissão; elas devem descobrir ou receber esses dados no contexto do projeto.

## 8. Verificação pós-instalação

Use esta checklist:

- [ ] As rules selecionadas correspondem à stack do projeto.
- [ ] O projeto documenta plano, ticket, branch de integração e testes.
- [ ] Ticket, pasta do plano e branch compartilham `{numero}-{slug}` quando houver numeração.
- [ ] As skills estão em diretórios individuais com `SKILL.md` válido.
- [ ] O agente reconhece `implement-feature-ticket` e `write-kanban-tickets`.
- [ ] As integrações de ClickUp e Git estão autenticadas antes de ações externas.
- [ ] Nenhuma credencial, token ou ID privado foi copiado para a base.

## Referências do Codex

- [AGENTS.md e instruções persistentes](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)
- [Skills no Codex](https://developers.openai.com/plugins/concepts/skills.md)
