---
name: status
description: Mostra a conta conectada ao Estúdio IA, a pasta desta conversa, o artefato ativo e se a API do construtor está disponível. Use quando a pessoa perguntar "qual conta", "status" ou "está conectado?".
---

# Estúdio IA status

Call `mcp__plugin_construtor-ploomes_ploomes-construtor__account_info` and summarize it in a few lines, in Brazilian Portuguese (pt-BR):

- the plugin version and its channel (production, dev or a branch channel with its name), exactly as the tool gives them;
- the account and the user (and, if it is a regular user, that their key changes every time they sign in);
- this conversation's folder;
- the artifacts on this machine and the active one;
- the builder API, its address and whether it answered (if it didn't, say that nothing can be saved or published now, and don't say the plugin is ready);
- Ploomes Flows and the harness (the installed version and, if the API serves another one, whether it is newer or older and that `atualizar_harness` replaces the installed one with it).

If the tool says the login is a consultation, summarize only the version, the account and user, the Ploomes MCP address and the folder, and say that this login consults the account and doesn't build screens, CPQ forms or flows.

If the tool answers that the account isn't connected, pass its message on, with the address of the Ploomes login page.
