## 概要
ホテル予約サイトの予約入力を自動化するスクリプト群です（Selenium + PostgreSQL）。

## GitHub公開に関する方針（重要）
- **個人情報や実データ（氏名・メール・DB実データ等）はコミットしません**
- DB接続情報（ユーザー/パスワード等）は **環境変数** で管理します
- `pgdata/` `pgdata_new/`（PostgreSQLデータディレクトリ）は **Git管理しません**

## セットアップ
### 0) Python依存関係のインストール
```bash
pip install -r requirements.txt
```

### 1) 環境変数
`env.example` をコピーして自分用に作成してください（例：`.env`）。

必要な環境変数:
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_HOST`
- `POSTGRES_PORT`

### 2) DB起動（docker-compose）
`docker-compose.yml` は環境変数 `POSTGRES_*` を参照します。

### 3) Pythonスクリプト実行
`db_to_json.py` と `update_status.py` は `python-dotenv` で `.env` を読み込むため、`docker compose` と同じ `.env` を共通利用できます。

## データ例
実データの代わりに `reservations.sample.json` を同梱しています。

