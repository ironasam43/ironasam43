# ironasam43 回帰確認

手段: curl で GitHub Pages の公開ページ（deeperai/support・deeperai/mcp・legal/eula）が HTTP 200 を返すことを確認する

## 手順

```sh
bash -c '
  for path in deeperai/support deeperai/mcp legal/eula; do
    code=$(curl -s -o /dev/null -w "%{http_code}" "https://ironasam43.github.io/ironasam43/$path")
    echo "$code $path"
  done
'
```

すべてのパスで 200 が返れば合格。
