---
name: conectar
description: Conecta a conta da Ploomes ao Estúdio IA, abrindo a página de login no navegador. Use quando a pessoa pedir "conectar", "fazer login", "autenticar" ou "como eu autentico".
---

# Connect the Estúdio IA account

Call `mcp__plugin_construtor-ploomes_ploomes-construtor__conectar_conta` without arguments and answer in Brazilian Portuguese (pt-BR), in a few lines:

- If it asks for the person's agreement with Ploomes' AI terms of use (the first use on this machine), do what it says: ask the question word for word and, only after the person answers "Concordo", go on as it says.
- If it asks how the person wants to use the plugin, ask that question word for word, with its two answers in order, and call `conectar_conta` with the `modo` of their answer (`consultar` or `construir`), plus `aceite_termos: true` when they have just agreed with the terms.
- If it opened a login page, pass its message on with the page address, and tell the person to come back when the page says "Conta conectada". The message says whose User-Key the page takes. Never ask for the key in the conversation.
- If the person comes back saying the Estúdio IA login page did not accept their key because they are not an administrator, tell them that the Estúdio IA builds only with the User-Key of an administrator's integration user. If the tool's message offered another way, follow what it says.
- If the account is already connected, say which account and user, and, when the tool names the login's `modo`, whether it is connected for consulting or for building. Ask whether they want to switch, and only if they say yes, call `conectar_conta` with `trocar: true` (and `modo` when the tool takes one and they want the other way).
