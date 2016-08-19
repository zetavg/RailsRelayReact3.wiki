在裝好 Heroku CLI 之後，可以參考以下步驟，將 Rails 後端部署到 Heroku 上，方便 show off：

1. 進入專案目錄之後，用 `cd GraphQLRails` 切進 Rails app 資料夾。
2. 在 Rails 目錄中再建立一個專門用來 push 上 Heroku 的 Git repo，並加入所有檔案然後 commit：`git init ; git add --all ; git commit -m update`。
3. 在 Heroku 上建立一個新的 app：`heroku apps:create example-app`。
4. `git push heroku master -f`。
5. 別忘了 `heroku run rake db:migrate`。

之後若要更新要推上 Heroku，只要 `cd` 進 `GraphQLRails`，然後 `git add --all ; git commit -m update ; git push heroku master -f` 就好。