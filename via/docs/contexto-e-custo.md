# Contexto e custo por turno: conectores, plugins e skills

Registro de 28/11/2026, conferido na documentação oficial. Serve a qualquer instância que precise decidir o que deixar ativo.

## O que entra em todo turno

| Item | O que entra no contexto | Onde se controla |
|---|---|---|
| Conectores (MCP) | Depende do modo de acesso (abaixo). Em "Always available", todas as ferramentas desde o início. | Por conversa: `+` (ou `/`) > Connectors > Tool access |
| Plugins ativos | Nome e descrição de cada skill, agente e comando, usados ou não. | Conta: página Plugins (antiga Customize > Plugins) > Uninstall |
| Skills da conta | Nome e descrição de cada uma. | Conta: página Plugins |
| Permissões ("Always allow", "Needs approval", "Blocked") | Nada. Só decidem se o uso pede clique. | Página do conector > Tool permissions |

## Modos de acesso aos conectores (por conversa, não por conta)

- **Auto** (padrão): o Claude decide quais conectores carregar conforme a tarefa.
- **Always available**: tudo carrega no início. A documentação recomenda só para menos de 10 conectores de uso constante.
- **On demand**: nada carrega até o Claude buscar o conector da tarefa. A documentação recomenda para 10 ou mais conectores, ou quando a conversa bate no limite de comprimento. Custo: às vezes um passo extra para achar a ferramenta.

Na conta do titular, que tem mais de 20 conectores, o modo adequado é **On demand**. [PROPOSTO: Claude, 2026-11-28]

## CLI

- Não há CLI para configurar o claude.ai. Conectores por conversa, plugins da conta e permissões se mudam na interface web ou no app.
- Plugins instalados pelo CLI do Claude Code (`/plugin`, `claude plugin install`) ficam só na máquina e não vão para a conta do claude.ai. Os da conta sincronizam para o Claude Code.
- No Claude Code da VM: `claude plugin details <nome>` (no shell) mostra o custo de contexto do plugin. `/context` mostra o peso das ferramentas MCP. `/doctor` lista skills, MCP e plugins sem uso e recomenda desativar. `/usage` atribui o consumo recente a skills, plugins e MCP.

## Fontes

- Manage Claude's tool access: https://support.claude.com/en/articles/13730515-manage-claude-s-tool-access
- Use connectors: https://support.claude.com/en/articles/11176164-use-connectors
- Plugins page: https://support.claude.com/en/articles/17740565
- Plugins on claude.ai: https://claude.com/docs/plugins/overview
- Measure plugin cost (Claude Code): https://code.claude.com/docs/en/plugins/measure
- Install and manage plugins (Claude Code): https://code.claude.com/docs/en/plugins/install
