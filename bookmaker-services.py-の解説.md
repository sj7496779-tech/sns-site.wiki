このファイルは、ビュー関数から呼び出される共通処理をまとめたヘルパーモジュールです。（ビュー側のコードを簡潔にする役割）

## 1. 主要な関数一覧

### get_or_create_profile(user)
- 役割: ユーザーのプロフィールを取得または作成する。
- input: User オブジェクト
- output: AccountProfile オブジェクト
- 使用DB: AccountProfile
- 使う場面: ログインユーザーの所持ポイントや表示名を参照するとき。

### _coerce_datetime(value)
- 役割: 文字列の日付を Django が扱える datetime に変換する。
- input: 日付文字列
- output: datetime オブジェクトまたは None
- 使用DB: なし
- 使う場面: お題の締切日時を受け取るとき。

### create_topic_from_request(request)
- 役割: POSTデータから新しいお題と選択肢を作成する。
- input: request
- output: 作成済みの Topic オブジェクト
- 使用DB: Topic / Option
- 使う場面: お題作成フォーム送信時。

### get_active_topics_queryset()
- 役割: 現在受付中で期限切れでないお題一覧を返す。
- input: なし
- output: Topic QuerySet
- 使用DB: Topic
- 使う場面: 掲示板やお題一覧で有効なお題を表示するとき。

### get_ranking_list()
- 役割: ポイントランキングの上位10件を返す。
- input: なし
- output: AccountProfile QuerySet
- 使用DB: AccountProfile
- 使う場面: ランキング表示。

### get_user_bets(user)
- 役割: 指定ユーザーのベット一覧を返す。
- input: User オブジェクト
- output: Bet QuerySet
- 使用DB: Bet
- 使う場面: ユーザーのベット履歴表示。

### get_user_created_topics(user)
- 役割: 指定ユーザーが作成したお題一覧を返す。
- input: User オブジェクト
- output: Topic QuerySet
- 使用DB: Topic
- 使う場面: ユーザーの作成履歴表示。


## 2. services.py で import している機能

### 2-1. from __future__ import annotations
- Python の型ヒントを将来の構文に合わせて解釈するための設定です。
- 文字列型の注釈を扱いやすくします。

### 2-2. datetime
- Python 標準の日時型を扱うための機能です。
- 日付・時刻の変換や返却に使います。

### 2-3. Optional
- 引数や戻り値が None になり得ることを型として表すためのものです。
- 日時変換関数の戻り値を表すために使います。

### 2-4. django.contrib.auth.models.User
- Django 標準ユーザーを型や処理の対象として扱います。

### 2-5. django.db.models.QuerySet
- データベース検索結果を扱うための型です。
- お題一覧やランキングなどのクエリ結果を表すために使います。

### 2-6. django.utils.timezone
- 現在時刻や日時比較を扱うための機能です。
- 有効なお題の抽出などに使います。

### 2-7. django.utils.dateparse.parse_datetime
- 文字列の日付を datetime オブジェクトに変換するための機能です。
- お題の締切日時を受け取る処理で使います。

### 2-8. .models からの import
- AccountProfile, Bet, Option, Topic を扱います。
- プロフィール作成、ベット、選択肢作成、お題作成に使います。
