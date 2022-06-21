## main.py
http://localhost:5001/
ただのHello worldプレースホルダ
削除可能

※以下はprefixで統一した方がいいやも

## terminologie.py
http://localhost:5001/terminologie/
全用語をJSONで表示

http://localhost:5001/terminologie/3
番号の用語を表示
※削除したIDを指定すると404となる（要検討）

http://localhost:5001/create
問題を投稿（POST）するページ

http://localhost:5001/update/3
番号の用語を修正

http://localhost:5001/delete/3
番号の用語を削除
※問答無用で削除されます

## user
http://localhost:5001/person/token
JSONを投げるとJWTを投げ返すエンドポイント

http://localhost:5001/person/protected
ただのログイン状態確認用、削除可能

## result
