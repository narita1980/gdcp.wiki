Welcome to the gdcp wiki!

# 使い方

1. 「Step 1: Turn on the Drive API」 を実行し、credentials.jsonを作成する

https://developers.google.com/drive/api/v3/quickstart/java

2. resourcesフォルダを作成し、credentials.jsonを格納する
```
mkdir gdcp/src/main/resources
mv credentials.json gdcp/src/main/resources
```

3. 初回のみログファイルを作成する
```
touch gdcp/result.tsv
```

4. 以下コマンドを実行する

```
cd gdcp
sh gdcp <<コピー元フォルダID>> <<コピー先フォルダID>>
```
