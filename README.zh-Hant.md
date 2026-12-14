# 遠端使用 Claude Code 與 Codex：讓它持續執行、用手機查看進度的 5 種方法

[English](README.md) · [日本語](README.ja.md) · **繁體中文** · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

你在 Claude Code（或 Codex）裡啟動了一個要跑很久的任務，現在卻得離開座位。本指南比較 5 種實用的做法，讓 AI 代理繼續工作，同時能從手機或另一台電腦查看進度，每一種都附上具體指令。

本文內容全部取自各節下方連結的文件，並於 2026 年 12 月確認過。功能可能會改變；如果發現內容過時，歡迎開 issue 告訴我們。

> **揭露聲明：** 本指南由 [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=zh-hant) 維護，也就是下方的方法 5。方法 1–4 與我們無關，我們也盡量持平地介紹每一種方法。歡迎指正。

## 一覽比較

| | 筆電闔上仍會繼續執行 | 支援 Codex | 使用自己的 API 金鑰 | 需要準備 |
|---|---|---|---|---|
| 1. Remote Control | 否（電腦必須保持開機） | 否 | 否 | Claude 付費方案 |
| 2. 雲端工作階段（Claude Code on the web） | 是 | 否 | 否 | Claude 付費方案 |
| 3. 自己的電腦 + SSH + tmux | 否（電腦必須保持開機） | 是 | 是 | 從外部連線所需的連接埠轉送或 VPN |
| 4. VPS + SSH + tmux | 是 | 是 | 是 | 一台自己架設、自己維護的伺服器 |
| 5. 託管式 AI 代理伺服器（例如 BatonCloud） | 是 | 是 | 是 | 按月計費的付費方案 |

**快速選擇：**
- 你有 Claude 方案，電腦也會一直開著 → **1. Remote Control**。
- 你有 Claude 方案，而且想闔上筆電 → **2. 雲端工作階段**。
- 你用 Codex、API 金鑰或其他終端機工具 → **3**、**4** 或 **5**，看你的電腦會不會一直開著，以及你想不想自己管伺服器。

---

## 1. Remote Control（Claude Code 內建）

Remote Control 可以把手機上的 Claude App（iOS / Android）或瀏覽器中的 [claude.ai/code](https://claude.ai/code)，連到**在你自己電腦上執行**的 Claude Code 工作階段。

啟動方式有以下幾種：

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

或者在執行中的工作階段裡輸入 `/remote-control`（別名 `/rc`）。

注意事項：
- Pro、Max、Ultra、Team 和 Enterprise 方案都能使用。**不支援 API 金鑰。** Team 和 Enterprise 方案需要先由組織的 Owner 開啟這項功能。
- 你的電腦必須保持開機，`claude` 程序也必須持續執行。如果筆電進入睡眠或網路中斷，等電腦重新上線後，Claude Code 會自動重新連線。

來源：[Remote Control 文件](https://code.claude.com/docs/en/remote-control)

## 2. 雲端工作階段（Claude Code on the web）

雲端工作階段是在雲端基礎設施上執行的 Claude Code 工作階段（預設由 Anthropic 管理）。闔上筆電後它仍會繼續執行，你可以從任何裝置查看進度或下達指示。

開啟的地方：
- 瀏覽器：[claude.ai/code](https://claude.ai/code)
- 手機：Claude App（iOS / Android）裡的 **Code** 分頁
- Claude 桌面版 App
- 終端機：

```bash
claude --cloud
```

注意事項：
- Pro、Max、Ultra 和 Team 方案可以使用；Enterprise 方案則限席位包含 Claude Code 的使用者。
- 執行環境由 Anthropic 管理，而且只能用於 Claude Code。

來源：[Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)、[概觀](https://code.claude.com/docs/en/overview)

## 3. 自己的電腦 + SSH + tmux

在自己的電腦上用 tmux 執行 AI 代理，再從手機用 SSH（任何 SSH App 都行）連進去，重新接回工作階段。

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

注意事項：
- 任何終端機工具（Claude Code、Codex 或其他工具）都適用，也能使用你自己的 API 金鑰。
- 你的電腦必須保持開機。要從家裡或辦公室以外的網路連進來，需要設定連接埠轉送或 VPN，SSH 的安全性也要由你自己負責。
- 如果沒有 tmux（或類似工具），SSH 連線一斷，AI 代理的工作階段就會跟著結束。

來源：[tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. VPS + SSH + tmux

和方法 3 相同，只是改在租用的 Linux 伺服器上執行，所以你自己的電腦可以關機。

在伺服器上安裝工具：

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

接著使用方法 3 的 tmux 指令即可。

注意事項：
- 筆電闔上也會繼續執行；支援 Codex，也能使用你自己的 API 金鑰。
- 伺服器要自己架設、自己維護：作業系統與安全性更新、SSH 強化、防火牆、備份。

來源：[Claude Code 安裝設定](https://code.claude.com/docs/en/setup)、[Codex CLI](https://github.com/openai/codex)、[用 API 金鑰登入 Codex](https://developers.openai.com/codex/auth)

## 5. 託管式 AI 代理伺服器（例如 BatonCloud）

託管服務會直接提供一台現成、專供程式開發 AI 代理使用的雲端伺服器，省去方法 4 的伺服器架設工作。

[BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=zh-hant) 提供的內容，直接說明如下：
- 一台屬於你、彼此隔離的伺服器（microVM），已預先安裝 Claude Code；同一台伺服器上也能安裝 Codex 和其他工具。
- 瀏覽器終端機（Standard 方案起），用手機瀏覽器也能使用；App 即將推出。
- 所有方案都可以使用你自己的 Anthropic API 金鑰。
- 付費伺服器在你關閉頁面後仍會繼續執行。
- 方案每月 $14.9 起（Lite：聊天、檔案和 API，**沒有終端機**）。要在終端機裡執行 Claude Code，需要 Standard（每月 $39）或更高的方案。

這是由第三方經營的付費服務，經營者並非 Anthropic 或 OpenAI。

---

## tmux 速查表

| 動作 | 指令 |
|---|---|
| 建立具名的新工作階段 | `tmux new -s <name>` |
| 分離（讓它繼續執行） | `Ctrl+b`，接著按 `d` |
| 重新接回 | `tmux attach -t <name>` |

## 常見問題

**Remote Control 或雲端工作階段可以用 Anthropic API 金鑰嗎？**
不行。兩者都需要 Claude 付費方案。方法 3–5 可以使用你自己的 API 金鑰。

**哪些方法支援 Codex？**
方法 3、4 和 5。Codex CLI 在任何終端機都能執行；方法 1 和 2 是 Claude Code 的功能。

**可以用手機瀏覽器查看雲端工作階段嗎？**
文件中列出的是桌面瀏覽器，以及 iOS 和 Android 版的 Claude App。在手機上請使用 Claude App。

## 參與貢獻

發現內容過時或有錯誤？歡迎開 issue 或送 pull request，最好附上原始來源的連結。

## 授權

文字內容：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。Claude 與 Claude Code 是 Anthropic 的商標；Codex 是 OpenAI 的商標。本指南與 Anthropic、OpenAI 均無關聯。
