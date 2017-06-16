Heroku の自動 deploy (+ Release Phase) と Review apps 機能を連携させた自動化

```
1. issue 作成＆アサイン
2. ローカルの master を最新にし、issue 用のブランチを切って開発
3. 開発が完了後、GitHub の issue 用のブランチに push
4. GitHub 上で PR 作成
  -> Review apps 機能で、レビュー用の Heroku アプリが自動 deploy ＆自動 migrate
5. レビュアーが PR のコミットの内容を確認
6. レビュアーが PR のコメント欄からレビュー用の Heroku アプリにアクセスし、動作確認
7. 問題なければレビュアーが OK 連絡
8. 開発担当が master にマージ
  -> 自動 deploy 機能で、master から Heroku アプリが自動 deploy ＆自動 migrate
9. GitHub 上の issue 用のブランチを削除し、issue をクローズ
```

[Heroku 公式]

[Herokuとチーム開発のおいしいレシピ～HerokuとGitHubを連携してCI/CDを実現する](https://codezine.jp/article/detail/10233)

[事例]

[なぜ AWS をやめて Heroku を選んだのか](http://www.sakagami3.com/entry/2016/07/24/185337)

[Review Apps]

[Heroku Review AppsでPRごとに動作環境を作成せよ](http://qiita.com/kon_yu/items/6d2c0ae91d0176ceb167)

[Release Phase]

[Herokuでデプロイと同時にrake db:migrateを実行する](http://qiita.com/m_nakamura145/items/2eafb2dc9f8a459670b6)
