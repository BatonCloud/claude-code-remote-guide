# Claude Code와 Codex를 원격으로: 계속 실행해 두고 휴대폰으로 확인하는 5가지 방법

[English](README.md) · [日本語](README.ja.md) · [繁體中文](README.zh-Hant.md) · **한국어** · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

Claude Code(또는 Codex)에서 오래 걸리는 작업을 시작했는데, 이제 자리를 비워야 합니다. 이 가이드에서는 에이전트를 계속 실행해 두면서 휴대폰이나 다른 컴퓨터로 진행 상황을 확인하는 실용적인 방법 5가지를 비교하고, 방법별 명령어를 그대로 정리했습니다.

여기 나온 내용은 모두 각 섹션 아래에 링크한 문서를 바탕으로 하며, 2026년 12월에 확인했습니다. 기능은 바뀔 수 있으니, 오래된 내용이 있다면 issue를 열어 주세요.

> **고지:** 이 가이드는 [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=ko)가 관리하며, BatonCloud는 아래의 방법 5에 해당합니다. 방법 1~4는 저희와 관련이 없고, 모든 방법을 공정하게 설명하려고 노력했습니다. 잘못된 부분은 언제든 알려 주세요.

## 한눈에 비교

| | 노트북을 덮어도 계속 실행 | Codex 지원 | 본인 API 키 사용 | 필요한 것 |
|---|---|---|---|---|
| 1. Remote Control | 아니요(컴퓨터를 켜 둬야 함) | 아니요 | 아니요 | Claude 유료 요금제 |
| 2. 클라우드 세션(Claude Code on the web) | 예 | 아니요 | 아니요 | Claude 유료 요금제 |
| 3. 내 컴퓨터 + SSH + tmux | 아니요(컴퓨터를 켜 둬야 함) | 예 | 예 | 외부에서 접속하기 위한 포트 포워딩 또는 VPN |
| 4. VPS + SSH + tmux | 예 | 예 | 예 | 직접 구축하고 관리하는 서버 |
| 5. 호스팅형 에이전트 서버(예: BatonCloud) | 예 | 예 | 예 | 월 단위 유료 요금제 |

**빠르게 고르기:**
- Claude 요금제가 있고 컴퓨터를 계속 켜 둘 수 있다 → **1. Remote Control**
- Claude 요금제가 있고 노트북을 덮고 싶다 → **2. 클라우드 세션**
- Codex, API 키, 또는 다른 터미널 도구를 쓴다 → **3**, **4**, **5** 중에서 선택. 컴퓨터를 계속 켜 둘 수 있는지, 서버를 직접 운영할 생각이 있는지에 따라 고르면 됩니다.

---

## 1. Remote Control(Claude Code 기본 제공)

Remote Control은 휴대폰의 Claude 앱(iOS / Android)이나 브라우저의 [claude.ai/code](https://claude.ai/code)를 **내 컴퓨터에서 실행 중인** Claude Code 세션에 연결합니다.

다음 중 한 가지 방법으로 시작합니다.

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

또는 실행 중인 세션에서 `/remote-control`(별칭 `/rc`)을 입력합니다.

알아 둘 점:
- Pro, Max, Ultra, Team, Enterprise 요금제에서 사용할 수 있습니다. **API 키는 지원하지 않습니다.** Team과 Enterprise에서는 먼저 조직의 Owner가 기능을 켜야 합니다.
- 컴퓨터가 켜져 있어야 하고 `claude` 프로세스도 계속 실행 중이어야 합니다. 노트북이 절전 모드로 들어가거나 네트워크가 끊겨도, 컴퓨터가 다시 온라인 상태가 되면 Claude Code가 자동으로 다시 연결됩니다.

출처: [Remote Control 문서](https://code.claude.com/docs/en/remote-control)

## 2. 클라우드 세션(Claude Code on the web)

클라우드 세션은 클라우드 인프라(기본값은 Anthropic이 관리)에서 실행되는 Claude Code 세션입니다. 노트북을 덮어도 계속 실행되며, 어떤 기기에서든 진행 상황을 확인하거나 방향을 지시할 수 있습니다.

여는 곳:
- 브라우저: [claude.ai/code](https://claude.ai/code)
- 휴대폰: Claude 앱(iOS / Android)의 **Code** 탭
- Claude 데스크톱 앱
- 터미널:

```bash
claude --cloud
```

알아 둘 점:
- Pro, Max, Ultra, Team 요금제에서 사용할 수 있으며, Enterprise에서는 시트에 Claude Code가 포함된 사용자가 사용할 수 있습니다.
- 실행 환경은 Anthropic이 관리하며, Claude Code 전용입니다.

출처: [Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web), [개요](https://code.claude.com/docs/en/overview)

## 3. 내 컴퓨터 + SSH + tmux

내 컴퓨터의 tmux 안에서 에이전트를 실행한 뒤, 휴대폰에서 SSH(어떤 SSH 앱이든 상관없음)로 접속해 다시 붙습니다(reattach).

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

알아 둘 점:
- 어떤 터미널 도구(Claude Code, Codex 등)와도 쓸 수 있고, 본인 API 키도 사용할 수 있습니다.
- 컴퓨터를 켜 둬야 합니다. 집이나 사무실 네트워크 밖에서 접속하려면 포트 포워딩이나 VPN이 필요하며, SSH 보안도 직접 챙겨야 합니다.
- tmux(또는 비슷한 도구)가 없으면 SSH 연결이 끊기는 순간 에이전트 세션도 종료됩니다.

출처: [tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. VPS + SSH + tmux

방법 3과 같지만 임대한 Linux 서버에서 실행하므로, 내 컴퓨터는 꺼 둬도 됩니다.

서버에 도구를 설치합니다.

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

그다음 방법 3의 tmux 명령어를 사용하면 됩니다.

알아 둘 점:
- 노트북을 덮어도 계속 실행되고, Codex와 본인 API 키도 사용할 수 있습니다.
- 서버 구축과 유지 관리는 직접 해야 합니다: OS 및 보안 업데이트, SSH 보안 강화, 방화벽, 백업.

출처: [Claude Code 설치](https://code.claude.com/docs/en/setup), [Codex CLI](https://github.com/openai/codex), [API 키로 Codex에 로그인하기](https://developers.openai.com/codex/auth)

## 5. 호스팅형 에이전트 서버(예: BatonCloud)

호스팅 서비스를 쓰면 코딩 에이전트용 클라우드 서버가 바로 쓸 수 있는 상태로 제공되므로, 방법 4의 서버 구축 과정을 건너뛸 수 있습니다.

[BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=ko)가 제공하는 것을 있는 그대로 적으면 다음과 같습니다.
- Claude Code가 미리 설치된, 나만 쓰는 격리된 서버(microVM). 같은 서버에 Codex와 다른 도구도 설치할 수 있습니다.
- 휴대폰 브라우저에서도 쓸 수 있는 브라우저 터미널(Standard 요금제부터). 앱은 곧 출시될 예정입니다.
- 모든 요금제에서 본인의 Anthropic API 키를 사용할 수 있습니다.
- 유료 서버는 페이지를 닫은 뒤에도 계속 실행됩니다.
- 요금제는 월 $14.9부터입니다(Lite: 채팅, 파일, API, **터미널 없음**). 터미널에서 Claude Code를 실행하려면 Standard(월 $39) 이상이 필요합니다.

Anthropic이나 OpenAI가 아닌 제3자가 운영하는 유료 서비스입니다.

---

## tmux 치트 시트

| 작업 | 명령어 |
|---|---|
| 이름을 붙여 새 세션 만들기 | `tmux new -s <name>` |
| 분리(실행 중인 상태로 두기) | `Ctrl+b`를 누른 뒤 `d` |
| 다시 붙기 | `tmux attach -t <name>` |

## 자주 묻는 질문

**Remote Control이나 클라우드 세션에서 Anthropic API 키를 쓸 수 있나요?**
아니요. 둘 다 Claude 유료 요금제가 필요합니다. 방법 3~5는 본인 API 키로 사용할 수 있습니다.

**Codex를 쓸 수 있는 방법은 무엇인가요?**
방법 3, 4, 5입니다. Codex CLI는 어떤 터미널에서도 실행되며, 방법 1과 2는 Claude Code의 기능입니다.

**휴대폰 브라우저로 클라우드 세션을 확인할 수 있나요?**
문서에 나와 있는 것은 데스크톱 브라우저와 iOS·Android용 Claude 앱입니다. 휴대폰에서는 Claude 앱을 사용하세요.

## 기여하기

오래되었거나 잘못된 내용을 발견하셨나요? issue나 pull request를 열어 주세요. 가능하면 근거가 되는 출처 링크도 함께 남겨 주세요.

## 라이선스

본문: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Claude와 Claude Code는 Anthropic의 상표이며, Codex는 OpenAI의 상표입니다. 이 가이드는 Anthropic, OpenAI와 관련이 없습니다.
