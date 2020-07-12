# 参考
https://github.com/golang/vscode-go/blob/master/docs/debugging.md  
ここに書いてあることを頑張って守ったら動いた

# 注意点
古いisuconだとgoのversionが古いので各種ツールがインストールできないことがある  
その場合はgoのupdateを検討する  
ansibleだと`/home/isucon/xbuild/go-install -f 1.9 /home/isucon/local/go`こんな感じでinstallしていることがあるのでここのversionを変更する

launch.json(isucon7の予選の場合)
```
{
    "name": "Launch remote",
    "type": "go",
    "request": "attach",
    "mode": "remote",
    "remotePath": "${workspaceFolder}/src/isubata/app.go",
    "port": 2345,
    "host": "34.71.164.238", // デバッグしたいアプリが動いているサーバのip
    "cwd": "${workspaceFolder}/src/isubata/app.go",
}
```