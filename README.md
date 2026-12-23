# Agentic Decision Record

Keep your project's decisions, and the reasons behind them, as plain Markdown in your repo. Coding agents write and read the records; you decide what to keep.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## About

プロジェクト内の決定事項とその理由を、エージェントが書き残す仕組みです。決定事項はMarkdownでリポジトリに記録し、ユーザーもコーディングエージェントも同じ記録を参照します。

決定記録には、[ADR（Architecture Decision Record）](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) のテンプレートである [MADR](https://adr.github.io/madr/) にならったステータスがあり、確定した決定事項のほか、議論中の論点やその結論が出るまでの取り決めも記録できます。記録の対象はアーキテクチャに限らず、プロジェクト内の決定事項全般です。

記録の本文はエージェントが書きますが、何を記録として残すかはユーザーが判断します。残しておくとよさそうな決定事項があれば、エージェントが作業完了時に提案します。エージェントはセッション開始時に索引を読み込み、関連する記録を確認したうえで作業を進めます。セッションが切り替わっても、別の作業者やハーネスに引き継いでも、同じ前提を保ったまま作業を再開できます。

記録はMarkdownなので、人が直接編集してもかまいません。見出し・`description`・ステータスを変えたときは、索引も合わせて直します。

### 記録しないもの

記録するのは、ほかに置き場がない決定事項とその理由、および結論の出ていない論点だけです。
次のものは残しません。

| 残さないもの | 置き場 |
|---|---|
| 個人の好み・作業の進め方 | ハーネスのメモリ |
| コードの意図・変更の経緯 | コード・Git |
| 担当者・期限・不具合対応などのタスクの情報 | 課題管理ツール |
| 作業の手順 | スクリプト・README・運用ドキュメント |
| 前提として知っておくべき内容 | `AGENTS.md` や README |
| 仕様書・設計書・計画書 | 各プロジェクトに合った方法 |

設計思想は [IDEA.md](IDEA.md) にまとめています。

## Repository Structure

| パス | 内容 |
|---|---|
| [IDEA.md](IDEA.md) | コンセプト・設計方針・構成・制約 |
| [skills/decision-record/](skills/decision-record/) | decision-record スキル本体 |
| [example/](example/) | 架空のカフェサイト「Sakura Cafe」への導入例 |

## Quick Start

プロジェクトに必要なのはスキルの導入だけです。

1. プロジェクトのルートで次のコマンドを実行し、decision-record スキルをインストールします。

   ```bash
   npx skills add mfxgu2i/agentic-decision-records
   ```

2. 作業の中で「この決定を残しておいて」と依頼します。decision-record スキルが決定記録を作成し、索引に追加します。最初の記録を残した後は、エージェントの提案を承認して残すこともできます。

最初の決定記録を残す際に、スキルが索引 `docs/decisions/index.md` を作成し、`AGENTS.md` の末尾に決定記録を参照するルールを追加します。

## Limitations

- 決定記録を参照するかどうかはエージェントの指示遵守に依存しており、強制する仕組みはありません
- 毎セッション索引を読み込むため、索引が200行程度に収まる規模のプロジェクトを想定しています

## License

[MIT](LICENSE)
