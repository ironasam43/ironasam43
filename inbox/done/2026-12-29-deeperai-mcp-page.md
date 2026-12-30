# DeeperAI「他のアプリからつなぐ（MCP）」の説明ページを作る

- 発生元: HQ（Dev/）・2026-12-29
- 関連: DeeperAI のチケット `2026-12-27-external-mcp-howto.md`（12-29 accepted）。その 2 枚目にあたる

## 背景

DeeperAI（macOS・build 258 以降）に「他のアプリからの接続を許可」の設定が入り、Claude Code などのアプリから MCP で DeeperAI のツリーを読めるようになった。DeeperAI のヘルプ（日本語・英語）は、詳しい説明とサンプルの置き場として次の URL を案内している。いまこの URL のページは無い。

- `https://ironasam43.github.io/ironasam43/deeperai/mcp`

12-29 に DeeperAI タブと HQ の両方で、Claude Code から実際につながることを確かめた（ツール 16 件・`get_tree` が通る）。

## 要求内容

1. `deeperai/mcp.md` を新しく作る（上の URL で開けるように。拡張子なしの URL で開けることは `deeperai/support` で確認済み）。
2. 中身の材料は `projects/DeeperAI/docs/external-mcp-howto.md`（**読むだけ。書き換えない**）。少なくとも次を載せる:
   - 前提（macOS だけ・build 258 以降・設定の場所・初回のフォルダ選択で `~/.kongming/mcp-descriptors/` を選ぶ・オフにすると接続情報が消える）
   - 接続情報ファイル `deeperai.json` の形と各項目の意味、**ポートとトークンを写さずファイルの場所を指定する理由**
   - Claude Code からつなぐ手順（`claude --mcp-config ~/.kongming/mcp-descriptors/deeperai.json` の 1 行。`-p` で流すときの `--allowedTools` と `--` の注意）
   - 使えるツールの表（読み取り 6・書き込み 6・手書き 4。書き込みは「AI にツリーの編集を許可する」がオンのときだけで、毎回確認画面が出ること）
3. 接続サンプルを 2 つ付ける。どちらも `deeperai.json` を読んで `url` と `Authorization` ヘッダーを取り出し、MCP の `initialize` → `tools/list` → `get_tree` を呼ぶ最小のもの:
   - Swift（macOS・追加のライブラリなしで動く形が望ましい）
   - Python（標準ライブラリだけ、または公式の `mcp` パッケージ。どちらにしたかをページに書く）
   - サンプルは実際に動かして通ることを確かめる（DeeperAI は /Applications の build 260 が起動中で、接続許可はオン）。**書き込み系のツールは呼ばない**
4. 日本語と英語の両方を載せる（1 ページに併記でも、`mcp.md` と英語ページの 2 枚でもよい。ヘルプの URL は 1 つなので、そのページから両方に行けること）。
5. 守ること:
   - **実際のトークンとポート番号をページ・サンプル・コミットに書かない**（例は `<TOKEN>`・`<PORT>` の伏せ字）
   - `dad.json`（ProjectDeck が書く別経路のファイル）は案内しない
   - `deeperai/support.md`（AI 向け資料）と `privacy.html` は今回触らない

## 完了条件

- `curl -s -o /dev/null -w "%{http_code}" https://ironasam43.github.io/ironasam43/deeperai/mcp` が 200（push して GitHub Pages に公開されたあと）
- 公開ページに上の 2・3・4 の内容が出ている
- Swift・Python のサンプルを実際に動かし、`get_tree` が返ったことを done の message に書く（実行したコマンドと、返ったルートの件数）
- `git grep` でトークン（`Bearer ` に続く実値）と実際のポート番号が 0 件
- ironasam43 には `docs/regression.md` がまだ無い。done の前に作り、`手段:` の行を決めておく（例: 公開中の既存ページ `deeperai/support`・`legal/eula` などが 200 を返すことを curl で確かめる）。done の message に `回帰:` の行を入れる
- done の message にコミットハッシュを書く（ビルド番号は無いプロジェクトなので不要）
