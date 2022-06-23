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



---------------------------------------------------------
(加筆：西)

http://localhost:5001/user/register
ユーザー登録、
ユーザー登録完了時にトークン発行

http://localhost:5001/user/login
ユーザー認証（ログイン）
ユーザー認証完了時にトークン発行
1. クライアントからトークンが飛んでくる
2. トークンが有効期限内（データベースにトークンが保持されていて同じであれば）ならば、
mainページに遷移
3. トークン期限が切れて（データベースにトークンが保持されてなければ）いれば、ログイン操作

http://localhost:5001/record/{user_id}
{user_id}の人の最新5件のプレイ記録を返す

## result
http://localhost:5001/user/result/1
全体のランキングで上位１位〜10位までを返す

http://localhost:5001/user/result/2
全体のランキングで上位１1位〜20位までを返す

