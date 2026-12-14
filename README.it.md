# Claude Code e Codex da remoto: 5 modi per tenerli attivi e controllarli dal telefono

[English](README.md) · [日本語](README.ja.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Español](README.es.md) · **Italiano**

Hai avviato un'attività lunga in Claude Code (o in Codex) e ora devi alzarti dalla scrivania. Questa guida mette a confronto i cinque modi concreti per far lavorare l'agente anche in tua assenza e controllarne l'avanzamento dal telefono o da un altro computer, con i comandi esatti per ciascuno.

Tutte le informazioni provengono dalla documentazione linkata sotto ogni sezione e sono state verificate a dicembre 2026. Le funzionalità cambiano: se qualcosa non è più aggiornato, apri una issue.

> **Trasparenza:** questa guida è curata da [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=it), che corrisponde all'opzione 5 qui sotto. Con le opzioni 1–4 non abbiamo nulla a che fare, e abbiamo cercato di descrivere ogni opzione in modo equilibrato. Le correzioni sono benvenute.

## In sintesi

| | Continua a funzionare a portatile chiuso | Funziona con Codex | La tua chiave API | Cosa ti serve |
|---|---|---|---|---|
| 1. Remote Control | No (il computer deve restare acceso) | No | No | Un piano Claude a pagamento |
| 2. Sessioni cloud (Claude Code on the web) | Sì | No | No | Un piano Claude a pagamento |
| 3. Il tuo computer + SSH + tmux | No (il computer deve restare acceso) | Sì | Sì | Port forwarding o una VPN per raggiungerlo dall'esterno |
| 4. Una VPS + SSH + tmux | Sì | Sì | Sì | Un server che configuri e gestisci tu |
| 5. Un server per agenti in hosting (ad es. BatonCloud) | Sì | Sì | Sì | Un piano mensile a pagamento |

**Scelta rapida:**
- Hai un piano Claude e il computer resta acceso → **1. Remote Control**.
- Hai un piano Claude e vuoi chiudere il portatile → **2. Sessioni cloud**.
- Usi Codex, una chiave API o altri strumenti da terminale → **3**, **4** o **5**, a seconda che il computer resti acceso e che tu voglia gestire un server in prima persona.

---

## 1. Remote Control (integrato in Claude Code)

Remote Control collega l'app Claude sul telefono (iOS / Android) o [claude.ai/code](https://claude.ai/code) nel browser a una sessione di Claude Code **in esecuzione sul tuo computer**.

Puoi avviarlo in uno di questi modi:

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

oppure digitando `/remote-control` (alias `/rc`) all'interno di una sessione già avviata.

Da sapere:
- Disponibile nei piani Pro, Max, Ultra, Team ed Enterprise. **Le chiavi API non sono supportate.** Nei piani Team ed Enterprise, prima un Owner dell'organizzazione deve attivare la funzione.
- Il computer deve restare acceso e il processo `claude` deve continuare a girare. Se il portatile va in sospensione o la rete cade, Claude Code si riconnette automaticamente quando la macchina torna online.

Fonte: [documentazione di Remote Control](https://code.claude.com/docs/en/remote-control)

## 2. Sessioni cloud (Claude Code on the web)

Una sessione cloud è una sessione di Claude Code che gira su un'infrastruttura cloud (gestita da Anthropic per impostazione predefinita). Continua a funzionare anche dopo che hai chiuso il portatile, e puoi controllarla o darle indicazioni da qualsiasi dispositivo.

Dove aprirla:
- Browser: [claude.ai/code](https://claude.ai/code)
- Telefono: la scheda **Code** nell'app Claude (iOS / Android)
- L'app desktop di Claude
- Terminale:

```bash
claude --cloud
```

Da sapere:
- Disponibile nei piani Pro, Max, Ultra e Team, e per gli utenti Enterprise la cui licenza include Claude Code.
- L'ambiente è gestito da Anthropic ed è riservato a Claude Code.

Fonti: [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [Panoramica](https://code.claude.com/docs/en/overview)

## 3. Il tuo computer + SSH + tmux

Esegui l'agente dentro tmux sul tuo computer, poi collegati via SSH dal telefono (con qualsiasi app SSH) e ricollegati alla sessione.

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

Da sapere:
- Funziona con qualsiasi strumento da terminale (Claude Code, Codex e altri) e con la tua chiave API.
- Il computer deve restare acceso. Per raggiungerlo da fuori dalla rete di casa o dell'ufficio ti servono il port forwarding o una VPN, e la sicurezza di SSH è sotto la tua responsabilità.
- Senza tmux (o uno strumento simile), la sessione dell'agente termina quando la connessione SSH cade.

Fonte: [tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. Una VPS + SSH + tmux

Come l'opzione 3, ma su un server Linux a noleggio, quindi il tuo computer può restare spento.

Installa gli strumenti sul server:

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

Poi usa i comandi tmux dell'opzione 3.

Da sapere:
- Continua a funzionare a portatile chiuso; funziona con Codex e con le tue chiavi API.
- La configurazione e la manutenzione del server sono a carico tuo: aggiornamenti del sistema operativo e di sicurezza, hardening di SSH, firewall, backup.

Fonti: [Installazione di Claude Code](https://code.claude.com/docs/en/setup), [Codex CLI](https://github.com/openai/codex), [Accesso a Codex con una chiave API](https://developers.openai.com/codex/auth)

## 5. Un server per agenti in hosting (ad es. BatonCloud)

Un servizio in hosting ti mette a disposizione un server cloud già pronto per gli agenti di coding, così salti la configurazione del server dell'opzione 4.

Cosa offre [BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=it), senza giri di parole:
- Un server tutto tuo e isolato (microVM) con Claude Code preinstallato; sullo stesso server puoi installare Codex e altri strumenti.
- Un terminale nel browser (dal piano Standard in su) che funziona anche nel browser del telefono; le app arriveranno a breve.
- Con qualsiasi piano puoi usare la tua chiave API Anthropic.
- I server a pagamento continuano a girare anche dopo che hai chiuso la pagina.
- Piani a partire da $14.9/mese (Lite: chat, file e API, **niente terminale**). Per eseguire Claude Code nel terminale serve Standard ($39/mese) o superiore.

È un servizio a pagamento gestito da terzi, non da Anthropic né da OpenAI.

---

## Promemoria tmux

| Azione | Comando |
|---|---|
| Nuova sessione con nome | `tmux new -s <name>` |
| Staccarsi (la sessione resta attiva) | `Ctrl+b`, poi `d` |
| Ricollegarsi | `tmux attach -t <name>` |

## FAQ

**Posso usare una chiave API Anthropic con Remote Control o con le sessioni cloud?**
No. Entrambi richiedono un piano Claude a pagamento. Le opzioni 3–5 funzionano con la tua chiave API.

**Quali opzioni funzionano con Codex?**
Le opzioni 3, 4 e 5. Codex CLI gira in qualsiasi terminale; le opzioni 1 e 2 sono funzionalità di Claude Code.

**Posso controllare le sessioni cloud dal browser del telefono?**
La documentazione indica i browser desktop e l'app Claude per iOS e Android. Sul telefono, usa l'app Claude.

## Contribuire

Hai trovato qualcosa di obsoleto o sbagliato? Apri una issue o una pull request, possibilmente con un link alla fonte originale.

## Licenza

Testo: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Claude e Claude Code sono marchi di Anthropic; Codex è un marchio di OpenAI. Questa guida non ha alcun legame con Anthropic né con OpenAI.
