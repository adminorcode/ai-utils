# GlobalAI

Base reutilizável de **rules** e **skills** para agentes de IA que trabalham em repositórios de software.

O objetivo é padronizar planejamento, implementação, testes, Pull Requests, ClickUp e entrega sem acoplar o agente a um repositório, lista, branch ou stack específica.

## Estrutura

```text
GlobalAI/
├── Rules/
│   ├── Angular/     # Convenções para projetos Angular
│   ├── C#/          # Arquitetura, domínio, APIs e persistência .NET
│   └── Project/     # Planejamento, escopo, tickets, branches e PRs
└── Skills/
    ├── implement-feature-ticket/
    ├── merge-and-close-ticket/
    ├── pr-to-clickup/
    └── write-kanban-tickets/
```

## Rules

Rules são instruções duráveis aplicadas durante o trabalho no código.

| Grupo | Conteúdo |
|---|---|
| `Rules/Project` | regra-base do projeto, controle de escopo, idioma de artefatos, escopo explícito e rastreabilidade entre ticket, plano, branch e PR. |
| `Rules/C#` | Clean Code, Clean Architecture, endpoints ASP.NET Core, organização e validação de domínio, nomenclatura e operações de persistência. |
| `Rules/Angular` | componentes, estado, templates, acessibilidade e internacionalização. |

As rules preservam decisões úteis e reutilizáveis, mas não fixam repositório, IDs do ClickUp, nomes de branches, comandos de teste ou versões de framework.

## Skills

Skills são workflows acionados para objetivos reconhecíveis.

| Skill | Quando usar |
|---|---|
| `implement-feature-ticket` | Implementar um ticket ou plano de ponta a ponta: entendimento, enriquecimento, branch, código, revisão, testes e handoff. |
| `pr-to-clickup` | Criar ou localizar um PR e vinculá-lo ao ticket do ClickUp. |
| `merge-and-close-ticket` | Fazer merge autorizado, atualizar a integração e fechar o ticket. |
| `write-kanban-tickets` | Criar ou revisar tickets com motivação, critérios de aceite e contexto técnico. |

## Convenção de trabalho numerado

Quando o projeto usa tickets numerados, os artefatos devem compartilhar o mesmo identificador:

```text
Ticket 52 - Relatório de conversões
Plans/52-relatorio-conversoes/
52-relatorio-conversoes   # branch
```

O fluxo padrão é:

```text
ticket → plano → branch → implementação e testes → Pull Request → integração → fechamento do ticket
```

ClickUp continua fazendo parte do fluxo quando o projeto o utiliza: o PR é vinculado ao ticket e o ticket só é fechado após o merge autorizado.

## Adaptação por projeto

Antes de aplicar a base a um projeto, documente no próprio repositório:

- sistema de tickets e lista/projeto ClickUp, se houver;
- localização dos planos;
- padrão de branches e branch de integração;
- estratégia de merge e requisitos de PR;
- comandos de build, lint e testes;
- stack, versões suportadas e convenções locais.

Essas decisões pertencem ao projeto consumidor. A base fornece o processo; o projeto fornece sua configuração concreta.

## Instalação

Consulte o [tutorial de instalação](INSTALLATION.md) para configurar a base no Cursor, Codex, TRAE e outros agentes.

## Manutenção da base

- Mantenha uma rule focada em uma responsabilidade.
- Mantenha uma skill focada em um workflow completo e reconhecível.
- Nunca adicione dados de um único cliente, repositório, token, URL privada ou ID de ferramenta à base.
- Novas convenções específicas devem ficar no projeto consumidor, não nesta base.
