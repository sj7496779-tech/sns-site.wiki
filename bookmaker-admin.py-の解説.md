### 1-1. 役割
- Django 管理画面に bookmaker のモデルを登録します。
- 管理者はこの画面からレコードの閲覧・編集・削除を行えます。

### 1-2. import している機能
- `django.contrib.admin`
  - Django の管理サイト機能です。
  - モデルを登録する `admin.site.register()` を使います。
- `.models` からのモデルインポート
  - `AccountProfile`, `Topic`, `Option`, `Bet`, `Chat`, `Reaction`, `Reply` を管理画面で使うために読み込みます。

### 1-3. まとめ
- admin.py はモデルを管理サイトに登録するだけの非常にシンプルなファイルです。
- ここで登録したモデルは /admin から操作できます。
