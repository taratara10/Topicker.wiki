## 概要
要件定義がふわふわなので、ドメインを考えてみる

## 検討

### Topic Table
```
- topic
  - id
  - title
```
- これにどこまで含めるべきか
  - Userのfavoriteとかは、Topicに含めるべきなのか？
  - 汎用的なtopicはcontentしかないので、user情報は他とくみあわせるべき

### User Table
```
- user
  - uuid
  - favorites
    - topicId
  - 
```
- スコープ検討
  - 話題メモとかどこに持つのがいいんだろ
    - 話題メモテーブル作って、user: memo = 1:n テーブルreferenceするのか？
    - topic-titleをduplicateしようかと思ったけど、誤字修正したいので直持ちはやめよう、id参照
    - Firestoreでcross-refできるんだろか
    - Userがidのrefを持つか、メモごと直持ちするか
      - Fat userになるので、refにしよう
      - いや、memoテーブルの構造をuuidで作ればいいんじゃね？？？
         - めっちゃ分散するな～～～
         - 機能ごとに分散するんじゃなくて、ownTopicにした方が良さそう

## OwnTopic
```
- owner(uuid)
  - ownTopics[]
    - topicId
    - isFavorite
    - memo(string)
```
- これか～～～

## TODO
- [ ] Firestoreでcross-refできるんだろか






