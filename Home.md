公開サイト：https://sns-site-ms8i.onrender.com/

【branchの作り方】
1. 念のため最新のmainに切り替える
git checkout main

2. GitHubにある最新の状態を手元に持ってくる
git pull origin main

3. 新しいブランチを作って、同時にそこに切り替える
git checkout -b <新しいブランチ名>
（※既に作成済みのbranchに伸ばす場合は-bは不要）

【pushのやり方】
1. 変更したファイルをすべてステージングする
git add .

2. 変更内容にメッセージをつけて保存する
git commit -m "ここに何をしたかを記載"

3. 今いる自分のブランチを、そのままGitHubに押し上げる
git push origin <今の自分のブランチ名>

【他の人が作ったブランチを手元に持ってくるとき】
1. GitHubにある「最新のブランチ一覧情報」を自分のPCに一度通知する
git fetch

2. そのブランチに切り替える
git checkout <メンバーが作ったブランチ名>

（ただ最新のをもってきたいとき）
git checkout main # mainに切り替えて
git pull origin main # 最新のmainを持ってきて
git checkout 自分のブランチ # 自分のブランチに戻る