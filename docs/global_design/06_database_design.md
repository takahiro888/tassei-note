# データベース設計

PostgreSQL を使う。

認証ライブラリ（Better Auth）が使うテーブルは、ここでは列を省く。標準の名前に `account` があり、このアプリの `accounts` と紛らわしいため、`auth_users` のように `auth_` を付ける。

## ER図

```mermaid
erDiagram
  accounts ||--|| visions : has
  visions ||--o{ vision_themes : has
  accounts ||--o{ genres : owns
  genres ||--o{ goals : groups
  goals ||--o{ reflections : has
  accounts ||--o{ templates : owns
```

## テーブル

どのテーブルも `id`（uuid）、`created_at`、`updated_at`（timestamptz）を持つ。

### accounts

| 列 | 型 | 制約 |
|---|---|---|
| auth_user_id | text | 必須、一意、`auth_users` への FK |
| name | text | 必須 |
| plan | text | 必須、`free` / `premium`、初期値 `free` |

メールアドレスは認証側のテーブルだけに持つ【案】。

### visions

| 列 | 型 | 制約 |
|---|---|---|
| account_id | uuid | 必須、一意、FK |
| headline | text | 必須、初期値は空 |

### vision_themes

| 列 | 型 | 制約 |
|---|---|---|
| account_id | uuid | 必須、FK |
| vision_id | uuid | 必須、FK |
| body | text | 必須、初期値は空 |
| sort_order | integer | 必須 |

### genres

| 列 | 型 | 制約 |
|---|---|---|
| account_id | uuid | 必須、FK |
| name | text | 必須 |
| color | text | 必須 |
| sort_order | integer | 必須 |

### goals

| 列 | 型 | 制約 |
|---|---|---|
| account_id | uuid | 必須、FK |
| genre_id | uuid | 必須、FK |
| title | text | 必須 |
| description | text | 必須、初期値は空 |
| status | text | 必須、4つの状態のどれか |
| due_date | date | 任意 |
| archived_at | timestamptz | 任意。値があればアーカイブ済み |

### reflections

| 列 | 型 | 制約 |
|---|---|---|
| account_id | uuid | 必須、FK |
| goal_id | uuid | 必須、FK |
| type | text | 必須、`daily` / `weekly` / `yearly` |
| period_start | date | 必須 |
| body | text | 必須。Markdown で保存する |
| has_content | boolean | 必須。「書いた」と数えるか。本文と一緒に更新する |
| version | integer | 必須、初期値1。保存のたびに1増やす |

### templates

| 列 | 型 | 制約 |
|---|---|---|
| account_id | uuid | 必須、FK |
| name | text | 必須 |
| type | text | 必須、`daily` / `weekly` / `yearly` |
| body | text | 必須、初期値は空 |
| is_default | boolean | 必須、初期値 false |
| sort_order | integer | 必須 |

## データの正しさを DB で守る

| 守りたいこと | 方法 |
|---|---|
| 同じ期間のノートは1つ | `reflections` に `unique (goal_id, type, period_start)` |
| 週次は月曜、年次は1月1日 | `period_start` に check 制約 |
| 他人のジャンルに目標を入れない | `goals (genre_id, account_id)` から `genres (id, account_id)` への複合FK |
| 他人の理想の自分にテーマを入れない | `vision_themes (vision_id, account_id)` から `visions (id, account_id)` への複合FK |
| 他人の目標に振り返りを書かない | `reflections (goal_id, account_id)` から `goals (id, account_id)` への複合FK |

複合FKのため、`visions`、`genres`、`goals` に `unique (id, account_id)` を付ける。

## インデックス

| テーブル | 列 | 使う所 |
|---|---|---|
| goals | `(account_id, archived_at)` | 一覧、上限の確認 |
| goals | `(genre_id)` | ジャンルの削除の確認 |
| reflections | `(account_id, type, period_start desc)` | 一覧、カレンダー |
| templates | `(account_id, sort_order)` | 一覧、上限の確認 |
| vision_themes | `(vision_id, sort_order)` | 理想の自分の表示 |

目標ごとの振り返りは、一意制約のインデックスで探せる。

## トランザクションが必要な操作

| 操作 | 理由 |
|---|---|
| 初回ログイン | アカウント、理想の自分、既定ジャンル、既定テンプレートを一緒に作る。同時に2回呼ばれても1つだけ作る |
| 目標の作成・戻す、テンプレートの作成 | アカウントの行をロックしてから数え、同時操作で上限を超えないようにする |
| 目標の削除 | 振り返りも一緒に消す |

振り返りの更新は、読み込んだ時の `version` と同じ場合だけ行う。違えば別の場所で更新されたと判断する。理想の自分とテンプレートは変更が少ないため、フェーズ1では後から保存した方を残す【案】。

## 削除

- 目標を消すと、振り返りも消える
- ジャンルは、目標が残っていれば消せない
- アカウントを消すと、すべて消える【案】。目標からジャンルへの FK は `NO ACTION` にし、一緒に消せるようにする

## アクセス制御

フェーズ1は、BFF の DB 処理で必ず `account_id` を条件に入れ、他人のデータを読み書きできないことを実DBでテストする。DB 側の行レベルセキュリティ（RLS）は、作る量を減らすためフェーズ1では使わない。
