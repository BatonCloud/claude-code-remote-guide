# Claude Code e Codex remotamente: 5 jeitos de manter tudo rodando e acompanhar pelo celular

[English](README.md) · [日本語](README.ja.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · **Português (Brasil)** · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

Você começou uma tarefa longa no Claude Code (ou no Codex) e agora precisa sair da frente do computador. Este guia compara os cinco jeitos práticos de manter o agente trabalhando e acompanhar o andamento pelo celular ou por outro computador, com os comandos exatos de cada um.

Tudo aqui foi tirado da documentação linkada no fim de cada seção e conferido em dezembro de 2026. Os recursos mudam; se algo estiver desatualizado, abra uma issue.

> **Transparência:** este guia é mantido pelo [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=pt-br), que é a opção 5 abaixo. As opções 1 a 4 não têm nenhuma relação com a gente, e procuramos descrever todas as opções de forma equilibrada. Correções são bem-vindas.

## Visão geral

| | Continua rodando com o notebook fechado | Funciona com o Codex | Sua própria chave de API | O que você precisa |
|---|---|---|---|---|
| 1. Remote Control | Não (o computador precisa ficar ligado) | Não | Não | Plano pago do Claude |
| 2. Sessão na nuvem (Claude Code on the web) | Sim | Não | Não | Plano pago do Claude |
| 3. Seu próprio computador + SSH + tmux | Não (o computador precisa ficar ligado) | Sim | Sim | Redirecionamento de portas ou VPN para acessar de fora |
| 4. Uma VPS + SSH + tmux | Sim | Sim | Sim | Um servidor que você mesmo configura e mantém |
| 5. Um servidor de agentes hospedado (ex.: BatonCloud) | Sim | Sim | Sim | Um plano pago mensal |

**Escolha rápida:**
- Você tem um plano do Claude e o computador fica ligado → **1. Remote Control**.
- Você tem um plano do Claude e quer fechar o notebook → **2. Sessão na nuvem**.
- Você usa o Codex, uma chave de API ou outras ferramentas de terminal → **3**, **4** ou **5**, dependendo de o computador ficar ligado ou não e de você querer ou não manter um servidor por conta própria.

---

## 1. Remote Control (integrado ao Claude Code)

O Remote Control conecta o app do Claude no celular (iOS / Android) ou o [claude.ai/code](https://claude.ai/code) no navegador a uma sessão do Claude Code **rodando no seu próprio computador**.

Dá para iniciar de qualquer uma destas formas:

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

ou digitando `/remote-control` (alias `/rc`) dentro de uma sessão em andamento.

Bom saber:
- Disponível nos planos Pro, Max, Ultra, Team e Enterprise. **Chaves de API não são suportadas.** No Team e no Enterprise, um Owner da organização precisa ativar o recurso antes.
- O computador precisa ficar ligado e o processo `claude` precisa continuar rodando. Se o notebook entrar em suspensão ou a rede cair, o Claude Code se reconecta automaticamente quando a máquina voltar a ficar online.

Fonte: [documentação do Remote Control](https://code.claude.com/docs/en/remote-control)

## 2. Sessão na nuvem (Claude Code on the web)

Uma sessão na nuvem é uma sessão do Claude Code que roda em infraestrutura de nuvem (por padrão, gerenciada pela Anthropic). Ela continua rodando depois que você fecha o notebook, e você pode acompanhar ou dar instruções de qualquer dispositivo.

Onde abrir:
- Navegador: [claude.ai/code](https://claude.ai/code)
- Celular: a aba **Code** no app do Claude (iOS / Android)
- O app do Claude para desktop
- Terminal:

```bash
claude --cloud
```

Bom saber:
- Disponível nos planos Pro, Max, Ultra e Team, e para usuários do Enterprise cuja licença inclua o Claude Code.
- O ambiente é gerenciado pela Anthropic e serve apenas para o Claude Code.

Fontes: [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [Visão geral](https://code.claude.com/docs/en/overview)

## 3. Seu próprio computador + SSH + tmux

Rode o agente dentro do tmux no seu próprio computador, depois entre por SSH pelo celular (com qualquer app de SSH) e reconecte à sessão.

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

Bom saber:
- Funciona com qualquer ferramenta de terminal (Claude Code, Codex e outras) e com a sua própria chave de API.
- O computador precisa ficar ligado. Para acessá-lo de fora da rede de casa ou do escritório, você precisa de redirecionamento de portas ou de uma VPN, e a segurança do SSH fica por sua conta.
- Sem o tmux (ou uma ferramenta parecida), a sessão do agente termina quando a conexão SSH cai.

Fonte: [tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. Uma VPS + SSH + tmux

Igual à opção 3, mas em um servidor Linux alugado, então o seu computador pode ficar desligado.

Instale as ferramentas no servidor:

```bash
# Claude Code (native installer)
curl -fsSL https://claude.ai/install.sh | bash
claude --version
claude doctor

# Codex CLI
curl -fsSL https://chatgpt.com/codex/install.sh | sh
# or: npm install -g @openai/codex

# Codex with an API key
printenv OPENAI_API_KEY | codex login --with-api-key
```

Depois, use os comandos do tmux da opção 3.

Bom saber:
- Continua rodando com o notebook fechado; funciona com o Codex e com as suas próprias chaves de API.
- Você mesmo configura e mantém o servidor: atualizações do sistema operacional e de segurança, hardening do SSH, firewall, backups.

Fontes: [Configuração do Claude Code](https://code.claude.com/docs/en/setup), [Codex CLI](https://github.com/openai/codex), [Login no Codex com chave de API](https://developers.openai.com/codex/auth)

## 5. Um servidor de agentes hospedado (ex.: BatonCloud)

Um serviço hospedado entrega um servidor na nuvem já pronto para agentes de programação, então você pula a configuração do servidor da opção 4.

O que o [BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=pt-br) oferece, sem rodeios:
- Seu próprio servidor isolado (microVM) com o Claude Code pré-instalado; você pode instalar o Codex e outras ferramentas no mesmo servidor.
- Um terminal no navegador (a partir do plano Standard) que também funciona no navegador do celular; os apps chegam em breve.
- Você pode usar sua própria chave de API da Anthropic em qualquer plano.
- Servidores pagos continuam rodando depois que você fecha a página.
- Planos a partir de $14.9/mês (Lite: chat, arquivos e API, **sem terminal**). Para rodar o Claude Code no terminal, é preciso o Standard ($39/mês) ou superior.

É um serviço pago operado por terceiros, não pela Anthropic nem pela OpenAI.

---

## Cola de tmux

| Ação | Comando |
|---|---|
| Nova sessão com nome | `tmux new -s <name>` |
| Desanexar (deixar rodando) | `Ctrl+b`, depois `d` |
| Reanexar | `tmux attach -t <name>` |

## Perguntas frequentes

**Posso usar uma chave de API da Anthropic com o Remote Control ou com a sessão na nuvem?**
Não. Os dois exigem um plano pago do Claude. As opções 3 a 5 funcionam com a sua própria chave de API.

**Quais opções funcionam com o Codex?**
As opções 3, 4 e 5. O Codex CLI roda em qualquer terminal; as opções 1 e 2 são recursos do Claude Code.

**Dá para acompanhar a sessão na nuvem pelo navegador do celular?**
A documentação lista navegadores de desktop e o app do Claude para iOS e Android. No celular, use o app do Claude.

## Como contribuir

Achou algo desatualizado ou errado? Abra uma issue ou um pull request, de preferência com um link para a fonte original.

## Licença

Texto: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Claude e Claude Code são marcas comerciais da Anthropic; Codex é marca comercial da OpenAI. Este guia não tem relação com a Anthropic nem com a OpenAI.
