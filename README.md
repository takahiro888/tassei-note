# Tassei Note

**昨日より、理想の自分へ。**

目標ごとに日次・週次・年次の振り返りを書きためる、個人向けの Web アプリです。メモアプリのような手軽さで、振り返りを習慣にすることを目指しています。

- 画面モック：<https://tassei-note-demo.vercel.app/dashboard>
- 状況：設計中（フェーズ1）

## 進め方

最初から作り込まず、後で切り出せる形にだけはしておき、必要になったら構成を変えます。

| フェーズ | 構成 | 内容 |
|---|---|---|
| 1 | Next.js から DB に直結 | 目標を決めて、毎日振り返りを書ける最小構成 |
| 2 | バックエンド API を切り出す | 機能を足した後、1ドメインずつ API に移す |
| 3（候補） | Web 以外の入口を足す | MCP サーバーなど |

フェーズの完了時に `phase-1`、`phase-2` のタグを付け、差分を追えるようにします。

## 技術（フェーズ1）

| 用途 | 技術 | 選んだ理由 |
|---|---|---|
| 画面と BFF | Next.js、TypeScript | 1つのアプリで、画面とサーバー側の処理を作れる |
| DB | PostgreSQL（本番は Neon、開発とテストは Docker） | 一意制約やトランザクションでデータを守れる。Neon は費用を抑えられ、他の PostgreSQL にも移しやすい |
| DB 操作 | Drizzle | 型を使って SQL に近い形で書ける |
| 認証 | Better Auth（Google ログイン） | サーバー側でログインを確認しやすい |
| 公開先 | Google Cloud Run | Docker で動くので、他の環境にも移しやすい。フェーズ2の API も同じ場所に置ける |
| CI | GitHub Actions | PR ごとにテストを回す |

## 設計書

1. [要件定義](docs/global_design/01_requirements.md)
2. [ユースケース](docs/global_design/02_use_cases.md)
3. [ユビキタス言語](docs/global_design/03_ubiquitous_language.md)
4. [UI設計](docs/global_design/04_ui_design.md)
5. [ドメイン設計](docs/global_design/05_domain_design.md)
6. [データベース設計](docs/global_design/06_database_design.md)
7. [API設計](docs/global_design/07_api_design.md)

バックエンドの移行計画（08）は、フェーズ2で追加します。

実装の決まりは[コーディングルール](docs/coding_rules.md)、残りの作業は[TODOリスト](docs/todo.md)にまとめています。
