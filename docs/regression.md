# ironasam43 回帰確認

## 手段: GitHub Pages で公開中のページが HTTP 200 を返すことを curl で確認する

```sh
bash -c '
  for path in deeperai/support deeperai/mcp legal/eula; do
    code=$(curl -s -o /dev/null -w "%{http_code}" "https://ironasam43.github.io/ironasam43/$path")
    echo "$code $path"
  done
'
```

すべてのパスで 200 が返れば合格。
