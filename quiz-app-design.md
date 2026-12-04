# Code-Quiz-Master アプリ設計書

- 作成日: 2026-12-03
- 対象実装: `C:\Users\USER\source\Code-Quiz-Master`
- 根拠: Codexの設計・実装履歴、README、現行ソースコード、DBスキーマ
- 文書の位置づけ: 実装から復元した現状設計。未実装要件や将来案は確定仕様として扱わない。

## 1. アプリ概要

プログラミング学習を目的としたWebアプリ。現在のゲームは次の3種類。

- タイピング練習: カテゴリーを選び、制限時間内に日本語の文章を入力する。
- SQLクイズ: 難易度を選び、SQLに関する選択式問題に回答する。
- Linuxクイズ: 難易度を選び、Linuxコマンドに関する選択式問題に回答する。

ログイン利用者のプレイ結果を保存し、タイピングの上位ランキングを表示する。初期データはローカルDBに投入でき、本番配置ではCloudflareとNeonを利用する構成が記録されている。

## 2. 技術構成

| 層 | 技術・役割 |
| --- | --- |
| フロントエンド | React、TypeScript、Vite。画面状態、ゲーム進行、結果表示を担当 |
| API | Hono。コンテンツ取得、結果保存、ランキング、ヘルスチェック |
| 認証 | Neon Auth（Managed Better Auth）。フロントでサインアップ/ログインし、APIでJWTを検証 |
| データベース | PostgreSQL、Drizzle ORM |
| ローカル実行 | pnpm workspace、Docker Compose（PostgreSQL 16） |
| 本番接続 | Cloudflare Pages/Workers と Neon。WorkersではHyperdrive接続を利用できる |

リポジトリ内の主な領域:

```text
artifacts/mockup-sandbox/   React画面、ゲームロジック、認証クライアント
artifacts/api-server/       Hono API、認証ミドルウェア、入力検証
lib/db/                     Drizzleスキーマ、DBアクセス、初期データ投入
lib/api-spec/               OpenAPI定義
lib/api-zod/                API用Zod型
lib/api-client-react/       React用APIクライアント
```

## 3. 画面・利用フロー

### 3.1 認証

Neon Authを使ったメールアドレス/パスワードの登録とログインを行う。セッションがなければ認証画面を表示し、ログイン後に学習アプリへ進む。認証URL未設定時は設定不足を画面に表示する。

### 3.2 ホームとゲーム選択

利用者はタイピング、SQL、Linuxのいずれかを選ぶ。APIから選択肢を取得し、タイピングではカテゴリー、クイズでは対象ゲーム別の難易度を提示する。

### 3.3 タイピング

1. カテゴリーを選択する。
2. 選択カテゴリーの文章をAPIから取得する（最大20件）。
3. 30秒のタイマーで入力を開始する。
4. 正しい文字だけを確定入力に加える。誤入力はミスとして数え、正しい文字が続くまで進行しない。
5. 時間切れまたは文章完了時にWPM、正確率、ミス数、スコアを算出する。
6. ログイン利用者の結果を保存し、過去記録との比較を表示する。

WPMは正しく入力した文字数を5文字=1単語として、経過分数で割って算出する。正確率は正解文字数/(正解文字数+ミス数)。スコアは `正確率×0.6 + min(WPM,60)/60×40 - ミス数` を丸め、0未満を0にする。

### 3.4 SQL / Linuxクイズ

1. ゲームを選び、難易度を選択する。
2. 条件に一致する問題をAPIから取得する（最大10問）。
3. 選択肢から回答し、問題ごとの進捗を確認する。
4. 全問終了後、正解数、出題数、正解率を表示する。

正解率は正解数/出題数×100を四捨五入する。初期コンテンツにはSQLとLinuxそれぞれ複数難易度の問題があり、seedスクリプトは合計60問と12件のタイピング文を登録する。

### 3.5 結果とランキング

結果画面では今回の記録、直前の同一利用者・同一ゲームの記録、自己ベストを扱う。タイピングの自己ベストはスコア基準、クイズは正解数基準（同点なら日時/idで決定）。ランキングAPIは利用者ごとの最高記録を取り出し、正確率、WPM等で並べて上位10名を返す。

## 4. システム構成・データの流れ

```mermaid
flowchart LR
  U[利用者のブラウザー] --> FE[React / Vite]
  FE -->|ログイン・セッション| NA[Neon Auth]
  FE -->|/api ゲーム内容| API[Hono API]
  FE -->|Bearer JWT: 結果・ランキング| API
  API -->|JWKSでJWT検証| NA
  API --> DB[(PostgreSQL / Neon)]
  SEED[seed-content.mjs] --> DB
```

ローカル開発ではViteが`/api`をポート8787のAPIに転送し、APIはDocker ComposeのPostgreSQLへ接続する。画面だけのデモ実行モードも履歴上存在する。Cloudflare公開時はPagesからWorker APIへ接続し、DBはNeon、接続にHyperdriveを利用する構成。

## 5. API概要

APIのベースパスは`/api`。

| メソッド・パス | 認証 | 用途 |
| --- | --- | --- |
| `GET /healthz` | 不要 | ヘルスチェック。`{ status: "ok" }` |
| `GET /game-content/options` | 不要 | 有効なタイピングカテゴリー、ゲーム別難易度一覧 |
| `GET /game-content/typing?category=...` | 不要 | 指定カテゴリーのタイピング文を最大20件取得 |
| `GET /game-content/quizzes?gameType=sql|linux&difficulty=...` | 不要 | 指定条件のクイズを最大10問取得 |
| `POST /game-results` | 必須 | JWT利用者のプレイ結果を保存し、current/previous/bestを返す |
| `GET /typing-ranking` | 必須 | タイピングランキング上位10件 |

結果APIではリクエスト本文の`userId`を信用せず、検証済みJWTの`sub`を利用者IDにする。タイピング結果は非負整数のWPM/ミス数と0〜100の正確率を検証する。クイズ結果は出題数1〜10、正解数が出題数以下、スコア=正解数、正解率の整合を検証する。

## 6. データモデル

| テーブル | 主な列 | 用途 |
| --- | --- | --- |
| `typing_prompts` | id, category, text, active | タイピング出題文。active=1を出題 |
| `quiz_questions` | id, game_type, difficulty, question, options, correct, active | SQL/Linux問題、選択肢、正答インデックス |
| `game_results` | user_id, game_type, wpm, accuracy, errors, score, total_questions, correct_answers, played_at | ゲーム結果。ゲーム種別に応じて列を使用 |
| `user_profiles` | id, display_name, updated_at | ランキング表示名 |

結果の履歴検索を支援するため、`game_results`には利用者・ゲーム種別・日時の複合インデックスがある。出題内容にはゲーム種別/難易度/有効状態、タイピング文にはカテゴリー/有効状態のインデックスがある。

## 7. 認証・セキュリティ

- Neon Authがフロントのアカウント作成、ログイン、セッションを扱う。
- フロントは保護対象APIにBearer JWTを送る。
- APIはAuth Base URLからJWKSを取得し、署名・issuer・期限を検証する。
- 問題取得APIとヘルスチェックは公開、結果保存とランキングはログイン必須。
- DB接続文字列は環境変数またはCloudflare bindingから渡し、リポジトリへ秘密値をコミットしない。
- ローカルComposeの資格情報は開発専用。公開環境では本番用の強い資格情報を使う。

## 8. 実行・運用メモ

README上の初回ローカルDB準備は、Docker起動、`.env.local`作成、Drizzleスキーマ反映、seed投入の順。APIは`pnpm --filter @workspace/api-server dev`、画面は別ターミナルで`pnpm --filter @workspace/mockup-sandbox dev`を使う。画面のみのデモコマンドも用意されている。詳細な環境変数名や手順はリポジトリのREADMEと`docs/neon-auth-setup.md`を正とする。

主なコマンド:

```powershell
docker compose up -d db
pnpm --filter @workspace/db push
pnpm --filter @workspace/db seed-content
pnpm --filter @workspace/api-server dev
pnpm --filter @workspace/mockup-sandbox dev
```

## 9. 確認できた決定事項と未確定事項

### 履歴・実装で確認できたこと

- アプリ名/リポジトリはCode-Quiz-Master。
- 対象学習ジャンルはタイピング、SQL、Linux。
- ローカル検証用コンテンツは同梱seedデータを使う方針。本番DBコピーは不要と過去に決定。
- タイピング時間は30秒。
- ローカルDBはDocker上のPostgreSQLで、Web画面/APIから実データを扱える構成。
- 認証、ユーザー別結果保存、タイピングランキングが実装に含まれる。

### この資料だけでは確定できないこと

- 想定利用者、学習到達目標、正式な要件定義、画面遷移の承認版。
- 難易度の正式な定義、問題追加・編集を行う管理画面や運用者権限。
- クイズの出題順/再出題ルール、ランキング表示名の編集方法、データ保持期間。
- 本番環境のSLO、バックアップ/復旧、監視、プライバシー方針。

これらはコードから推測して断定せず、今後の要件整理項目とする。

## 10. 参照元

- `README.md` — 概要、ローカル開発、認証・デプロイ手順
- `docs/neon-auth-setup.md` — Neon Auth設定
- `lib/db/README.md` — DB/seedの運用
- `lib/db/src/schema/index.ts` — テーブル定義
- `lib/db/seed-content.mjs` — 初期問題データ
- `artifacts/mockup-sandbox/src/App.tsx` — 画面とアプリ状態
- `artifacts/mockup-sandbox/src/quizGame.ts` / `typingGame.ts` — ゲームルール
- `artifacts/api-server/src/routes/` — API・認証
- `artifacts/api-server/src/gameResultValidation.ts` — 結果検証
