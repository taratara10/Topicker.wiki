## 概要
- excel管理してるtopicを投入する
- https://lyla.tokyo/import_data_to_firestore/
  - だいたいこれ

## 手順
1. excelの編集
2. csv出力
3. https://csvjson.com/csv2json　でjsonへ変換
3. `\User\json`配下に`data.json`を配置
4. その配下の`index.js`を実行
