# API(エンドポイント)の実装イメージ
## signup
- validation
- Usersテーブルにレコードを新規作成

## login
- Usersテーブル内に`user_name`, `user_password`が一致するレコードが存在するかを判定
- `user_id`を含めてJWTを生成する
- JWTをAuthorizationHeaderに含めてresponseを返す

## timeline
- JWTを解凍し、ログインユーザーを判別する
- ログインユーザーのtodo一覧をTodoTweetsテーブルから取得する
- ログインユーザーのfolloweeをRelationsテーブルから取得する
- followeeの`user_id`を使用して、TodoTweetsテーブルからfolloweeのtodo一覧を取得する
- 「ログインユーザーのtodo一覧」, 「followeeのtodo一覧」全部をひっくるめてcreated_atが新しい順にsortする
- 上から100件をresponseで返す

## {user_name}

## followee

## follower

## settings/account
