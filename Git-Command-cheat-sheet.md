毎回忘れるのでメモ
## マージしてもらった後のブランチ削除
```bash
# リモートブランチ削除ッ
git push --delete origin branch_name

# ローカルブランチ削除！
git branch -D feature/#number
```

## .gitignore登録後のキャッシュ抹消
1. `.gitignore`ファイルに記載（ファイルの場所に注意）
2. 下記`git rm`コマンドでキャッシュ消す
3. pushした際にアップされていないことを確認（`git commit`した際にファイルを無視する旨のメッセージが出る）

### キャッシュ削除
```bash
# すべて抹消（通常コレで問題ないと思われ）
git rm -r --cached .

# ファイル・ディレクトリ単位
git rm -r --cached filename
```

### commitした際に除外される

```bash
git commit -m '再キャッシュ再び'
[feature/#42 df2c3777] 再キャッシュ再び
 5 files changed, 0 insertions(+), 0 deletions(-)
 delete mode 100644 backend/app/__pycache__/app.cpython-310.pyc
 delete mode 100644 backend/app/__pycache__/app.cpython-39.pyc
 delete mode 100644 backend/app/__pycache__/result.cpython-310.pyc
 delete mode 100644 backend/app/__pycache__/terminologie.cpython-310.pyc
 delete mode 100644 backend/app/__pycache__/user.cpython-310.pyc
```

そもそもgit addしてないとキャッシュはされていない点に注意