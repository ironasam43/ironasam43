---
title: "DeeperAI — Connecting via MCP"
---

# 他のアプリからつなぐ（MCP）
*Connecting to DeeperAI from Other Apps via MCP*

[English version below ↓](#connecting-to-deeperai-from-other-apps-via-mcp)

---

## 前提

- **macOS 版 DeeperAI だけの機能**（iOS 版には搭載されていません）。build 258 以降が必要です。
- **設定 → AI 設定** タブにある「他のアプリからの接続を許可」をオンにします（初期状態はオフ）。
  - 初めてオンにするとフォルダの選択画面が開くので、**`~/.kongming/mcp-descriptors/`** を選んでください（隠しフォルダです。無ければ「新規フォルダ」で作成してください）。
  - DeeperAI は起動のたびにそのフォルダへ `deeperai.json` を書き直します。
  - **オフにすると**、外部用のトークンを失効させ `deeperai.json` を削除します。接続情報が消えるため、再度オンにしたときは新しいトークンが発行されます。

---

## 接続情報ファイル（`~/.kongming/mcp-descriptors/deeperai.json`）

Claude Code などが読む標準の `mcpServers` 形式に、DeeperAI 側の管理用の項目を加えたものです。

```json
{
  "schemaVersion": 1,
  "pid": 12345,
  "startedAt": "2026-12-27T03:00:00Z",
  "mcpServers": {
    "DeeperAI": {
      "type": "http",
      "url": "http://127.0.0.1:<PORT>/mcp",
      "headers": { "Authorization": "Bearer <TOKEN>" }
    }
  }
}
```

| 項目 | 意味 |
|---|---|
| `schemaVersion` | このファイルの書式のバージョン |
| `pid` | 書き出した DeeperAI のプロセス番号。読む側が「書いたアプリがまだ動いているか」を確認するための目安です（サーバーはこの値で接続を弾きません） |
| `startedAt` | 書き出した DeeperAI が起動した時刻（ISO 8601） |
| `mcpServers.DeeperAI.type` | 接続方式。`http`（Streamable HTTP） |
| `mcpServers.DeeperAI.url` | 接続先。自分の Mac の中だけ（`127.0.0.1`）で待ち受けます。**ポート番号は起動のたびに変わります** |
| `mcpServers.DeeperAI.headers.Authorization` | 外部アプリ用のトークン。DeeperAI のチャット用とは別に発行され、**起動のたび・オン/オフのたびに変わります** |

**値を直接書かない理由:** ポート番号とトークンは DeeperAI を起動し直すたびに変わります。接続先のアプリにはファイルの場所を指定することで、常に最新の値を参照できます。

---

## Claude Code からつなぐ

### 対話で使う場合

```sh
claude --mcp-config ~/.kongming/mcp-descriptors/deeperai.json
```

### `-p` で 1 回だけプロンプトを流す場合

```sh
claude -p --mcp-config ~/.kongming/mcp-descriptors/deeperai.json \
  --allowedTools "mcp__DeeperAI__*" \
  -- "DeeperAI のツール一覧を表示して"
```

> **注意点が 2 つあります**
>
> 1. `--allowedTools "mcp__DeeperAI__*"` を付けないと、ツールの実行ごとに確認が入ります。
> 2. `--mcp-config` の後には必ず **`--`** を入れてから質問文を書いてください。`--`を入れないと、質問文が `--allowedTools` の値として読み取られてしまい、質問が実行されません。

### DeeperAI を起動し直したとき

ポートとトークンが変わるため、**Claude Code も起動し直して** `deeperai.json` を読み直してください。

---

## 使えるツール

ツール ID は `mcp__DeeperAI__<名前>` の形で使います。

### 読み取り（いつでも使えます）

| 名前 | 説明 |
|---|---|
| `get_tree` | ツリー全体を入れ子の JSON で返します（大きいので一部だけ取得するときは `search_nodes` / `get_subtree` を使ってください） |
| `get_subtree` | 指定したテーマとその下の全テーマを返します（テーマのフォルダの場所も含まれます） |
| `get_node` | 1 つのテーマの現在の値を返します（子は含みません） |
| `list_tags` | タグの一覧（名前・色・付いているテーマの数）を返します |
| `search_nodes` | タイトルか本文に文字列を含むテーマを検索します（根からの道筋付き・件数に上限があります） |
| `show_in_viewer` | 図や文書を DeeperAI のビューアに表示します |

### 書き込み（条件付き）

> **「AI にツリーの編集を許可する」がオンのときだけ使えます。** ツールが呼ばれるたびに DeeperAI の確認画面が表示されます。

| 名前 | 説明 |
|---|---|
| `add_node` | テーマを 1 つ追加します |
| `update_node` | テーマの項目を部分的に書き換えます |
| `delete_node` | テーマを削除します（取り消せません。子があるときは `recursive=true` が必要です） |
| `move_node` | テーマを別の親の下（または最上位）へ移します |
| `assign_tag` | テーマにタグを付けます（存在しないタグは作成されます） |
| `unassign_tag` | テーマからタグを外します |

### iPad の手書き（HandGate 連携）

HandGate の受信をオンにしているときだけ使えます。

| 名前 | 説明 |
|---|---|
| `look_at_handgate` | iPad の手書き盤面を画像で返します |
| `draw_on_handgate` | iPad の盤面に図を描き返します |
| `save_handgate_board` | 盤面を保存します |
| `show_handgate_in_viewer` | 盤面をビューアに大きく表示します |

---

## 接続サンプル

以下のサンプルはどちらも `deeperai.json` を読んで接続情報を取り出し、MCP の `initialize` → `notifications/initialized` → `tools/list` → `get_tree` を順に呼ぶ最小の例です。書き込み系のツールは呼びません。

### Swift（macOS 12+・追加ライブラリなし）

コンパイルして実行します。

```sh
swiftc deeperai_sample.swift -o deeperai_sample
./deeperai_sample
```

```swift
// deeperai_sample.swift
// macOS 12+ 向け。追加ライブラリは不要です。
// コンパイル: swiftc deeperai_sample.swift -o deeperai_sample
// 実行: ./deeperai_sample [~/.kongming/mcp-descriptors/deeperai.json]
import Foundation

// 1. deeperai.json を読む
let jsonPath: URL
if CommandLine.arguments.count > 1 {
    jsonPath = URL(fileURLWithPath: CommandLine.arguments[1])
} else {
    jsonPath = FileManager.default.homeDirectoryForCurrentUser
        .appendingPathComponent(".kongming/mcp-descriptors/deeperai.json")
}
let config  = try JSONSerialization.jsonObject(with: Data(contentsOf: jsonPath)) as! [String: Any]
let servers = config["mcpServers"] as! [String: Any]
let server  = servers["DeeperAI"]  as! [String: Any]
let mcpURL  = URL(string: server["url"] as! String)!
let headers = server["headers"]    as! [String: String]
let token   = headers["Authorization"]!

var sessionId: String? = nil

// 1 リクエストを同期送信
func callMCP(method: String, params: [String: Any]? = nil, isNotification: Bool = false) throws -> Any? {
    var body: [String: Any] = ["jsonrpc": "2.0", "method": method]
    if !isNotification { body["id"] = 1 }
    if let p = params   { body["params"] = p }

    var req = URLRequest(url: mcpURL, timeoutInterval: 10)
    req.httpMethod = "POST"
    req.setValue("application/json",                    forHTTPHeaderField: "Content-Type")
    req.setValue("application/json, text/event-stream", forHTTPHeaderField: "Accept")
    req.setValue(token,                                 forHTTPHeaderField: "Authorization")
    if let sid = sessionId { req.setValue(sid, forHTTPHeaderField: "Mcp-Session-Id") }
    req.httpBody = try JSONSerialization.data(withJSONObject: body)

    var result: Any? = nil
    var callError: Error? = nil
    let sem = DispatchSemaphore(value: 0)
    URLSession.shared.dataTask(with: req) { data, resp, err in
        defer { sem.signal() }
        if let err { callError = err; return }
        if let http = resp as? HTTPURLResponse, sessionId == nil {
            sessionId = http.value(forHTTPHeaderField: "Mcp-Session-Id")
        }
        guard let data, let text = String(data: data, encoding: .utf8) else { return }
        // SSE または plain JSON を解析
        for line in text.components(separatedBy: "\n") {
            let s = line.hasPrefix("data:") ? String(line.dropFirst(5)).trimmingCharacters(in: .whitespaces)
                                             : line.trimmingCharacters(in: .whitespaces)
            if s.hasPrefix("{"), let d = s.data(using: .utf8) {
                result = try? JSONSerialization.jsonObject(with: d)
                break
            }
        }
    }.resume()
    sem.wait()
    if let e = callError { throw e }
    return result
}

// 2. initialize
let initResp = try callMCP(method: "initialize", params: [
    "protocolVersion": "2024-11-05",
    "clientInfo": ["name": "sample", "version": "1.0"],
    "capabilities": [:],
]) as! [String: Any]
let serverInfo = (initResp["result"] as! [String: Any])["serverInfo"]!
print("initialize OK, server:", serverInfo)

// 3. notifications/initialized（応答なし）
_ = try callMCP(method: "notifications/initialized", isNotification: true)

// 4. tools/list
let tlResp = try callMCP(method: "tools/list") as! [String: Any]
let tools  = ((tlResp["result"] as! [String: Any])["tools"] as! [[String: Any]])
print("tools/list OK: \(tools.count) tools")

// 5. get_tree（書き込み系は呼びません）
let treeResp = try callMCP(method: "tools/call", params: ["name": "get_tree", "arguments": [:]]) as! [String: Any]
let content  = ((treeResp["result"] as! [String: Any])["content"] as! [[String: Any]])
print("get_tree OK: \(content.count) content block(s)")
```

### Python（標準ライブラリのみ）

追加パッケージのインストールは不要です。

```sh
python3 deeperai_sample.py
```

```python
#!/usr/bin/env python3
"""
deeperai_sample.py — DeeperAI MCP 接続サンプル
標準ライブラリのみ使用（追加パッケージは不要）。
使い方: python3 deeperai_sample.py [~/.kongming/mcp-descriptors/deeperai.json]
"""
import json, sys, urllib.request
from pathlib import Path

# 1. deeperai.json を読む
json_path = Path(sys.argv[1]) if len(sys.argv) > 1 else \
            Path.home() / ".kongming/mcp-descriptors/deeperai.json"
config = json.loads(json_path.read_text())
server = config["mcpServers"]["DeeperAI"]
url    = server["url"]
token  = server["headers"]["Authorization"]

session_id = None

def call(method, params=None, is_notification=False):
    global session_id
    body = {"jsonrpc": "2.0", "method": method}
    if not is_notification:
        body["id"] = 1
    if params is not None:
        body["params"] = params

    req = urllib.request.Request(
        url,
        data=json.dumps(body).encode(),
        headers={
            "Content-Type": "application/json",
            "Accept":       "application/json, text/event-stream",
            "Authorization": token,
            **({"Mcp-Session-Id": session_id} if session_id else {}),
        },
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=10) as resp:
        if not session_id:
            session_id = resp.getheader("Mcp-Session-Id")
        raw = resp.read().decode()

    # SSE または plain JSON を解析
    for line in raw.splitlines():
        if line.startswith("data:"):
            return json.loads(line[5:].strip())
    if raw.strip():
        return json.loads(raw)
    return None

# 2. initialize
init = call("initialize", {
    "protocolVersion": "2024-11-05",
    "clientInfo": {"name": "sample", "version": "1.0"},
    "capabilities": {},
})
print("initialize OK, server:", init["result"]["serverInfo"])

# 3. notifications/initialized（通知・応答なし）
call("notifications/initialized", is_notification=True)

# 4. tools/list
tlist = call("tools/list")
names = [t["name"] for t in tlist["result"]["tools"]]
print(f"tools/list OK: {len(names)} tools")

# 5. get_tree（書き込み系は呼びません）
tree = call("tools/call", {"name": "get_tree", "arguments": {}})
content = tree["result"]["content"]
print(f"get_tree OK: {len(content)} content block(s)")
```

---

---

# Connecting to DeeperAI from Other Apps via MCP

[日本語はこちら ↑](#他のアプリからつなぐmcp)

---

## Requirements

- **macOS only** — this feature is not available on iOS. Build 258 or later is required.
- In DeeperAI, go to **Settings → AI Settings** and turn on "Allow connections from other apps" (off by default).
  - The first time you enable it, a folder picker will open. Choose **`~/.kongming/mcp-descriptors/`** (a hidden folder; create it if it doesn't exist).
  - DeeperAI writes `deeperai.json` to that folder every time it launches.
  - **Turning it off** invalidates the external token and deletes `deeperai.json`. A new token is issued the next time you turn it on.

---

## Connection file (`~/.kongming/mcp-descriptors/deeperai.json`)

The file uses the standard `mcpServers` format (compatible with Claude Code's `--mcp-config`) plus a few DeeperAI-managed fields.

```json
{
  "schemaVersion": 1,
  "pid": 12345,
  "startedAt": "2026-12-27T03:00:00Z",
  "mcpServers": {
    "DeeperAI": {
      "type": "http",
      "url": "http://127.0.0.1:<PORT>/mcp",
      "headers": { "Authorization": "Bearer <TOKEN>" }
    }
  }
}
```

| Field | Description |
|---|---|
| `schemaVersion` | Version of this file's format |
| `pid` | Process ID of the DeeperAI instance that wrote this file (informational; the server does not enforce it) |
| `startedAt` | ISO 8601 timestamp of when DeeperAI started |
| `mcpServers.DeeperAI.type` | Transport type: `http` (Streamable HTTP) |
| `mcpServers.DeeperAI.url` | Local loopback address. **The port number changes every time DeeperAI starts** |
| `mcpServers.DeeperAI.headers.Authorization` | External token, separate from the in-app chat token. **Changes every time DeeperAI starts or the setting is toggled** |

**Why point to the file instead of copying the values:** The port and token change every time DeeperAI restarts. By pointing client apps at the file path, they always pick up the current values.

---

## Connecting from Claude Code

### Interactive session

```sh
claude --mcp-config ~/.kongming/mcp-descriptors/deeperai.json
```

### Single-shot prompt with `-p`

```sh
claude -p --mcp-config ~/.kongming/mcp-descriptors/deeperai.json \
  --allowedTools "mcp__DeeperAI__*" \
  -- "List the DeeperAI tools"
```

> **Two things to remember:**
>
> 1. Add `--allowedTools "mcp__DeeperAI__*"` so Claude Code doesn't prompt for confirmation on every tool call.
> 2. Put `--` **before** your prompt text. Without it, `--allowedTools` will consume the prompt as its argument value and nothing will run.

### After restarting DeeperAI

The port and token change, so **restart Claude Code too** so it re-reads `deeperai.json`.

---

## Available tools

Tool IDs take the form `mcp__DeeperAI__<name>`.

### Read-only (always available)

| Name | Description |
|---|---|
| `get_tree` | Returns the full tree as nested JSON (can be large; use `search_nodes` / `get_subtree` for a subset) |
| `get_subtree` | Returns a theme and all its descendants, including folder paths |
| `get_node` | Returns the current values of one theme (no children) |
| `list_tags` | Returns all tags with name, colour, and usage count |
| `search_nodes` | Searches theme titles and bodies for a string (includes breadcrumb path; results are capped) |
| `show_in_viewer` | Displays a document or diagram in DeeperAI's viewer |

### Write (conditional)

> **Requires "Allow AI to edit the tree" to be enabled.** DeeperAI shows a confirmation dialog on every write-tool call.

| Name | Description |
|---|---|
| `add_node` | Adds a new theme |
| `update_node` | Partially updates a theme's fields |
| `delete_node` | Deletes a theme (irreversible; pass `recursive=true` if it has children) |
| `move_node` | Moves a theme under a different parent (or to the top level) |
| `assign_tag` | Assigns a tag to a theme (creates the tag if it doesn't exist) |
| `unassign_tag` | Removes a tag from a theme |

### iPad handwriting (HandGate integration)

Available only when HandGate receiving is enabled.

| Name | Description |
|---|---|
| `look_at_handgate` | Returns the iPad handwriting board as an image |
| `draw_on_handgate` | Draws shapes or text back onto the board |
| `save_handgate_board` | Saves the current board |
| `show_handgate_in_viewer` | Displays the board full-size in the viewer |

---

## Code samples

Both samples read `deeperai.json`, then call `initialize` → `notifications/initialized` → `tools/list` → `get_tree`. No write tools are called.

### Swift (macOS 12+, no additional libraries)

```sh
swiftc deeperai_sample.swift -o deeperai_sample
./deeperai_sample
```

```swift
// deeperai_sample.swift
// macOS 12+. No additional libraries required.
// Compile: swiftc deeperai_sample.swift -o deeperai_sample
// Run:     ./deeperai_sample [~/.kongming/mcp-descriptors/deeperai.json]
import Foundation

// 1. Read deeperai.json
let jsonPath: URL
if CommandLine.arguments.count > 1 {
    jsonPath = URL(fileURLWithPath: CommandLine.arguments[1])
} else {
    jsonPath = FileManager.default.homeDirectoryForCurrentUser
        .appendingPathComponent(".kongming/mcp-descriptors/deeperai.json")
}
let config  = try JSONSerialization.jsonObject(with: Data(contentsOf: jsonPath)) as! [String: Any]
let servers = config["mcpServers"] as! [String: Any]
let server  = servers["DeeperAI"]  as! [String: Any]
let mcpURL  = URL(string: server["url"] as! String)!
let headers = server["headers"]    as! [String: String]
let token   = headers["Authorization"]!

var sessionId: String? = nil

// Send one synchronous request
func callMCP(method: String, params: [String: Any]? = nil, isNotification: Bool = false) throws -> Any? {
    var body: [String: Any] = ["jsonrpc": "2.0", "method": method]
    if !isNotification { body["id"] = 1 }
    if let p = params   { body["params"] = p }

    var req = URLRequest(url: mcpURL, timeoutInterval: 10)
    req.httpMethod = "POST"
    req.setValue("application/json",                    forHTTPHeaderField: "Content-Type")
    req.setValue("application/json, text/event-stream", forHTTPHeaderField: "Accept")
    req.setValue(token,                                 forHTTPHeaderField: "Authorization")
    if let sid = sessionId { req.setValue(sid, forHTTPHeaderField: "Mcp-Session-Id") }
    req.httpBody = try JSONSerialization.data(withJSONObject: body)

    var result: Any? = nil
    var callError: Error? = nil
    let sem = DispatchSemaphore(value: 0)
    URLSession.shared.dataTask(with: req) { data, resp, err in
        defer { sem.signal() }
        if let err { callError = err; return }
        if let http = resp as? HTTPURLResponse, sessionId == nil {
            sessionId = http.value(forHTTPHeaderField: "Mcp-Session-Id")
        }
        guard let data, let text = String(data: data, encoding: .utf8) else { return }
        // Parse SSE or plain JSON
        for line in text.components(separatedBy: "\n") {
            let s = line.hasPrefix("data:") ? String(line.dropFirst(5)).trimmingCharacters(in: .whitespaces)
                                             : line.trimmingCharacters(in: .whitespaces)
            if s.hasPrefix("{"), let d = s.data(using: .utf8) {
                result = try? JSONSerialization.jsonObject(with: d)
                break
            }
        }
    }.resume()
    sem.wait()
    if let e = callError { throw e }
    return result
}

// 2. initialize
let initResp = try callMCP(method: "initialize", params: [
    "protocolVersion": "2024-11-05",
    "clientInfo": ["name": "sample", "version": "1.0"],
    "capabilities": [:],
]) as! [String: Any]
print("initialize OK, server:", (initResp["result"] as! [String: Any])["serverInfo"]!)

// 3. notifications/initialized (no response)
_ = try callMCP(method: "notifications/initialized", isNotification: true)

// 4. tools/list
let tlResp = try callMCP(method: "tools/list") as! [String: Any]
let tools  = ((tlResp["result"] as! [String: Any])["tools"] as! [[String: Any]])
print("tools/list OK: \(tools.count) tools")

// 5. get_tree (no write tools called)
let treeResp = try callMCP(method: "tools/call",
                            params: ["name": "get_tree", "arguments": [:]]) as! [String: Any]
let content  = ((treeResp["result"] as! [String: Any])["content"] as! [[String: Any]])
print("get_tree OK: \(content.count) content block(s)")
```

### Python (standard library only)

No additional packages required.

```sh
python3 deeperai_sample.py
```

```python
#!/usr/bin/env python3
"""
deeperai_sample.py — DeeperAI MCP connection sample
Uses Python standard library only — no additional packages required.
Usage: python3 deeperai_sample.py [~/.kongming/mcp-descriptors/deeperai.json]
"""
import json, sys, urllib.request
from pathlib import Path

# 1. Read deeperai.json
json_path = Path(sys.argv[1]) if len(sys.argv) > 1 else \
            Path.home() / ".kongming/mcp-descriptors/deeperai.json"
config = json.loads(json_path.read_text())
server = config["mcpServers"]["DeeperAI"]
url    = server["url"]
token  = server["headers"]["Authorization"]

session_id = None

def call(method, params=None, is_notification=False):
    global session_id
    body = {"jsonrpc": "2.0", "method": method}
    if not is_notification:
        body["id"] = 1
    if params is not None:
        body["params"] = params

    req = urllib.request.Request(
        url,
        data=json.dumps(body).encode(),
        headers={
            "Content-Type": "application/json",
            "Accept":       "application/json, text/event-stream",
            "Authorization": token,
            **({"Mcp-Session-Id": session_id} if session_id else {}),
        },
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=10) as resp:
        if not session_id:
            session_id = resp.getheader("Mcp-Session-Id")
        raw = resp.read().decode()

    # Parse SSE or plain JSON
    for line in raw.splitlines():
        if line.startswith("data:"):
            return json.loads(line[5:].strip())
    if raw.strip():
        return json.loads(raw)
    return None

# 2. initialize
init = call("initialize", {
    "protocolVersion": "2024-11-05",
    "clientInfo": {"name": "sample", "version": "1.0"},
    "capabilities": {},
})
print("initialize OK, server:", init["result"]["serverInfo"])

# 3. notifications/initialized (notification, no response)
call("notifications/initialized", is_notification=True)

# 4. tools/list
tlist = call("tools/list")
names = [t["name"] for t in tlist["result"]["tools"]]
print(f"tools/list OK: {len(names)} tools")

# 5. get_tree (no write tools called)
tree = call("tools/call", {"name": "get_tree", "arguments": {}})
content = tree["result"]["content"]
print(f"get_tree OK: {len(content)} content block(s)")
```
