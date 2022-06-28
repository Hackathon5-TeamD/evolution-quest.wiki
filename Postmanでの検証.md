## Postmanのインストール
エンドポイントの検証でGETはブラウザで簡単にできるものの、データやり取りを伴うPOST検証には様々なツールが必要となります。
Postmanはその助けになります。

使い方やインストール方法は他のサイトに譲りますｗ

https://qiita.com/nlog2n2/items/b5e11332087c335e126e

## まずはユーザー登録
こんな感じで指定します。

https://cdn.discordapp.com/attachments/970441472421797898/991171811712712725/573dd470fd0a80ab07c1228574ec0b51.png

1. POSTを選択
2. エンドポイントを入力 http://localhost:5001/user

3. bodyからrowを選択し一番右のプルリストをJSONに
4. 下のフィールドにログイン情報となるJSONを記述

```
{
"user_name": "test",
"password": "test"
}
```

※user_idはDBで自動で採番されますが指定しても構いません


## 次にログイン
同様の手順でエンドポイントは

http://localhost:5001/user/login

JSONにuser_idが必要となりますのでDBの中身を確認するかユーザー登録の際に100番などかぶらなそうな番号を指定しておく。

```
{
"user_id": 100,
"user_name": "test",
"password": "test"
}
```

### 結果
謎の文字列が帰ってくればログインが成功しJWTが発行されています。


## JWT機能検証

http://localhost:5001/person/protected

こちらでログイン状態を試すことが出来ます。

ポストマンを使用し、

https://cdn.discordapp.com/attachments/970441472421797898/988853094353866772/59acd49b69097d895a8fe0b7d94ed066.png

AuthorizationのところでBearer Tokenを選択しtokenのところにJWTをはりつけてください。（””の中身全部）

```
{
    "logged_in_as": "test"
}
```

と表示されればそのURL（エンドポイント）には接続が可能です。