## 全体像
- 主な設定項目:
  - `BASE_DIR`: プロジェクトルートのパス
  - `SECRET_KEY`: Django の暗号化やセッションに使う秘密鍵
  - `DEBUG`: デバッグ出力の有効/無効
  - `ALLOWED_HOSTS`: サーバーが応答を許可するドメイン/ホスト
  - `INSTALLED_APPS`: 有効化する Django アプリ一覧
  - `MIDDLEWARE`: リクエスト/レスポンス処理の通り道
  - `ROOT_URLCONF`: ルーティング定義の起点
  - `TEMPLATES`: テンプレートエンジンの設定
  - `WSGI_APPLICATION`: 同期サーバーの起動エントリーポイント
  - `DATABASES`: データベース接続設定
  - `STATIC_URL` / `STATICFILES_DIRS`: 静的ファイル配置設定
  - `MEDIA_URL` / `MEDIA_ROOT`: アップロード画像などの保存先
  - 認証リダイレクト先や `whitenoise` の静的ファイル設定

### 1. 基本パスとセキュリティ

- `BASE_DIR` はプロジェクトのベースディレクトリを指します。
- `SECRET_KEY` はコードに含まれていますが、実際の運用では環境変数管理が望ましいです。
- `DEBUG = True` は開発用で、本番では必ず `False` にします。
- `ALLOWED_HOSTS = ['*']` は全ホストを許可しますが、本番ではドメインを限定してください。
- `CSRF_TRUSTED_ORIGINS` は、ngrok などの外部ドメインからの POST を安全に許可するために使います。

### 2. アプリとミドルウェア

- `INSTALLED_APPS` には Django の標準アプリと `bookmaker` が含まれます。
- `MIDDLEWARE` はリクエスト処理のパイプラインです。
  - `SecurityMiddleware`: セキュリティ関連のヘッダー追加や HTTPS の補助
  - `WhiteNoiseMiddleware`: 静的ファイルを効率的に配信
  - `SessionMiddleware`: セッション管理
  - `CommonMiddleware`: URL の末尾スラッシュ補正や一般的な挙動調整
  - `CsrfViewMiddleware`: CSRF トークン検証
  - `AuthenticationMiddleware`: 認証情報を `request.user` に付与
  - `MessageMiddleware`: フラッシュメッセージ機能を有効化
  - `XFrameOptionsMiddleware`: クリックジャッキング対策

### 3. テンプレート設定

- `TEMPLATES['DIRS']` にはプロジェクト共通のテンプレートフォルダを指定しています。
- `APP_DIRS = True` によって各アプリ内の `templates/` も自動的に検索されます。
- `context_processors` には、リクエスト情報や認証状態、メッセージをテンプレートに渡す処理が含まれます。

### 4. データベースと環境切り替え

- 現在は SQLite を使い、`BASE_DIR / 'db.sqlite3'` を基本の保存先としています。
- `RENDER` 環境変数がある場合は、`BASE_DIR / 'data' / 'db.sqlite3'` に保存先を切り替える仕組みです。
- この切り替えにより、レンダープラットフォームなどのホスティング環境に対応できます。

### 5. 認証とリダイレクト

- `LOGIN_REDIRECT_URL` はログイン成功後に移動する先です。
- `LOGOUT_REDIRECT_URL` はログアウト後に移動する先です。
- `LOGIN_URL` はログイン必須ビューに未ログインでアクセスしたときの遷移先です。

### 6. 静的ファイルとメディア

- `STATIC_URL` はブラウザからアクセスする静的ファイルの URL プレフィックスです。
- `STATICFILES_DIRS` には開発時に読み込む静的ファイルの実際のディレクトリを指定します。
- `STATIC_ROOT` は `collectstatic` でまとめた静的ファイルを配置する本番用ディレクトリです。
- `STATICFILES_STORAGE` には `whitenoise` の圧縮・キャッシュ対応ストレージを指定しており、本番静的ファイル配信の最適化に使います。
- `MEDIA_URL` / `MEDIA_ROOT` はユーザーアップロードファイルの URL と保存先です。

### 7. そのほかの設定

- `JSON_AS_ASCII = False` により、JSON レスポンスに日本語をそのまま出力できます。
- `DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'` は、新しいモデルの主キーに使う自動 ID フィールドの型です。
