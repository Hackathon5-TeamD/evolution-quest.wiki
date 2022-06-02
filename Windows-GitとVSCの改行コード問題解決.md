WindowsのVSC環境等でファイルを編集すると改行コードがCRLFに変更されます。
これによりLinux環境だと特にshファイルに影響が出るため以下の方法で解決します。

## VSCの環境設定
`ctrl + ,`で検索バーが表示されるので`Eol`と検索し、おそらくAUTOとなっているのでここを`\n`に変更する。

以上で解決すると思います（多分）

## Gitが勝手に変換する機能をOFF
```bash
# 確認
git config core.autocrlf
true

# Falseに変更
git config --global core.autocrlf false

# 確認
git config core.autocrlf
false
```

これはTrueにしていてもメリットがほぼ無い気がします。