---
title: "Windows/macOSでClaude Code・Cherry Studio・OpenClawの設定破損と日本語IME誤送信を根本解決する（Ctrl+Shift+. / 3層IMEガード / 1秒SHA-256ロールバック）"
emoji: "🦀"
type: "tech"
topics: ["ai", "claudecode", "rust", "ime"]
published: true
---

ローカル環境で **Claude Code / Codex CLI / Cherry Studio / OpenClaw / SillyTavern / Cursor / Aider / Cline / Ollama** といったAI開発ツールを併用していると、毎日のように次の「3つの見えない地雷」を踏みます。

1. **日本語IME変換中の Enter 誤送信 & `Ctrl+.` ショートカット衝突**
   - 変換確定の `Enter` で半端なプロンプトが飛んでAPIトークンを無駄にする
   - サイドパネル開閉に `Ctrl+.` を割り当てるアプリが多く、Windows日本語IMEの句読点・記号切替を丸ごと奪ってしまう
2. **汎用Webチャットの「古い学習データ」によるJSON/YAML/MCP設定破壊**
   - Cherry Studio や OpenClaw、Claude Code の設定スキーマは数週間単位で更新されるため、古いパラメータを提案されて上書きすると環境ごと壊れ、元の状態に戻せない
3. **肥大化したコンテキストとキャッシュミスによるトークン浪費**
   - 長期セッションや冗長な `CLAUDE.md`・MCPスキーマ定義が知らぬ間にトークンコストを40〜70%押し上げる

これらをまとめてローカル完結で解決するために設計されたネイティブ Rust デスクトップワークスペースが **[AgentDo（AD9）](https://ad9.ai/en/?utm_source=zenn)** です（Windows 10/11 & macOS Apple Silicon/Intel Universal2 対応、ローカルコア・BYOKは永久 `$0`）。

![AgentDo AI-Native Context Deck（日本語ネイティブUI）](https://ad9.ai/static/shots/right-deck-ja.png)

## 1. なぜ `Ctrl+.` ではなく `Ctrl+Shift+.` と「3層IMEガード」にしたのか

日本のエンジニアにとって、IMEの挙動は開発体験の死活問題です。AgentDo の最新リリースでは次の2点を標準搭載しています：

- **3層 CJK IME 誤送信ガード**：単一の `isComposing` だけではブラウザやOS環境によって取りこぼすケースがあるため、`isComposing` ＋ `Ref` 状態管理 ＋ `keyCode === 229` の3層で変換中送信を確実にブロックします。送信キーもワンクリックで `Enter` / `⌘·Ctrl+Enter` / `Shift+Enter` を切り替え可能です。
- **IME安全な Context Deck ショートカット**：macOS は `⌘+.`、Windows はあえて `Ctrl+.` を避け **`Ctrl+Shift+.`** を採用し、日本語IMEの句読点切替と衝突しない設計にしました。

## 2. 右側 AI-Native Context Deck の4つのライブパネル

チャット画面の隣に常駐する **Context Deck** には、ローカルAI環境の修復と検証に特化した4つのインスペクターが統合されています：

1. **OKF v0.3 バージョン・鮮度感知ナレッジカード**：ツールの実リリース差分（Cherry Studio v2系、OpenClaw、Claude Code、SillyTavern など）を踏まえた最新手順を並べて表示
2. **5段階ライブPC操作ログ＋1秒 SHA-256 ロールバック**：設定ファイルを1バイトでも編集する前に自動で SHA-256 スナップショットを取得。違和感があればボタン1つで1秒復元
3. **コード・CSVアーティファクトの即時ダウンロード**：差分パッチや監査レポートをその場でエクスポート
4. **96本のオフライン診断プレイブック**：ネットワーク不安定時でも手元で参照・実行可能

## 3. 2026 Offline AI Coding Wrapped（プロンプト送信ゼロの年間レポート）

年末の振り返り向けに、ローカルディスク上のログだけを **100%オフライン** で解析する **[2026 Offline AI Coding Wrapped](https://ad9.ai/en/wrapped?utm_source=zenn)** も内蔵しています。ソースコードや `.env`、プロンプトを一切クラウドに送信せず、トークン消費・Prompt Cache ヒット率・ツール別内訳・ピーク時間帯のシェアカード（PNG/PDF）を生成できます。

## 4. インストール方法（ローカルコア・BYOK 永久無料 `$0`）

ご自身の OpenAI / Anthropic / Gemini / DeepSeek API キー、またはローカル Ollama / LM Studio をそのまま接続できます（クレジットカード登録不要）。

```bash
# macOS (Homebrew Tap・Apple Silicon / Intel Universal2)
brew tap ad9aio/tap
brew install --cask agentdo
```

```powershell
# Windows 10/11 (Scoop Bucket・x64)
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```

- **公式サイト・最新リリース**：https://ad9.ai/en/?utm_source=zenn
- **9つのプロ向けワンクリック診断プリセット**：https://ad9.ai/en/magic?utm_source=zenn
- **2026 Offline AI Coding Wrapped**：https://ad9.ai/en/wrapped?utm_source=zenn
- **無料トラブル修復ガイド一覧**：https://ad9.ai/en/guides?utm_source=zenn
- **GitHub Releases（SHA-256SUMS 公開）**：https://github.com/ad9aio/AgentDo/releases/latest
