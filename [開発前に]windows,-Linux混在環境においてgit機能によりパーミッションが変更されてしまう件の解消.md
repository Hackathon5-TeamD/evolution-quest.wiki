# Gitの機能でパーミッションが強制的に変更されてしまう件
Linuxで作成したシェルスクリプトファイルのパーミッションに実行権限付与したもの（755）をwindowsでいじると`git add`した際に実行権限が外れて(644)しまいます。


対策としてはWindows側で
`git config core.filemode false`
コマンドを打ってこの機能を無効にする模様

## ウソでしたｗ
上記のfilemodeはパーミッションの変更を検知するもので根本的解決に至りません
したがってもとに戻しておいてください

`git config core.filemode true`

### gitでパーミッションが変わる原因
linux環境で作成したシェルスクリプトファイル（755）をwindowsでいじると発生(644)する模様

https://qiita.com/kakiuchis/items/ae33adb0bbd98d258432

Windowsさんさぁ…ｗ

こちらのコマンドでインデックス(add)されたファイルに実行権限を付与できます（755）
`git update-index --add --chmod=+x file.name`

あとはcommitしてpushすればパーミッションが644→755となったシェルスクリプトファイルが確認できます。