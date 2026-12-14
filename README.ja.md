# Claude Code と Codex をリモートで使う：作業を止めずにスマホから確認する 5 つの方法

[English](README.md) · **日本語** · [繁體中文](README.zh-Hant.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

Claude Code（または Codex）で時間のかかるタスクを始めたけれど、もう席を離れなければならない。このガイドでは、エージェントを動かし続けたまま、スマホや別の PC から様子を確認するための実用的な方法を 5 つ比較し、それぞれの具体的なコマンドを紹介します。

内容はすべて、各セクションの下にリンクしたドキュメントをもとにしており、2026 年 12 月に確認したものです。機能は変わることがあるので、情報が古くなっていたら issue を立ててください。

> **開示：** このガイドは [BatonCloud](https://batoncloud.org/?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=ja) が管理しています。BatonCloud は下記の方法 5 にあたります。方法 1〜4 に私たちは関わっておらず、どの方法も公平に説明するよう心がけました。誤りのご指摘を歓迎します。

## 比較表

| | ノート PC を閉じても動き続ける | Codex を使える | 自分の API キーを使える | 必要なもの |
|---|---|---|---|---|
| 1. Remote Control | 不可（PC を起動したままにする必要あり） | 不可 | 不可 | Claude の有料プラン |
| 2. クラウドセッション（Claude Code on the web） | 可 | 不可 | 不可 | Claude の有料プラン |
| 3. 自分の PC + SSH + tmux | 不可（PC を起動したままにする必要あり） | 可 | 可 | 外部から接続するためのポートフォワーディングまたは VPN |
| 4. VPS + SSH + tmux | 可 | 可 | 可 | 自分で構築・管理するサーバー |
| 5. ホスティング型のエージェントサーバー（例：BatonCloud） | 可 | 可 | 可 | 月額の有料プラン |

**選び方の目安：**
- Claude のプランがあり、PC を起動したままにできる → **1. Remote Control**
- Claude のプランがあり、ノート PC を閉じたい → **2. クラウドセッション**
- Codex や API キー、その他のターミナルツールを使う → **3**、**4**、**5** のいずれか。PC を起動したままにできるか、サーバーを自分で運用したいかで選びます。

---

## 1. Remote Control（Claude Code に内蔵）

Remote Control は、スマホの Claude アプリ（iOS / Android）やブラウザで開いた [claude.ai/code](https://claude.ai/code) を、**自分の PC で動いている** Claude Code セッションにつなぐ機能です。

起動方法は次のいずれかです。

```bash
claude remote-control      # alias: claude rc (server mode)
claude --remote-control    # alias: --rc
```

または、実行中のセッションで `/remote-control`（エイリアス `/rc`）と入力します。

押さえておきたいポイント：
- Pro、Max、Ultra、Team、Enterprise の各プランで使えます。**API キーには対応していません。** Team と Enterprise では、事前に組織の Owner が有効化する必要があります。
- PC は起動したまま、`claude` プロセスも動かし続ける必要があります。ノート PC がスリープしたりネットワークが切れたりしても、マシンがオンラインに戻れば Claude Code が自動的に再接続します。

出典：[Remote Control のドキュメント](https://code.claude.com/docs/en/remote-control)

## 2. クラウドセッション（Claude Code on the web）

クラウドセッションは、クラウドインフラ（デフォルトでは Anthropic が管理）上で動く Claude Code セッションです。ノート PC を閉じても動き続け、どのデバイスからでも進み具合を確認したり、指示を出したりできます。

開ける場所：
- ブラウザ：[claude.ai/code](https://claude.ai/code)
- スマホ：Claude アプリ（iOS / Android）の **Code** タブ
- Claude デスクトップアプリ
- ターミナル：

```bash
claude --cloud
```

押さえておきたいポイント：
- Pro、Max、Ultra、Team で使えます。Enterprise では、シートに Claude Code が含まれているユーザーが使えます。
- 環境は Anthropic が管理しており、Claude Code 専用です。

出典：[Claude Code on the web](https://code.claude.com/docs/en/claude-code-on-the-web)、[概要](https://code.claude.com/docs/en/overview)

## 3. 自分の PC + SSH + tmux

自分の PC で tmux を立ち上げてその中でエージェントを動かし、スマホから SSH（SSH アプリなら何でも可）で入って再アタッチします。

```bash
tmux new -s agent      # start a named session
claude                 # or: codex
# detach: press Ctrl+b, then d — the agent keeps running
tmux attach -t agent   # reattach later, e.g. over SSH from your phone
```

押さえておきたいポイント：
- どんなターミナルツール（Claude Code、Codex など）でも使え、自分の API キーも使えます。
- PC は起動したままにしておく必要があります。自宅やオフィスのネットワークの外から接続するにはポートフォワーディングか VPN が必要で、SSH のセキュリティ対策も自分で行うことになります。
- tmux（または同様のツール）を使わない場合、SSH 接続が切れるとエージェントのセッションも終了します。

出典：[tmux Getting Started](https://github.com/tmux/tmux/wiki/Getting-Started)

## 4. VPS + SSH + tmux

方法 3 と同じですが、レンタルした Linux サーバー上で動かすので、自分の PC は電源を切っておけます。

サーバーにツールをインストールします。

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

あとは方法 3 の tmux コマンドを使います。

押さえておきたいポイント：
- ノート PC を閉じても動き続け、Codex も自分の API キーも使えます。
- サーバーの構築と保守は自分で行います（OS とセキュリティのアップデート、SSH の堅牢化、ファイアウォール、バックアップ）。

出典：[Claude Code のセットアップ](https://code.claude.com/docs/en/setup)、[Codex CLI](https://github.com/openai/codex)、[API キーで Codex にサインインする](https://developers.openai.com/codex/auth)

## 5. ホスティング型のエージェントサーバー（例：BatonCloud）

ホスティング型のサービスを使うと、コーディングエージェント用のクラウドサーバーがすぐ使える状態で用意されるので、方法 4 のサーバー構築を省けます。

[BatonCloud](https://batoncloud.org/remote-ai-coding?utm_source=github&utm_medium=referral&utm_campaign=remote-guide&utm_content=ja) で使えるもの（ありのままに書きます）：
- Claude Code がプリインストールされた、自分専用の分離されたサーバー（microVM）。同じサーバーに Codex などのツールもインストールできます。
- スマホのブラウザでも使えるブラウザターミナル（Standard プラン以上）。アプリは近日公開予定です。
- どのプランでも、自分の Anthropic API キーを使えます。
- 有料サーバーは、ページを閉じたあとも動き続けます。
- プランは $14.9/月から（Lite：チャット、ファイル、API。**ターミナルなし**）。ターミナルで Claude Code を動かすには Standard（$39/月）以上が必要です。

Anthropic や OpenAI ではなく、第三者が運営する有料サービスです。

---

## tmux チートシート

| 操作 | コマンド |
|---|---|
| 名前を付けてセッションを新規作成 | `tmux new -s <name>` |
| デタッチ（動かしたまま抜ける） | `Ctrl+b` を押してから `d` |
| 再アタッチ | `tmux attach -t <name>` |

## FAQ

**Remote Control やクラウドセッションで Anthropic API キーは使えますか？**
いいえ。どちらも Claude の有料プランが必要です。方法 3〜5 なら自分の API キーで使えます。

**Codex を使えるのはどの方法ですか？**
方法 3、4、5 です。Codex CLI はどのターミナルでも動きます。方法 1 と 2 は Claude Code の機能です。

**スマホのブラウザからクラウドセッションを確認できますか？**
ドキュメントに記載されているのは、デスクトップのブラウザと iOS / Android 版の Claude アプリです。スマホでは Claude アプリを使ってください。

## コントリビュート

古くなった情報や誤りを見つけたら、issue か pull request を送ってください。出典へのリンクを添えていただけると助かります。

## ライセンス

本文：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。Claude と Claude Code は Anthropic の商標で、Codex は OpenAI の商標です。このガイドは Anthropic、OpenAI のいずれとも関係ありません。
