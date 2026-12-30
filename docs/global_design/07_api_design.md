# API設計

フェーズ1には独立したバックエンド API がない。ここでは、画面が BFF に頼む操作を決める。フェーズ2では、この操作をもとに API の定義を作る。

## 方針

- 読み取り（query）と書き込み（command）を分ける
- 入力の形は、サーバー側で必ず確かめる
- アカウントの ID は入力で受け取らず、セッションから取る
- 一覧は `list`、1件は `get` で始める
- ログイン、ログアウト、セッションの管理は認証ライブラリに任せる

## 理想の自分

| 種類 | 操作 | 入力 |
|---|---|---|
| query | `getVision` | なし |
| command | `updateVisionHeadline` | headline |
| command | `createVisionTheme` | body |
| command | `updateVisionTheme` | id, body |
| command | `reorderVisionThemes` | ids |
| command | `deleteVisionTheme` | id |

## ジャンル

| 種類 | 操作 | 入力 |
|---|---|---|
| query | `listGenres` | なし |
| command | `createGenre` | name, color |
| command | `updateGenre` | id, name, color |
| command | `deleteGenre` | id |

## 目標

| 種類 | 操作 | 入力 |
|---|---|---|
| query | `listGoals` | archived, status? |
| query | `getGoal` | id |
| command | `createGoal` | genreId, title, description, status, dueDate? |
| command | `updateGoal` | id, 変更する項目 |
| command | `archiveGoal` | id |
| command | `unarchiveGoal` | id |
| command | `deleteGoal` | id |

- `listGoals` は、目標ごとの最終記録日も返す
- `getGoal` は、振り返りの件数も返す。削除の確認で使う
- `updateGoal` で `dueDate` に `null` を渡すと、期限を消す

## 振り返り

| 種類 | 操作 | 入力 |
|---|---|---|
| query | `listReflections` | type, genreId?, goalId?, from?, to?, cursor? |
| query | `getReflection` | id |
| query | `findReflectionByPeriod` | goalId, type, date |
| command | `createReflection` | goalId, type, date, body |
| command | `updateReflection` | id, body, version |
| command | `deleteReflection` | id |

- `date` は `YYYY-MM-DD`。サーバーで対象期間の開始日に直す
- `createReflection` は、同じ期間のノートがあれば `ALREADY_EXISTS` と既存の ID を返す。本文は上書きしない
- `updateReflection` は、成功したら新しい `version` を返す。`version` が違えば `VERSION_CONFLICT` と、今保存されている本文・`version` を返す
- `listReflections` は、本文の全文ではなく一部を返す

## テンプレート

| 種類 | 操作 | 入力 |
|---|---|---|
| query | `listTemplates` | type? |
| query | `getTemplate` | id |
| command | `createTemplate` | name, type, body |
| command | `updateTemplate` | id, name, type, body |
| command | `deleteTemplate` | id |

## ダッシュボード

| 種類 | 操作 | 入力 | 返すもの |
|---|---|---|---|
| query | `getDashboardSummary` | なし | 目標の件数、今日・今週・今年の記録状況、連続・累計記録日数 |
| query | `listCalendarEntries` | year, month | 日付、目標名、ジャンルの ID と色、本文の一部、振り返りの ID。日次の「書いた」ノートだけ |

「今日」は、サーバー側で日本時間を使って決める。

## 入力の上限【案】

| 項目 | 上限 |
|---|---|
| ジャンル名 | 30文字 |
| 目標名、テンプレート名、理想のひとこと | 100文字 |
| 目標の説明、理想のテーマ | 2,000文字 |
| 振り返り、テンプレートの本文 | 20,000文字 |

## エラー

| コード | 起きる時 |
|---|---|
| `UNAUTHENTICATED` | ログインしていない |
| `VALIDATION_ERROR` | 入力が正しくない |
| `NOT_FOUND` | データがない、または自分のものではない |
| `PLAN_LIMIT_EXCEEDED` | 無料プランの上限を超える |
| `ALREADY_EXISTS` | 同じ期間のノートがすでにある |
| `VERSION_CONFLICT` | 振り返りが、別の場所で先に更新された |
| `GOAL_ARCHIVED` | アーカイブした目標に、新しく振り返りを書こうとした |
| `GENRE_NOT_EMPTY` | 目標が残っているジャンルを消そうとした |

自分のものではないデータは、存在することも伝えないように `NOT_FOUND` にする。
