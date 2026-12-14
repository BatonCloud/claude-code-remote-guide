# Claude Code et Codex à distance : 5 façons de les laisser tourner et de suivre leur avancement depuis votre téléphone

[English](README.md) · [日本語](README.ja.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · **Français** · [Español](README.es.md) · [Italiano](README.it.md)

Vous avez lancé une longue tâche dans Claude Code (ou Codex), et vous devez maintenant quitter votre bureau. Ce guide compare les cinq solutions concrètes pour que l'agent continue à travailler et pour garder un œil dessus depuis votre téléphone ou un autre ordinateur, avec les commandes exactes pour chacune.

Tout ce qui figure ici provient de la documentation citée sous chaque section, vérifiée en décembre 2026. Les fonctionnalités évoluent : si quelque chose n'est plus à jour, merci d'ouvrir une issue.

> **Transparence :** ce guide est maintenu par [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=fr), qui correspond à l'option 5 ci-dessous. Nous n'avons rien à voir avec les options 1 à 4, et nous avons cherché à présenter chaque option de manière équilibrée. Les corrections sont les bienvenues.

## En un coup d'œil

| | Continue de tourner ordinateur portable fermé | Fonctionne avec Codex | Votre propre clé API | Ce qu'il vous faut |
|---|---|---|---|---|
| 1. Remote Control | Non (votre ordinateur doit rester allumé) | Non | Non | Une offre Claude payante |
| 2. Sessions cloud (Claude Code on the web) | Oui | Non | Non | Une offre Claude payante |
| 3. Votre propre ordinateur + SSH + tmux | Non (votre ordinateur doit rester allumé) | Oui | Oui | Une redirection de port ou un VPN pour y accéder depuis l'extérieur |
| 4. Un VPS + SSH + tmux | Oui | Oui | Oui | Un serveur que vous installez et maintenez vous-même |
| 5. Un serveur d'agents hébergé (par ex. BatonCloud) | Oui | Oui | Oui | Une offre payante mensuelle |

**Pour choisir vite :**
- Vous avez une offre Claude et votre ordinateur reste allumé → **1. Remote Control**.
- Vous avez une offre Claude et vous voulez fermer votre portable → **2. Sessions cloud**.
- Vous utilisez Codex, une clé API ou d'autres outils en ligne de commande → **3**, **4** ou **5**, selon que votre ordinateur reste allumé ou non, et que vous souhaitez ou non gérer un serveur vous-même.

---

## 1. Remote Control (intégré à Claude Code)

Remote Control relie l'application Claude de votre téléphone (iOS / Android), ou [claude.ai/code](https://claude.ai/code) dans un navigateur, à une session Claude Code **qui tourne sur votre propre ordinateur**.

Vous pouvez le lancer de l'une de ces manières :

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

ou en tapant `/remote-control` (alias `/rc`) dans une session déjà ouverte.

À savoir :
- Disponible avec les offres Pro, Max, Ultra, Team et Enterprise. **Les clés API ne sont pas prises en charge.** Avec Team et Enterprise, un Owner de l'organisation doit d'abord activer la fonctionnalité.
- Votre ordinateur doit rester allumé et le processus `claude` doit continuer de tourner. Si votre portable se met en veille ou si le réseau tombe, Claude Code se reconnecte automatiquement dès que la machine revient en ligne.

Source : [documentation de Remote Control](https://code.claude.com/docs/en/remote-control)

## 2. Sessions cloud (Claude Code on the web)

Une session cloud est une session Claude Code qui tourne sur une infrastructure cloud (gérée par défaut par Anthropic). Elle continue de tourner une fois votre portable fermé, et vous pouvez la suivre ou la piloter depuis n'importe quel appareil.

Où l'ouvrir :
- Navigateur : [claude.ai/code](https://claude.ai/code)
- Téléphone : l'onglet **Code** de l'application Claude (iOS / Android)
- L'application Claude pour ordinateur
- Terminal :

```bash
claude --cloud
```

À savoir :
- Disponible avec les offres Pro, Max, Ultra et Team, ainsi que pour les utilisateurs Enterprise dont le siège inclut Claude Code.
- L'environnement est géré par Anthropic et réservé à Claude Code.

Sources : [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [Présentation](https://code.claude.com/docs/en/overview)

## 3. Votre propre ordinateur + SSH + tmux

Lancez l'agent dans tmux sur votre propre ordinateur, puis connectez-vous en SSH depuis votre téléphone (avec n'importe quelle application SSH) et rattachez-vous à la session.

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

À savoir :
- Fonctionne avec n'importe quel outil en ligne de commande (Claude Code, Codex ou autres) et avec votre propre clé API.
- Votre ordinateur doit rester allumé. Pour y accéder depuis l'extérieur de votre réseau domestique ou professionnel, il vous faut une redirection de port ou un VPN, et la sécurisation de SSH est à votre charge.
- Sans tmux (ou un outil similaire), la session de l'agent s'arrête dès que la connexion SSH est coupée.

Source : [tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. Un VPS + SSH + tmux

Même principe que l'option 3, mais sur un serveur Linux loué : votre propre ordinateur peut donc rester éteint.

Installez les outils sur le serveur :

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

Utilisez ensuite les commandes tmux de l'option 3.

À savoir :
- Continue de tourner ordinateur portable fermé ; fonctionne avec Codex et vos propres clés API.
- L'installation et la maintenance du serveur sont à votre charge : mises à jour du système et de sécurité, durcissement de SSH, pare-feu, sauvegardes.

Sources : [Installation de Claude Code](https://code.claude.com/docs/en/setup), [Codex CLI](https://github.com/openai/codex), [Connexion à Codex avec une clé API](https://developers.openai.com/codex/auth)

## 5. Un serveur d'agents hébergé (par ex. BatonCloud)

Un service hébergé vous fournit un serveur cloud prêt à l'emploi pour les agents de code : vous n'avez pas à configurer de serveur comme dans l'option 4.

Ce que propose [BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=fr), sans enjoliver :
- Votre propre serveur isolé (microVM) avec Claude Code préinstallé ; vous pouvez installer Codex et d'autres outils sur ce même serveur.
- Un terminal dans le navigateur (à partir de l'offre Standard) qui fonctionne aussi dans le navigateur d'un téléphone ; les applications arrivent bientôt.
- Vous pouvez utiliser votre propre clé API Anthropic avec toutes les offres.
- Les serveurs payants continuent de tourner une fois la page fermée.
- Offres à partir de $14.9/mois (Lite : chat, fichiers et API, **sans terminal**). Pour exécuter Claude Code dans le terminal, il faut l'offre Standard ($39/mois) ou supérieure.

Il s'agit d'un service payant proposé par un tiers, et non par Anthropic ou OpenAI.

---

## Aide-mémoire tmux

| Action | Commande |
|---|---|
| Nouvelle session nommée | `tmux new -s <name>` |
| Se détacher (la session continue) | `Ctrl+b`, puis `d` |
| Se rattacher | `tmux attach -t <name>` |

## FAQ

**Puis-je utiliser une clé API Anthropic avec Remote Control ou les sessions cloud ?**
Non. Les deux nécessitent une offre Claude payante. Les options 3 à 5 fonctionnent avec votre propre clé API.

**Quelles options fonctionnent avec Codex ?**
Les options 3, 4 et 5. Codex CLI tourne dans n'importe quel terminal ; les options 1 et 2 sont des fonctionnalités de Claude Code.

**Puis-je suivre les sessions cloud depuis le navigateur de mon téléphone ?**
La documentation mentionne les navigateurs de bureau et l'application Claude pour iOS et Android. Sur téléphone, utilisez l'application Claude.

## Contribuer

Vous avez repéré une information obsolète ou une erreur ? Ouvrez une issue ou une pull request, idéalement avec un lien vers la source d'origine.

## Licence

Texte : [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Claude et Claude Code sont des marques d'Anthropic ; Codex est une marque d'OpenAI. Ce guide n'a aucun lien avec Anthropic ni avec OpenAI.
