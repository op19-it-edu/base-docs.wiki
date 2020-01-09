# 開発時のGit操作のフロー

## 1. remoteリポジトリからcloneして、そのリポジトリに移動

### `git clone` でremoteリポジトリ（GitHub）をcloneする
```sh
$ git clone [GitHubからコピーしてきたURL]
```
ex
```sh
$ git clone git@github.com:op19-it-edu/base-docs.git
```

### cloneしてきたリポジトリに移動する
```sh
$ cd [リポジトリ名]
```
ex
```sh
$ cd base-docs
```

---

## 2. branchを切る
```sh
$ git checkout -b [作りたいbranch名] [起点になるbranch] 
```
ex
```sh
$ git checkout -b add_api-document origin/master
```

---

## 3. branchの確認

### `git branch`で、今いるbranchを確認する
```sh
$ git branch
```

### remoteのも含めて表示させるときは
```sh
$ git branch -a
```

### 上流branchを表示させるときは
```sh
$ git branch -vv
```
---

## 4. 編集する
- 今いるbranchを確認したら、エディターを使って編集する
  - `VScode` とか `Atom` とか `Vim` とか

---

## 5. ローカルbranchの変更をadd＆commitする

### `git status` で編集したファイルが正しいか確認する

```sh
$ git status
```
### `git diff` でコードレベルの変更を確認する

```sh
$ git diff
```
### `git add` でcommitする内容を選択する

```sh
$ git add [commitしたいファイルなど]
```
ex
```sh
$ git add README.md
```
### `git commit` でcommitする
```sh
$ git commit -m [commitメッセージ]
```
ex
```sh
$ git commit -m "Modify README"
```

### `git reset` でcommitの修正をする

#### `-soft` オプションで変更はそのままで、直前のcommitだけ取り消す
```sh
$ git reset -soft　HEAD^
```

#### `hard` オプションで変更も直前のcommitも取り消す
```sh
$ git reset -hard HEAD^
```

---

## 6. ローカルbranchをremote（GitHub）に反映させる
### `git push`でローカルbranchをremoteのに反映させる

```sh
$ git push -u origin [作成するremoteのbranch名]
```
ex
```sh
$ git push -u origin add_api-document
```

もしかしたらこっちがいいかも、、、（branch名を指定しなくても同名branchを作成してpushしてくれる）
```sh
$ git push origin HEAD
```

---

## 7. 作成したremoteのbranchをmasterにmergeするためにPRを作成する

- リポジトリの`Code`内の`New pull request`を選択
- ターゲットbranchにmasterを選択
- 自分以外の残り二人をassignee（レビュアー）にセットして送信する

---

## 8. アサインされた人がレビューしてmergeを決定する

- アサインされた人はレビューして問題なかったらapproveする
  - アサインされた人全員がapproveしたらmerge
- もし編集が必要ならPR内の `Conversation` でそこを指摘する

---

## 9. `Conversation` で指摘があった場合

- またエディターを使って編集する
- 編集点をgit add & commitする
- remoteのbranchへpushする

---

## 10. 再レビュー
- 新しいcommitをもとに再びレビューをする
- 納得するまで9~10を繰り返す
