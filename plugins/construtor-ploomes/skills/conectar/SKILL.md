---
name: conectar
description: Conecta a conta da Ploomes ao Estúdio IA, abrindo a página de login no navegador. Use quando a pessoa pedir "conectar", "fazer login", "autenticar" ou "como eu autentico".
---

# Connect the Estúdio IA account

Call the `conectar_conta` tool of the plugin's `ploomes-construtor` server without arguments and answer in a few lines:

- If it asks for the person's agreement with Ploomes' AI terms of use (the first use on this machine), do what it says: ask the question word for word and, only after the person answers "Concordo", call `conectar_conta` with `aceite_termos: true`.
- If it opened the login page, pass its message on with the page address, and tell the person to come back when the page says "Conta conectada". The message says whose User-Key the page takes. Never ask for the key in the conversation.
- If the person comes back saying the Estúdio IA login page did not accept their key because they are not an administrator, tell them that the Estúdio IA builds only with the User-Key of an administrator's integration user.
- If the account is already connected, say which account and user. Ask whether they want to switch, and only if they say yes, call `conectar_conta` with `trocar: true`.
