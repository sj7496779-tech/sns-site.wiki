このファイルは、ビュー関数から呼び出される共通処理をまとめたヘルパーモジュールです。DBの取得・作成・整形を担当し、ビュー側のコードを簡潔に保つ役割があります。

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
