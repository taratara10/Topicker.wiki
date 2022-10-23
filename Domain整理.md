## 概要
要件定義がふわふわなので、ドメインを考えてみる

## Topic Table
```
- topic
  - id
  - title
```
- これにどこまで含めるべきか
  - Userのfavoriteとかは、Topicに含めるべきなのか？
  - 汎用的なtopicはcontentしかないので、user情報は他とくみあわせるべき

## OwnTopic
```
- owner(uuid)
  - ownTopics[]
    - topicId
    - title
    - isFavorite
    - memo(string)
```


- スコープ検討
  - これか～～～userいらんかった
  - timestampを追加してもよさげ






