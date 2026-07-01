このファイルは、掲示板機能とブックメーカー機能の関数をまとめたものです。

## 0. 前提知識としてrequest とは何か

Django のビュー関数で使う request は、「今この画面に来た HTTP リクエスト全体の情報」を持つオブジェクトです。ここでいう input とは、実際にはこの request の中から必要な情報を取り出して使っている、という意味です。

### request に入っている主な情報
- ユーザー情報
  - どのユーザーがアクセスしているか
  - ログイン済みかどうか
- メソッド情報
  - GET か POST か
- フォームデータ
  - POST で送られた入力値
  - 例: お題タイトル、説明文、選択肢、ベット額、コメント本文
- アップロードファイル
  - 画像ファイルなど
- ヘッダー情報
  - ブラウザや AJAX かどうかなど
- セッション・クッキー
  - ログイン状態の保持など


## 1. 関数一覧

### get_display_name(user)
- 役割: ユーザーの表示名を取得する。
- input: User オブジェクト
- output: AccountProfile.name があればそれ、なければ user.username
- 使用DB: User / AccountProfile
- 使いどころ: トップ画面やお題一覧で投稿者名・作成者名を表示するとき。

### topic_list(request)
- 役割: お題一覧画面を表示する。
- input: request
- output: お題一覧・自分のベット・作成済みお題・ランキングなどを含むテンプレート用コンテキスト
- 使用DB: Topic / Bet / AccountProfile / User
- 使いどころ: ブックメーカーのメイン画面を開いたとき。

### topic_detail(request, topic_id)
- 役割: お題に対してベットする。
- input: request / topic_id
- output: ベット成功メッセージまたはエラーメッセージ、画面遷移
- 使用DB: Topic / Option / Bet / AccountProfile / Chat
- 使いどころ: 投票フォーム送信時。

### create_chat(request)
- 役割: 掲示板に新しい投稿を作成する。
- input: request
- output: 投稿後の掲示板へリダイレクト
- 使用DB: Chat
- 使いどころ: 投稿フォーム送信時。

### create_reply(request, chat_id)
- 役割: 投稿に返信する。
- input: request / chat_id
- output: 返信後の掲示板へリダイレクト
- 使用DB: Reply
- 使いどころ: 返信フォーム送信時。

### delete_chat(request, chat_id)
- 役割: 自分の投稿を削除する。
- input: request / chat_id
- output: 削除結果のメッセージ、掲示板へリダイレクト
- 使用DB: Chat
- 使いどころ: 投稿削除ボタン押下時。

### _filter_chats_by_query(chats_queryset, search_query)
- 役割: 検索語に応じて投稿を絞り込む。
- input: Chat QuerySet / 検索ワード
- output: 条件に一致する Chat のリスト
- 使用DB: Chat（読み取りのみ）
- 使いどころ: 掲示板の検索機能。

### top_board(request)
- 役割: 掲示板の表示データをまとめてテンプレートへ渡す。
- input: request
- output: チャット・返信・有効なお題・検索結果を含む表示データ
- 使用DB: Chat / Reply / Topic / User / AccountProfile
- 使いどころ: トップ画面表示時。

### toggle_reaction(request, chat_id)
- 役割: 投稿にリアクションを付けたり外したりする。
- input: request / chat_id
- output: リアクション件数やユーザー一覧の更新結果
- 使用DB: Reaction
- 使いどころ: いいねボタン押下時。

### set_topic_result(request, topic_id)
- 役割: お題の結果を確定し、配当を行う。
- input: request / topic_id
- output: 結果確定メッセージ、ポイント配当の反映
- 使用DB: Topic / Option / Bet / AccountProfile
- 使いどころ: お題作成者が結果を確定するとき。

### get_users_json(request)
- 役割: メンション候補用のユーザー名一覧を JSON で返す。
- input: request
- output: JSON形式のユーザー名一覧
- 使用DB: User
- 使いどころ: 画面側のメンション補完。


## 2. views.py で import している機能

### 2-1. django.contrib.messages
- 投稿成功・エラーなどのメッセージを画面に表示するための機能です。
- 例: お題作成成功、削除失敗、ポイント不足など。

### 2-2. django.contrib.auth.decorators.login_required
- 関数に付けて、未ログインユーザーをログイン画面へ誘導するデコレーターです。
- 例: ベット、投稿、返信、結果確定などの操作で使います。

### 2-3. django.contrib.auth.models.User
- Django の標準ユーザーモデルです。
- 投稿者、ベットしたユーザー、公式ディーラーの作成・取得に使います。

### 2-4. django.db.models.Prefetch
- 関連データをまとめて取得するための機能です。
- 返信や子返信を効率よく読み込む用途で使います。

### 2-5. django.http.JsonResponse
- Python の辞書やリストを JSON 形式で返すためのレスポンスです。
- ユーザー候補一覧を AJAX 的に返すときに使います。

### 2-6. django.shortcuts.get_object_or_404 / redirect / render
- get_object_or_404: 指定したモデルのレコードを取得し、存在しなければ 404 を返します。
- redirect: 別ページへ移動させます。
- render: テンプレートを描画して HTML を返します。

### 2-7. django.utils.timezone
- 日時を Django のタイムゾーンに合わせて扱うための機能です。
- お題の締切や日時比較に使います。

### 2-8. django.urls.reverse
- URL 名から実際の URL を生成するための機能です。
- リダイレクト先の URL を組み立てるときに使います。

### 2-9. .models からの import
- アプリ内のデータベースモデルを読み込んでいます。
- AccountProfile, Bet, Chat, Option, Reaction, Reply, Topic を使っています。

### 2-10. .services からの import
- ビューから分離した共通処理を呼び出しています。
- お題作成、プロフィール取得、ランキング取得、ユーザーのベット履歴取得などを担当します。