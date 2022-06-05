## WindowsとLinux（mac）の混合開発環境において発生した問題解決

Windowsで開発する人はまず下記を一読し対処した上で開発参加しましょう。

## CRLF改行コード問題

WindowsのVSC環境等でファイルを編集すると改行コードがCRLFに変更されます。
これによりLinux環境だと特にshファイルに影響が出るため以下の方法で解決します。

### VSCの環境設定
`ctrl + ,`で検索バーが表示されるので`Eol`と検索し、おそらくAUTOとなっているのでここを`\n`に変更する。

以上で解決すると思います（多分）

### Gitが勝手に改行コードを変換する機能をOFF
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

## Gitの機能でパーミッションが強制的に変更されてしまう件

対策としてはWindows側で
`git config core.filemode false`
コマンドを打ってこの機能を無効にする模様

## ウソでしたｗ
上記のfilemodeはパーミッションの変更を検知するもので根本的解決に至りません
したがってもとに戻しておいてください

`git config core.filemode true`

### gitでパーミッションが変わる原因
linux環境で作成したシェルスクリプト（755）をwindowsでいじると発生(644)する模様

https://qiita.com/kakiuchis/items/ae33adb0bbd98d258432

Windowsさんさぁ…ｗ

こちらのコマンドでインデックス(add)されたファイルに実行権限を付与できます（755）
`git update-index --add --chmod=+x file.name`

あとはcommitしてpushすればシェルスクリプトファイルのパーミッション変更はされないはず