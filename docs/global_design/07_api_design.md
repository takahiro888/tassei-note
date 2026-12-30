# API設計

フェーズ1には独立したバックエンド API がない。ここでは、画面が BFF に頼む操作を決める。フェーズ2では、この操作をもとに API の定義を作る。

## 方針

- 読み取り（query）と書き込み（command）を分ける
- 入力の形は、サーバー側で必ず確かめる
- アカウントの ID は入力で受け取らず、セッションから取る
- 一覧は `list`、1件は `get` で始める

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
- `createReflection` は、同じ期間のノートがあれば `CONFLICT` と既存の ID を返す。本文は上書きしない
- `updateReflection` は、成功したら新しい `version` を返す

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
| query | `listCalendarEntries` | year, month | 日付、目標名、ジャンルの色、本文の一部、振り返りの ID |

「今日」は、サーバー側で日本時間を使って決める。

## エラー

| コード | 起きる時 |
|---|---|
| `UNAUTHENTICATED` | ログインしていない |
| `VALIDATION_ERROR` | 入力が正しくない |
| `NOT_FOUND` | データがない、または自分のものではない |
| `PLAN_LIMIT_EXCEEDED` | 無料プランの上限を超える |
| `CONFLICT` | 同じ期間のノートがある、または別の場所で更新された |
| `GENRE_NOT_EMPTY` | 目標が残っているジャンルを消そうとした |

自分のものではないデータは、存在することも伝えないように `NOT_FOUND` にする。
