# Claude Code & Codex aus der Ferne: 5 Wege, sie weiterlaufen zu lassen und vom Handy aus nachzusehen

[English](README.md) · [日本語](README.ja.md) · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · **Deutsch** · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

Du hast in Claude Code (oder Codex) eine lange Aufgabe gestartet und musst jetzt weg vom Schreibtisch. Dieser Guide vergleicht die fünf praktikablen Wege, den Agenten weiterarbeiten zu lassen und vom Handy oder einem anderen Rechner aus nach ihm zu sehen – jeweils mit den genauen Befehlen.

Alle Angaben stammen aus der Dokumentation, die unter dem jeweiligen Abschnitt verlinkt ist, Stand Dezember 2026. Funktionen ändern sich; falls etwas veraltet ist, eröffne bitte ein Issue.

> **Offenlegung:** Dieser Guide wird von [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=de) gepflegt – das ist Option 5 weiter unten. Mit den Optionen 1–4 haben wir nichts zu tun, und wir haben versucht, alle Optionen gleich ausgewogen zu beschreiben. Korrekturen sind willkommen.

## Auf einen Blick

| | Läuft bei zugeklapptem Laptop weiter | Funktioniert mit Codex | Eigener API-Schlüssel | Was du brauchst |
|---|---|---|---|---|
| 1. Remote Control | Nein (dein Rechner muss eingeschaltet bleiben) | Nein | Nein | Kostenpflichtiger Claude-Plan |
| 2. Cloud-Sessions (Claude Code on the web) | Ja | Nein | Nein | Kostenpflichtiger Claude-Plan |
| 3. Eigener Rechner + SSH + tmux | Nein (dein Rechner muss eingeschaltet bleiben) | Ja | Ja | Portweiterleitung oder VPN, um von außen darauf zuzugreifen |
| 4. Ein VPS + SSH + tmux | Ja | Ja | Ja | Ein Server, den du selbst einrichtest und wartest |
| 5. Ein gehosteter Agent-Server (z. B. BatonCloud) | Ja | Ja | Ja | Ein kostenpflichtiger Monatsplan |

**Schnell entschieden:**
- Du hast einen Claude-Plan und dein Rechner bleibt an → **1. Remote Control**.
- Du hast einen Claude-Plan und willst den Laptop zuklappen → **2. Cloud-Sessions**.
- Du nutzt Codex, einen API-Schlüssel oder andere Terminal-Tools → **3**, **4** oder **5**, je nachdem, ob dein Rechner an bleibt und ob du selbst einen Server betreiben willst.

---

## 1. Remote Control (in Claude Code eingebaut)

Remote Control verbindet die Claude-App auf deinem Handy (iOS / Android) oder [claude.ai/code](https://claude.ai/code) im Browser mit einer Claude-Code-Session, die **auf deinem eigenen Rechner läuft**.

Du startest es auf eine dieser Arten:

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

oder du gibst in einer laufenden Session `/remote-control` (Alias `/rc`) ein.

Gut zu wissen:
- Verfügbar in den Plänen Pro, Max, Ultra, Team und Enterprise. **API-Schlüssel werden nicht unterstützt.** Bei Team und Enterprise muss zuerst ein Owner der Organisation die Funktion aktivieren.
- Dein Rechner muss eingeschaltet bleiben und der `claude`-Prozess weiterlaufen. Geht dein Laptop in den Ruhezustand oder bricht das Netzwerk ab, verbindet sich Claude Code automatisch neu, sobald der Rechner wieder online ist.

Quelle: [Remote-Control-Doku](https://code.claude.com/docs/en/remote-control)

## 2. Cloud-Sessions (Claude Code on the web)

Eine Cloud-Session ist eine Claude-Code-Session, die auf Cloud-Infrastruktur läuft (standardmäßig von Anthropic verwaltet). Sie läuft weiter, wenn du den Laptop zuklappst, und du kannst von jedem Gerät aus nachsehen oder sie steuern.

Wo du sie öffnest:
- Browser: [claude.ai/code](https://claude.ai/code)
- Handy: der Tab **Code** in der Claude-App (iOS / Android)
- Die Claude-Desktop-App
- Terminal:

```bash
claude --cloud
```

Gut zu wissen:
- Verfügbar in Pro, Max, Ultra und Team sowie für Enterprise-Nutzer, deren Seat Claude Code umfasst.
- Die Umgebung wird von Anthropic verwaltet und ist ausschließlich für Claude Code gedacht.

Quellen: [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [Überblick](https://code.claude.com/docs/en/overview)

## 3. Eigener Rechner + SSH + tmux

Lass den Agenten auf deinem eigenen Rechner in tmux laufen, verbinde dich dann vom Handy per SSH (mit einer beliebigen SSH-App) und hänge dich wieder an die Session an.

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

Gut zu wissen:
- Funktioniert mit jedem Terminal-Tool (Claude Code, Codex und anderen) und mit deinem eigenen API-Schlüssel.
- Dein Rechner muss eingeschaltet bleiben. Um ihn von außerhalb deines Heim- oder Büronetzes zu erreichen, brauchst du Portweiterleitung oder ein VPN, und für die Absicherung von SSH bist du selbst verantwortlich.
- Ohne tmux (oder ein ähnliches Tool) endet die Agent-Session, sobald die SSH-Verbindung abbricht.

Quelle: [tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. Ein VPS + SSH + tmux

Wie Option 3, nur auf einem gemieteten Linux-Server – dein eigener Rechner kann also aus sein.

Installiere die Tools auf dem Server:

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

Danach nutzt du die tmux-Befehle aus Option 3.

Gut zu wissen:
- Läuft bei zugeklapptem Laptop weiter; funktioniert mit Codex und deinen eigenen API-Schlüsseln.
- Einrichtung und Wartung des Servers liegen bei dir: Betriebssystem- und Sicherheitsupdates, SSH-Härtung, Firewall, Backups.

Quellen: [Claude-Code-Setup](https://code.claude.com/docs/en/setup), [Codex CLI](https://github.com/openai/codex), [Codex-Anmeldung mit API-Schlüssel](https://developers.openai.com/codex/auth)

## 5. Ein gehosteter Agent-Server (z. B. BatonCloud)

Ein gehosteter Dienst stellt dir einen fertig eingerichteten Cloud-Server für Coding-Agenten bereit, sodass die Servereinrichtung aus Option 4 entfällt.

Was [BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=de) bietet, nüchtern zusammengefasst:
- Ein eigener, isolierter Server (microVM) mit vorinstalliertem Claude Code; Codex und andere Tools kannst du auf demselben Server installieren.
- Ein Browser-Terminal (ab dem Standard-Plan), das auch im Browser auf dem Handy funktioniert; Apps folgen in Kürze.
- In jedem Plan kannst du deinen eigenen Anthropic-API-Schlüssel verwenden.
- Kostenpflichtige Server laufen weiter, nachdem du die Seite geschlossen hast.
- Pläne ab $14.9/Monat (Lite: Chat, Dateien und API, **kein Terminal**). Um Claude Code im Terminal auszuführen, brauchst du Standard ($39/Monat) oder höher.

Es handelt sich um einen kostenpflichtigen Dienst eines Drittanbieters, nicht von Anthropic oder OpenAI.

---

## tmux-Spickzettel

| Aktion | Befehl |
|---|---|
| Neue benannte Session | `tmux new -s <name>` |
| Abkoppeln (läuft weiter) | `Ctrl+b`, dann `d` |
| Wieder anhängen | `tmux attach -t <name>` |

## FAQ

**Kann ich mit Remote Control oder Cloud-Sessions einen Anthropic-API-Schlüssel nutzen?**
Nein. Beide setzen einen kostenpflichtigen Claude-Plan voraus. Die Optionen 3–5 funktionieren mit deinem eigenen API-Schlüssel.

**Welche Optionen funktionieren mit Codex?**
Die Optionen 3, 4 und 5. Codex CLI läuft in jedem Terminal; die Optionen 1 und 2 sind Funktionen von Claude Code.

**Kann ich Cloud-Sessions im Browser auf dem Handy verfolgen?**
Die Dokumentation nennt Desktop-Browser und die Claude-App für iOS und Android. Nutze auf dem Handy die Claude-App.

## Mitmachen

Etwas ist veraltet oder falsch? Eröffne ein Issue oder einen Pull Request, am besten mit einem Link zur Originalquelle.

## Lizenz

Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Claude und Claude Code sind Marken von Anthropic; Codex ist eine Marke von OpenAI. Dieser Guide steht in keiner Verbindung zu Anthropic oder OpenAI.
