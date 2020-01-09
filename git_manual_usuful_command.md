# 知ってると便利なGitコマンド

## `git rebase`

mergeしたいとき、remoteのmasterがbranchを切ったときよりも進んでいた場合は、branchの起点を最新のmasterに付け替える
```sh
# 最新のremoteの情報を取得する
$ git fetch

# branchの起点を最新のmasterに付け替える
$ git rebase origin master
```

以下のコマンドだと同時にfetchもしてくれるので便利（fetch+rebaseと同義）
```sh
$ git pull --rebase origin master
```

## `git stash`
他のbranchにcheckoutしたいのに今いるbranchにcommitしていない変更が残っている場合は、その変更を一時的に退避させる
```sh
# 変更を退避する（uオプションを指定すると新規作成のファイルも対象になる）
$ git stash -u
```
対比させた変更を確認するときは
```sh
$ git stash list
```

変更をまたbranchに適用したいときは
```sh
$ git stash pop
```
