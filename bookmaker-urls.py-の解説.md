### 1. 役割
- bookmaker アプリ内の URL パターンを定義します。
- urls.py は URL のルールと、それを処理するビュー関数の対応を記述するファイルです。
- 詳細な URL 構造や引数の扱いは、`bookmaker/urls.py` のコードコメントにまとめています。


### 2. import している機能
- `django.urls.path`
  - URL ルートを定義する関数です。
- `. import views`
  - `bookmaker/views.py` の中の関数を読み込み、URL に対応する処理を呼び出せるようにします。