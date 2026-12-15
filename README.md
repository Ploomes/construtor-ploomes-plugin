# Estúdio IA

Plugin do Claude Code e do Codex para construir no CRM de um cliente da Ploomes conversando. Você pede uma tela, um formulário de CPQ, uma configuração da conta ou um fluxo, e o agente constrói. A prévia abre numa página local. Cada turno em que o agente escreve na pasta vira uma versão na conta, e a publicação é um botão na página, que sempre pede confirmação.

## Instalar

No Claude Code:

```
/plugin marketplace add Ploomes/construtor-ploomes-plugin
/plugin install construtor-ploomes@construtor-ploomes
```

Depois, rode `/reload-plugins` ou abra uma conversa nova, para o plugin carregar.

Instalar não pede login. A página de login abre no seu primeiro pedido ao Estúdio IA, ou quando você roda `/construtor-ploomes:conectar`.

Se a sua organização já cadastrou este marketplace, o Estúdio IA aparece direto na lista de plugins do Claude Code. Nesse caso, não instale também pelo terminal: as duas cópias aparecem lado a lado na lista de plugins.

### No Codex (experimental)

O Estúdio IA no Codex é experimental: ele pode mudar de uma versão para outra, e alguns comportamentos ainda são diferentes dos do Claude Code.

No terminal:

```
codex plugin marketplace add Ploomes/construtor-ploomes-plugin
codex plugin add construtor-ploomes@construtor-ploomes
```

Na primeira conversa depois de instalar, o Codex avisa que os hooks do plugin precisam de revisão. Escolha confiar neles ("Trust all and continue"), ou aprove-os depois em `/hooks`. Sem essa aprovação, o Estúdio IA recusa os pedidos, porque são os hooks que protegem o login da conta e salvam cada versão. O Codex pede a aprovação de novo a cada atualização do plugin.

O Codex também pede permissão na primeira vez que o agente usa cada ferramenta do plugin. Para não ser perguntado de novo, escolha "Always allow".

O Estúdio IA no Codex funciona no Windows, no macOS e no Linux.

### No Claude Code Desktop

O Desktop usa os plugins instalados no Claude Code da mesma máquina. Instale pelo terminal, com os comandos acima, e abra uma conversa nova no Desktop. Lá, a página de login e a página do plugin Estúdio IA abrem no painel Browser, ao lado da conversa, e não no navegador.

## O que você precisa

- **Claude Code, ou o Codex (experimental).**
- **Um usuário de integração na conta do cliente, com perfil de administrador.** Ele fica em Ploomes › Administração › Usuários de integração. A User-Key desse usuário vai na página de login da Ploomes, que o plugin abre no navegador (no Desktop, no painel Browser). Ela nunca vai na conversa.
- **Node.js: não precisa instalar.** O plugin procura um Node 20.19 ou 22.12 (ou mais novo) na máquina. Se não achar, baixa o Node oficial, confere o hash (sha256) do arquivo e usa essa cópia.

## Como começar

1. Abra o Claude Code ou o Codex numa pasta vazia, que vai guardar o que você construir.
2. Peça o que quer, por exemplo "uma tela com os negócios abertos do mês".
3. Na primeira vez, a página de login da Ploomes abre no navegador. Cole a User-Key e confirme. Para conectar antes de pedir algo, rode `/construtor-ploomes:conectar` (no Codex, escolha a skill `construtor-ploomes:conectar` em `/skills`).

Enquanto nenhuma conta estiver conectada, o Claude Code avisa disso ao abrir (o Codex, na primeira mensagem): na primeira conversa depois de instalar e, depois, nas conversas abertas numa pasta vazia ou numa pasta do Estúdio IA.

Comandos do plugin (no Codex, são as skills `construtor-ploomes:…`, em `/skills`):

- `/construtor-ploomes:conectar`: abre a página de login da Ploomes.
- `/construtor-ploomes:ajuda`: o que dá para pedir e os comandos.
- `/construtor-ploomes:artefatos`: as telas e os formulários de CPQ da conta.
- `/construtor-ploomes:status`: a conta conectada, a pasta e a tela ativa.
- `/construtor-ploomes:reportar-problema`: envia esta conversa e o registro do plugin ao time da Ploomes, para investigar um problema. Você confirma o envio na página do plugin Estúdio IA.

## Atualizações

O Claude Code atualiza o plugin pelo marketplace. A versão nova vale na sessão seguinte.

No Codex, rode `codex plugin marketplace upgrade construtor-ploomes` e abra uma conversa nova. Depois de cada atualização, aprove os hooks de novo.

Quando sai uma versão nova, o Estúdio IA avisa numa linha: logo que a encontra, mesmo no meio de um pedido, e depois a cada mensagem, até você abrir uma conversa nova, porque uma conversa aberta continua na versão com que começou. O aviso diz como atualizar no seu caso e traz o link do que mudou.

O plugin se chamava Construtor Ploomes. O nome técnico continua `construtor-ploomes`, e por isso os comandos são os mesmos e quem já instalou não precisa reinstalar.

## Sobre este repositório

Este repositório só recebe as versões publicadas do plugin. O código-fonte fica num repositório interno da Ploomes. Para dúvidas ou problemas, fale com a Ploomes.

## Licença

Uso restrito. Veja o arquivo [LICENSE](LICENSE).
