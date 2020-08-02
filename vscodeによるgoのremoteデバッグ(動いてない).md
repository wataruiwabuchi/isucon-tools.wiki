# 参考
https://github.com/golang/vscode-go/blob/master/docs/debugging.md  
ここに書いてあることを頑張って守ったら動いた

# 注意点
古いisuconだとgoのversionが古いので各種ツールがインストールできないことがある  
その場合はgoのupdateを検討する  
ansibleだと`/home/isucon/xbuild/go-install -f 1.9 /home/isucon/local/go`こんな感じでinstallしていることがあるのでここのversionを変更する

# 手順
サーバ側で実行するコマンド(isucon7の予選の場合)
```
ISUBATA_DB_HOST=localhost ISUBATA_DB_USER=isucon  ISUBATA_DB_PASSWORD=isucon ../../bin/dlv debug --headless --listen=:2345 --log --api-version=2 --continue --accept-multiclient  
```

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