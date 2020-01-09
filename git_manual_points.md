# Git操作のポイント

## branchについて
- **トピックbranch** の考え方を徹底する
  - １つのissueに対して１つのbranchを作成する
  - 例
    - issue：APIドキュメントを作成する
    - branch：add_api-documnent
- issueから外れる変更はしない
  - 別の部分を変更したくなったら別のbranchを作成する

---

## commitについて
- 変更の区切りがいいところでcommitをする
  - 粒度を揃えることを心がける
- 他の人が見て変更の内容がわかりやすいcommitメッセージを心がける

---

## pushについて
  - remoteに同名のbranch（名前を変えてもok）を作成しpushする
    - remoteのmasterに直接pushするのはNG
      - レビューができない
      - 破壊的な変更がmasterに反映される可能性あり