# goのモジュール
depからgo modへの切り替えはそれほど難しくない  
体感go modのほうが初心者に優しい  
https://qiita.com/mumoshu/items/0d2f2a13c6e9fc8da2a4#%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A9%E3%82%8C%E4%BD%BF%E3%81%A3%E3%81%9F%E3%82%89%E3%81%84%E3%82%93%E3%81%A0%E3%82%8D%E3%81%86

## go modの導入
以下のコマンドを実行してからbuildするだけでも割と動く
```
go mod init <リポジトリ名>  
```

# redis
goに限らずだがシリアライズ(直列化)して使用する  
https://qiita.com/delphinus/items/67a796cb7876132a1ec0