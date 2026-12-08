---
title: "2026年のAIコーディング年間レポート（Wrapped）をプロンプト送信ゼロで100%オフライン生成し、Claude Code / Cursorのトークン消費を見直す実践ガイド"
emoji: "📊"
type: "tech"
topics: ["ai", "claudecode", "cursor", "llm"]
published: true
---

年末の振り返りシーズンになると、「今年1年で **Claude Code / Cursor / OpenClaw / Cherry Studio / Aider / Cline** にどれくらいトークンを使ったのか」「Prompt Cache のヒット率はどれくらいだったのか」「どの時間帯・どのモデルに一番頼っていたのか」を可視化したくなります。

しかし、開発者にとって一番の壁が**「ローカルのセッションログや作業履歴を外部Webサービスにアップロードするわけにはいかない」**というセキュリティ制約です。業務リポジトリのファイルパスや `.env` 周辺のログを外部サーバーへ送るリスクは避けたいところです。

そこで今回は、ローカルディスク上のログを **100%オフライン** で解析し、さらにトークン浪費や設定破損の根本原因までその場で修復できるネイティブ Rust デスクトップワークスペース **[AgentDo（AD9）](https://ad9.ai/en/?utm_source=zenn)** の活用法を紹介します。

![2026 Offline AI Coding Wrapped](https://ad9.ai/static/shots/og-wrapped-en.png)

## 1. プロンプト・コード送信ゼロで「2026 Offline AI Coding Wrapped」を生成

**[AgentDo AI Field Reports（`/wrapped`）](https://ad9.ai/en/wrapped?utm_source=zenn)** は、手元の macOS / Windows マシンの Rust バイナリ内でログ集計を完結させます：

- **トークン消費量 & USD換算コストの可視化**：ツール別・モデル別の実消費量を整理
- **Prompt Cache ヒット率の診断**：キャッシュミスがコストを押し上げている設定ボトルネックを特定
- **ピーク開発時間帯・利用傾向のシェアカード（PNG/PDF）出力**：振り返り記事やSNS・社内LTにそのまま貼れる形式で出力

## 2. レポートで見つけた「トークン浪費・設定破損」を1秒ロールバック付きで即修復

可視化して終わりではなく、AgentDo の右側 **AI-Native Context Deck**（macOS `⌘+.` / Windows `Ctrl+Shift+.`）と **9つの内蔵プロプリセット（[ad9.ai/en/magic](https://ad9.ai/en/magic?utm_source=zenn)）** を使えば、見つかったボトルネックをその場で安全に修正できます：

- **Claude Code / Codex CLI 50% トークン監査**：肥大化した `CLAUDE.md` や MCP スキーマ、キャッシュ効率を診断
- **5段階ライブ操作＋1秒 SHA-256 ロールバック**：設定ファイルを触る前に自動スナップショットを保存するため、壊れても1秒で元通り
- **3層日本語IME誤送信ガード（`isComposing` + Ref + `keyCode 229`）**：変換確定の Enter 誤爆ゼロ

![AgentDo AI-Native Context Deck（日本語ネイティブUI）](https://ad9.ai/static/shots/right-deck-ja.png)

## 3. 導入方法（ローカルコア・BYOK は永久無料 `$0`）

```bash
# macOS (Homebrew Tap)
brew tap ad9aio/tap
brew install --cask agentdo
```

```powershell
# Windows 10/11 (Scoop Bucket)
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```

- **2026 Offline AI Coding Wrapped**：https://ad9.ai/en/wrapped?utm_source=zenn
- **9つのプロ向けワンクリック診断プリセット**：https://ad9.ai/en/magic?utm_source=zenn
- **無料トラブル修復ガイド**：https://ad9.ai/en/guides?utm_source=zenn
- **SHA-256 検証済みインストーラー（GitHub Releases）**：https://github.com/ad9aio/AgentDo/releases/latest
