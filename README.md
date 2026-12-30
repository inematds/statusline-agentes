# Statusline Agentes

[![Statusline Agentes](guia/assets/banner.jpg)](https://inematds.github.io/statusline-agentes/guia/)

**PT** · [EN](README.en.md) · [ES](README.es.md) · [Guia](https://inematds.github.io/statusline-agentes/guia/)

## O que é

Veja o contexto e os limites do Codex e do Claude Code enquanto eles trabalham. Ao fechar uma tarefa, saiba o que foi feito, o que vem a seguir, o que depende da sua resposta e se pode fechar o terminal. Toda pergunta diz também se o trabalho para ou continua enquanto você não responde.

Cada barra usa os campos nativos do seu agente. O aviso do Codex lê o mesmo arquivo que o Claude usa pelo `hook-longrun`. Se o Claude já tiver uma barra configurada, o kit mantém a sua.

## Comece pela sua IA

> Leia o Statusline Agentes, explique o que a barra mostra e veja se posso usar a mesma regra de fechamento no Claude e no Codex. Antes de modificar arquivos, me diga o que pretende alterar e espere minha autorização. Comece por um perfil de teste.

---

## Roadmap

1. Veja o projeto, modelo, esforço, contexto e limites nas barras do Codex e do Claude Code.
2. Leia o fechamento para identificar a próxima ação e sua participação.
3. Edite a regra compartilhada e confira o formato em uma sessão nova de cada agente.

O [playbook](PLAYBOOK.md) mostra como instalar, testar e recuperar a configuração. O kit fica neste repositório.

## Quanto custa

O guia e o kit são gratuitos. Você precisa já ter acesso ao Codex ou ao Claude Code: confira o preço no site oficial. As barras não gastam IA. O aviso final e o resumo da sessão usam um pouco do limite do seu plano. O kit não cobra por uso.

- **🧠 IA:** Lê a regra de fechamento, escreve o aviso no fim da tarefa e resume a sessão quando você pede. Isso gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** O instalador, as barras, os testes e o gravador do resumo rodam no seu computador, sem gastar IA.
- **🔌 Serviço externo:** Nenhuma API de IA. Se o projeto está no GitHub, o gravador do resumo pode consultar lá se ele é público ou privado. O kit não cobra por isso.

## O que vem no kit

Este kit serve para você ver o contexto e os limites do Codex e do Claude Code no terminal e saber, no fim da tarefa, o que vem a seguir e se pode fechar. Para isso, você recebe:

**As peças principais**

- **[Instalador](instalar.py)**: configura as barras, o aviso e a passagem de sessão, e guarda cópia das configurações que altera.
- **[Barra do Claude Code](barra_claude.py)**: mostra projeto, ramo do Git, modelo, contexto livre e uso dos limites de 5 horas e da semana.
- **[Barra do Codex](instalar.py)**: liga no rodapé do Codex os campos de projeto, ramo, modelo, contexto e limites, se você ainda não escolheu os seus.
- **[Aviso de fechamento no Codex](avisos_terminal.py)**: entrega ao Codex, ao abrir a sessão no terminal, a sua regra de aviso final. O texto da regra vem de outro projeto.
- **[Passagem de sessão](skills/session-handoff/SKILL.md)**: orienta a IA a resumir decisões, pendências e próxima ação, para uma sessão nova continuar o trabalho.

**O que vem junto**

- **[Gravador do resumo](skills/session-handoff/scripts/handoff-grava.py)**: salva cada resumo com data, mantém a lista de trabalhos abertos e confere se o projeto mudou desde então.
- **[Manual passo a passo](PLAYBOOK.md)**: ensina a preparar a regra, testar em pasta temporária, instalar no seu perfil e desfazer a mudança.
- **[Testes automáticos](tests/test_instalacao.py)**: confere, em perfis temporários, a instalação, as barras, o aviso e se o que você já tinha foi mantido.

## Instalação técnica

Use Linux, Python 3.11 ou posterior, o Codex CLI e, para a segunda barra, o Claude Code. Escolha o mesmo arquivo de regra que o Claude já usa, ou siga o [playbook](PLAYBOOK.md) para preparar a regra compartilhada. Na raiz deste kit, substitua o caminho pelo seu.

```bash
python3 instalar.py --regra /caminho/para/avisos-terminal.md
python3 -m unittest discover -s tests -v
```

Se o Codex solicitar, revise o hook pelo comando `/hooks`. O instalador mantém os campos da barra do Codex e o `statusLine` do Claude que já estiverem definidos. Use `--sem-claude` para configurar só o Codex.

O kit também traz a skill `session-handoff` em `skills/`. O instalador a liga em `~/.claude/skills` e em `~/.agents/skills` (`--skills-codex` muda a pasta do Codex). Se já houver uma skill com esse nome, ela é mantida. Use `--sem-skill` para não instalá-la.

## O processo, do início ao fim

1. 🧠 Tenha Python 3.11+, Codex CLI e a regra do repositório `execucao-longa`. Escolha um arquivo comum se já tiver uma instalação do Claude que carregue a regra por outro caminho.
2. 🧠 Na raiz deste projeto, rode `python3 instalar.py --regra /caminho/para/avisos-terminal.md`. Passe `--codex-home` com a pasta do perfil do Codex. O padrão é `~/.codex`. Passe `--claude-home` com a pasta do Claude. O padrão é `CLAUDE_CONFIG_DIR` ou `~/.claude`.
3. ⚙️ No Codex, o instalador define a barra caso o perfil ainda use os padrões e registra um hook `SessionStart`. No Claude, grava `statusLine` no `settings.json` quando ainda não há barra. Os links criados apontam para o código aqui e para a regra compartilhada.
4. 🧠 Em uma instalação nova, use `/hooks` no Codex para revisar e confiar no novo hook. Na próxima sessão interativa de cada agente, confirme a barra e o bloco de fechamento.
5. 🤖 Rode `python3 -m unittest discover -s tests -v` para testar o kit com um perfil temporário.
6. 🧠 Com a skill `session-handoff`, peça "handoff" antes de limpar a sessão. Ela grava o resumo em `handoffs/history/` e o índice em `handoffs/latest.md`, e uma sessão nova do Claude ou do Codex continua dali.

A barra se atualiza na interface. Os avisos ficam no histórico da sessão. Um trabalho longo pode usar o `CONTINUAR.md` da sua própria pasta para guardar estado de retomada.

O aviso de sessão parada fica fora deste kit. Depois de uma hora sem uso, o cache vence e ele lembra que o handoff já está salvo para você retomar com `/clear` e `/prime`. Esse aviso vem do `hook-longrun`, do projeto [execucao-longa](https://github.com/inematds/execucao-longa#sess%C3%A3o-parada-h%C3%A1-xh-o-cache-venceu--n%C3%A3o-%C3%A9-erro), e por enquanto só funciona no Claude Code. Instale-o por lá.
