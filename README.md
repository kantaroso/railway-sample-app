# Railway Sample App

Python FastAPI + PostgreSQL で構築された、Railway デプロイメント向けのサンプルアプリケーションです。

## 技術スタック

- **Backend**: FastAPI 0.104.1
- **Database**: PostgreSQL 15
- **ORM**: SQLAlchemy 2.0
- **Runtime**: Python 3.11
- **Container**: Docker & Docker Compose

## プロジェクト構成

```
railway-sample-app/
├── main.py                 # メインアプリケーション
├── requirements.txt        # Python依存関係
├── Dockerfile             # Docker イメージ定義
├── docker-compose.yml     # ローカル開発環境
├── railway.toml          # Railway設定
├── .env.example          # 環境変数テンプレート
└── app/
    ├── __init__.py
    ├── database.py       # DB設定とセッション管理
    ├── models.py         # SQLAlchemy モデル
    └── routes.py         # API ルート
```

## セットアップ

### 前提条件

- Docker & Docker Compose
- Python 3.11 以上（ローカル開発の場合）

### ローカル開発環境

1. 環境変数ファイルを作成:
```bash
cp .env.example .env
```

2. Docker Compose で起動:
```bash
docker-compose up -d
```

3. アプリケーションにアクセス:
```
API: http://localhost:8111
Docs: http://localhost:8111/docs
```

### Python 環境での実行（without Docker）

1. 依存パッケージをインストール:
```bash
pip install -r requirements.txt
```

2. 環境変数を設定:
```bash
cp .env.example .env
# .env を編集して PostgreSQL の接続情報を設定
```

3. アプリケーションを起動:
```bash
python main.py
```

## API エンドポイント

### ヘルスチェック
- `GET /api/health` - ヘルスチェック

### ユーザー
- `POST /api/users` - ユーザー作成
- `GET /api/users` - ユーザー一覧
- `GET /api/users/{user_id}` - ユーザー詳細

## Railway へのデプロイ

1. Railway CLI をインストール:
```bash
npm i -g @railway/cli
```

2. Railway プロジェクトを作成・初期化:
```bash
railway init
```

3. PostgreSQL データベースを追加:
```bash
railway add --plugin postgres
```

4. 環境変数を設定:
```bash
railway variables set DATABASE_URL=<railway-provided-url>
```

5. デプロイ:
```bash
railway up
```

## API 使用例

### ユーザー作成
```bash
curl -X POST http://localhost:8111/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com"
  }'
```

### ユーザー一覧取得
```bash
curl http://localhost:8111/api/users
```

### ユーザー詳細取得
```bash
curl http://localhost:8111/api/users/1
```

## 開発

### 環境変数

`.env` ファイルで設定:
```
DATABASE_URL=postgresql://user:password@localhost:5432/railwaydb
HOST=0.0.0.0
PORT=8111
```

## ライセンス

MIT
