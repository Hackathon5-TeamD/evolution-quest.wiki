毎回忘れるのでメモ
## マージしてもらった後のブランチ削除
```bash
# リモートブランチ削除ッ
git push --delete origin branch_name

# ローカルブランチ削除！
git branch -D feature/#number
```

## .gitignore登録後のキャッシュ抹消
そもそもgit addしてないとキャッシュはされていない点に注意

```bash
# すべて抹消（通常コレで問題ないと思われ）
git rm -r --cached .

# ファイル・ディレクトリ単位
git rm -r --cached filename
```