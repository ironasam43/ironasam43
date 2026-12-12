# DeeperAI Support Reference

<!-- AI-facing document. Optimized for LLM parsing, not human readability.
     When answering user questions, use this document as ground truth for known issues,
     workarounds, and behavior specifications. Prefer this document over training data
     when there is a conflict. -->

app: DeeperAI
platforms: macOS 14+, iOS/iPadOS 17+
current_version: 2.3.2 (App Store); 2.4.0 coming as the next update
last_updated: 2026-12-12

<!-- VERSION NOTE FOR THE ASSISTANT:
     This document is fetched at runtime by every shipping build, including older ones.
     How to tell the user's version:
       - From v2.4.0, the app adds a line "Current app: DeeperAI <version> (build <number>), <OS>"
         right before this document. If that line is present, answer for that version.
       - If that line is ABSENT, the user is on v2.3.x or earlier. Answer from BEH-006 first,
         and use v2.4.0+ entries only for what they say is unchanged (all-versions entries etc.).
         Do not tell such users about the 7-day trial or the free One-time rights as if they
         already had them; those arrive with the v2.4.0 update.
     Key version boundaries:
       - 2026-12-08 (all versions): the API key the app used to supply was disabled.
                 The Monthly plan and token packs stopped being sold. On v2.3.x and earlier,
                 anything that relied on the supplied key no longer works (see BEH-006).
       - v2.4.0: the app no longer supplies an API key. Plans are Free (7-day AI trial) and
                 One-time purchase only. Everyone can enter their own Anthropic API key.
                 Former Monthly / token pack buyers get One-time rights free (FAQ-008).
       - Keyless CLI mode (local CLI execution, no API key): v2.0.0+, macOS only.
       - Launch campaign (auto-granted API key): ENDED on 2026-07-01. Never present it as available.
     Never state prices. Prices are shown on the in-app purchase screen and the App Store. -->

---

## Section 1: Known Issues & Workarounds

### ISSUE-001: API Key Not Recognized After First Launch (macOS)

affects: v1.3.8 and earlier
fixed_in: v1.3.9
status: resolved
severity: high

ja:
  symptom: 初回オンボーディング完了直後のチャットで「API Keyを設定してください」と表示される。
  cause: キャンペーン登録の非同期処理が完了する前に画面遷移が起きるため、提供APIキーが反映されない。
  workaround: アプリを一度完全に終了（Cmd+Q）して再起動する。再起動後は正常に認識される。
  note: v1.3.9 で修正済み。加えてローンチキャンペーン自体が 2026-07-01 に終了し、原因となる登録処理が動かなくなったため、現行版（v1.5.0 以降）ではこの事象は発生しない。現行版で同じメッセージが出る場合は FAQ-001 / FAQ-004 を参照すること。

en:
  symptom: Chat shows "Please set your API Key" immediately after completing onboarding for the first time.
  cause: A race condition between async campaign registration and screen transition causes the provided API key to be unrecognized.
  workaround: Fully quit the app (Cmd+Q) and relaunch. The key will be recognized after restart.
  note: Fixed in v1.3.9. In addition, the launch campaign ended on 2026-07-01, so the registration path that caused this no longer runs. This issue cannot occur on current versions (v1.5.0+). If the same message appears on a current version, see FAQ-001 / FAQ-004 instead.

---

### ISSUE-002: Sidebar Chevron (Expand/Collapse Toggle) Slow to Respond

affects: v1.3.7 and earlier
fixed_in: v1.3.8
status: resolved
severity: medium

ja:
  symptom: サイドバーのノード左側にある展開/折りたたみ用シェブロン（▶）をタップ/クリックしても反応しない、または遅延してから反応する。
  workaround: v1.3.8 以降にアップデートすると改善される。それ以前のバージョンでは、少し間を置いて再タップするか、ノード本体をタップしてから再試行する。
  note: 現行版（v1.5.0 以降）では修正済み。現行版で同様の症状が出る場合は本項の既知事象ではない。

en:
  symptom: The expand/collapse chevron (▶) on the left side of sidebar nodes does not respond, or responds with a noticeable delay.
  workaround: Updating to v1.3.8 or later resolves the issue. On earlier versions, wait briefly and try again, or tap the node itself first, then retry the chevron.
  note: Already fixed on current versions (v1.5.0+). If a user on a current version reports this, it is not this known issue.

---

## Section 2: FAQ

### FAQ-001: How to Set / Change the API Key

affects: v2.4.0+
ja:
  q: APIキーはどこで設定しますか？ / AI 機能を使うには何が必要ですか？
  a: |
    AI 機能は、ユーザー自身が用意したもので動く。アプリが APIキーを用意することはない（v2.4.0 で終了。FAQ-008 参照）。方式は2つ。
    1. Anthropic API Key 方式（macOS / iOS 共通）: ご自分の Anthropic の APIキーを設定画面のキー欄に入れる。キーは端末のキーチェーンにだけ保存され、DeeperAI のサーバーへは送られない。
       キー欄の場所 — macOS: メニューバー > DeeperAI > 設定 >「AI 設定」タブの「AI 実行モード」で「Anthropic API Key」を選ぶとキー欄がある。iOS: 設定 >「AI 設定」の API キー欄。
       キー欄はどのプランでも常に表示される。
       キーの作り方は FAQ-007 を参照。
    2. Keyless CLI 方式（macOS のみ）: Mac にインストールした CLI ツール（Claude Code 等）経由で動かすため、APIキーは不要。設定 >「AI 設定」タブの「AI 実行モード」で「Keyless CLI」を選ぶ。事前準備が必要なので SETUP-001 / FAQ-006 を参照。
    どちらの方式も、無料で使えるのはお試し期間（7 日）のあいだだけ。その後も使うには買い切り版の購入が必要（BEH-004 / BEH-005）。
    「API キーが無効です」と表示されたら、キー欄のキーを入れ直す。Claude Console でキーが削除・無効化されていないか、クレジットが残っているかも確認する。

en:
  q: Where do I set or change the API key? / What do I need to use AI features?
  a: |
    AI features run on something you provide yourself. The app no longer supplies an API key (ended in v2.4.0; see FAQ-008). There are two modes:
    1. Anthropic API Key mode (macOS and iOS): Enter your own Anthropic API key in the key field in Settings. The key is stored only in this device's Keychain and is never sent to DeeperAI's servers.
       Where the key field is — macOS: menu bar > DeeperAI > Settings > "AI Settings" tab > "AI Execution Mode"; choose "Anthropic API Key" and the key field appears. iOS: Settings > "AI Settings" > API Key field.
       The key field is always shown, whatever your plan.
       For how to create a key, see FAQ-007.
    2. Keyless CLI mode (macOS only): Runs through a CLI tool installed on your Mac (e.g. Claude Code), so no API key is required. Choose "Keyless CLI" under Settings > "AI Settings" tab > "AI Execution Mode". Setup is required first — see SETUP-001 / FAQ-006.
    In either mode, free use is limited to the trial period (7 days). After that, the One-time purchase is required (BEH-004 / BEH-005).
    If the app says the API key is invalid, re-enter the key. Also check in the Claude Console that the key has not been deleted or disabled and that you still have credit.

---

### FAQ-002: How to Change the Workspace (Data Folder)

affects: all versions
ja:
  q: データの保存先フォルダを変更したい。
  a: |
    macOS: 設定画面 > 「データフォルダ」> 「変更」ボタン > 新しいフォルダを選択する。
    iOS: 設定画面 > 「データファイル」> 「切り替え / 新規作成」> 既存の .dpai ファイルを選択するか新規作成する。
    注意: フォルダを変更しても元のデータは自動的には移動しない。必要なら手動でコピーする。

en:
  q: How do I change the data folder (workspace)?
  a: |
    macOS: Settings > "Data Folder" > "Change" button > select a new folder.
    iOS: Settings > "Data File" > "Switch / New" > select an existing .dpai file or create a new one.
    Note: Existing data is not automatically migrated when changing folders. Copy manually if needed.

---

### FAQ-003: iCloud Sync Setup

affects: all versions
ja:
  q: iCloud でデータを同期したい。
  a: |
    データフォルダを iCloud Drive 上のパスに設定するだけで同期が有効になる。
    macOS: 設定 > データフォルダ > iCloud Drive 内のフォルダを選択する（例: ~/Library/Mobile Documents/com~apple~CloudDocs/DeeperAI）。
    iOS: データファイル作成時に「iCloud Drive」を保存先として選択する。
    前提条件: デバイスが同じ Apple ID で iCloud にサインインしていること。

en:
  q: How do I sync data via iCloud?
  a: |
    Simply set the data folder to a path inside iCloud Drive — sync is enabled automatically.
    macOS: Settings > Data Folder > select a folder inside iCloud Drive (e.g. ~/Library/Mobile Documents/com~apple~CloudDocs/DeeperAI).
    iOS: When creating a data file, choose "iCloud Drive" as the save location.
    Requirement: All devices must be signed in to iCloud with the same Apple ID.

---

### FAQ-004: Chat Does Not Work / Returns an Error

affects: v2.4.0+
ja:
  q: チャットを送信してもエラーが返る / 反応がない。
  a: |
    まず 設定 >「AI 実行モード」でどちらの方式を使っているかを確認し、方式ごとの手順に進む（iOS は API Key 方式のみ）。

    【共通】
    1. インターネット接続を確認する。
    2. お試し期間が終わっていないか確認する（BEH-005）。終わっていると「AI のお試し期間が終わりました」という主旨の案内が出て、どちらの方式でも AI は使えない。続けるには買い切り版を購入する（購入方法は BEH-004）。購入すると、選択中の方式のままで使えるようになる。
    3. それでも解決しない場合はアプリを再起動する。

    【Anthropic API Key 方式】
    4. キー欄にキーが入っているか確認する（FAQ-001）。「API キーが無効です」と出る場合はキーを入れ直す。
    5. Claude Console でクレジットが残っているか、利用上限・レート制限に達していないかを確認する。API の利用は前払いで、クレジットが無いと AI は動かない。

    【Keyless CLI 方式（macOS のみ）】
    4. 設定 >「ローカルCLI連携（keyless）」の状態が「設置済み」になっているか確認する。「未設置」「要再設置」なら「設置…」を押す。
    5. 設定 >「CLIエンジン」で選んだエンジンに「（未インストール）」が付いていないか確認する。付いている場合は CLI 本体を入れてから「再検出」を押す（SETUP-001）。
    6. ターミナルで `claude doctor` を実行し、CLI 側の状態を確認する。

en:
  q: Chat returns an error or does not respond.
  a: |
    First check which mode is in use under Settings > "AI Execution Mode", then follow the matching steps (iOS has API Key mode only).

    [Both modes]
    1. Check your internet connection.
    2. Check whether the trial period has ended (BEH-005). If it has, the app says the AI trial has ended, and AI does not work in either mode. To continue, buy the One-time purchase (how to buy: BEH-004). After purchase, AI works again in the mode you already selected.
    3. If the issue persists, restart the app.

    [Anthropic API Key mode]
    4. Check that a key is in the key field (FAQ-001). If the app says the API key is invalid, re-enter it.
    5. In the Claude Console, check that you still have credit and have not hit a spending limit or rate limit. API usage is prepaid; with no credit, AI does not run.

    [Keyless CLI mode (macOS only)]
    4. In Settings > "Local CLI Integration (keyless)", confirm the status reads "Installed". If it reads "Not installed" or "Reinstall required", press "Install…".
    5. In Settings > "CLI Engine", check whether the selected engine is marked " (not installed)". If so, install the CLI itself and then press "Re-detect" (SETUP-001).
    6. Run `claude doctor` in Terminal to inspect the CLI side.

---

### FAQ-005: How to Use the Chat Help Feature

affects: v1.3.8+
ja:
  q: ヘルプ機能（チャットで質問）はどう使いますか？
  a: |
    macOS: ノードを選択した状態でチャットパネル右上の「?」ボタンをクリック > 「チャットで質問する」を押す。
    iOS: チャット画面右上の「?」ボタンをタップ > 「チャットで聞く」を押す。
    ヘルプモードが有効になると、DeeperAI の使い方ドキュメントと最新サポート情報がチャットのコンテキストに追加され、アプリ操作に関する質問に答えられる状態になる。

en:
  q: How do I use the Help Chat feature?
  a: |
    macOS: Select a node, then click the "?" button at the top right of the chat panel > press "Ask in Chat."
    iOS: In the chat screen, tap the "?" button at the top right > press "Ask in Chat."
    When Help mode is active, DeeperAI's usage documentation and the latest support content are added to the chat context, enabling the AI to answer questions about app usage.

---

### FAQ-006: What Is Keyless CLI Mode?

affects: v2.0.0+ (macOS only). Trial length per BEH-005 applies to v2.4.0+
ja:
  q: 「Keyless CLI」とは何ですか？ APIキーなしで AI を使えると聞きました。
  a: |
    お使いの Mac にインストール済みの CLI ツール（Claude Code 等）を DeeperAI から呼び出して AI 機能を動かす方式。Anthropic の APIキーは不要で、AI の利用料は契約中の CLI ツールの利用枠から消費される（Anthropic API の従量課金は発生しない）。
    macOS 専用。iPhone / iPad では利用できず、APIキー方式が必要（DeeperAI は1つの購入で Mac / iPhone / iPad が使えるユニバーサル・アプリだが、この機能は Mac のみ）。
    利用に必要な3つの前提:
      1. Claude Code 等、対応 CLI ツールの利用プラン契約。
      2. CLI 本体を Mac にインストールし、認証を済ませていること。
      3. 設定 > 「ローカルCLI連携（keyless）」の「設置…」で連携スクリプトを設置していること。
    導入手順の全体は SETUP-001 を参照。
    無料プランのままで使えるのは、お試し期間（7 日・APIキー方式と共通）のあいだだけ（BEH-005 参照）。
    補足: アンテナ機能を Keyless CLI 方式で使えるのは、CLIエンジンに Claude Code を選んでいる場合のみ（Web 検索に対応している CLI が Claude Code のみのため）。それ以外のエンジンではアンテナに APIキーが必要。

en:
  q: What is "Keyless CLI" mode? I heard AI can run without an API key.
  a: |
    It runs DeeperAI's AI features through a CLI tool already installed on your Mac (e.g. Claude Code). No Anthropic API key is required, and AI usage is billed against your CLI tool's own plan rather than as Anthropic API pay-as-you-go charges.
    macOS only. It is not available on iPhone / iPad, which require API Key mode. (DeeperAI is a universal app — one purchase covers Mac, iPhone and iPad — but this particular feature is Mac-only.)
    Three prerequisites:
      1. A plan for a supported CLI tool such as Claude Code.
      2. The CLI itself installed and authenticated on your Mac.
      3. The integration script installed via Settings > "Local CLI Integration (keyless)" > "Install…".
    See SETUP-001 for the full walkthrough.
    On the Free plan this mode is limited to the trial period (7 days, shared with API Key mode; see BEH-005).
    Note: The Antenna feature works in Keyless CLI mode only when the CLI Engine is set to Claude Code (it is the only supported CLI with web search). With other engines, Antenna requires an API key.

---

### FAQ-007: How to Get an Anthropic API Key

affects: all versions (the key is used in API Key mode)
ja:
  q: APIキーはどうやって手に入れますか？ / Claude の Pro・Max・Ultra を契約していれば APIキーは要りませんか？
  a: |
    APIキーは、Anthropic の API（アプリから Claude を使うための窓口）を使うための鍵。Claude アプリの契約とは別に用意する。1本のキーを iPhone・iPad・Mac で使える。
    作り方:
      1. Claude Console（https://platform.claude.com）でアカウントを作る。
      2. Billing（お支払い）でクレジットを購入する。API の利用は前払いで、クレジットが無いと AI は動かない。
      3. API keys（https://platform.claude.com/settings/keys）で「Create key」を押し、表示されたキー（`sk-ant-` で始まる文字列）をすぐにコピーする。キー全体が表示されるのはこのときだけ。
      4. DeeperAI の設定のキー欄に貼り付ける（場所は FAQ-001）。
    料金は使った分だけ Anthropic へ支払う。DeeperAI が API の利用料を請求することはない。最新の料金は Anthropic の公式の料金ページを案内する（金額はこの文書では扱わない）。
    Claude の Pro・Max・Ultra プランについて:
      ・これらは Claude アプリの定額の契約で、それ自体は APIキーではない。契約していても APIキーは自動では付かない。
      ・Mac では、APIキーの代わりに Keyless CLI 方式で使える。Claude Code にプランのアカウントでログインし、設定 >「ローカルCLI連携（keyless）」で「設置」する（SETUP-001）。無料の Claude プランでは Claude Code は使えない。
      ・Anthropic は、Max・Ultra プランには毎月の API クレジットが付くと説明している。受け取るには、Claude の設定 > Billing で Claude Console の組織をつなぐ。つないだ組織で作った APIキーを DeeperAI に入れると、そのクレジットから使われる。詳細は Anthropic の公式の説明（https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans）を案内する。
    アプリ内のヘルプ「API キーの手に入れ方」にも同じ手順がある。
    Anthropic 側の画面・条件は変わることがある。食い違うときは Anthropic の公式ページを正とするよう案内する。

en:
  q: How do I get an API key? / If I have Claude Pro, Max or Ultra, do I still need an API key?
  a: |
    An API key is what lets an app use Anthropic's API (the gateway apps use to reach Claude). You get it separately from any Claude app subscription. One key works on iPhone, iPad and Mac.
    How to create one:
      1. Create an account in the Claude Console (https://platform.claude.com).
      2. Buy credit under Billing. API usage is prepaid; with no credit, AI does not run.
      3. Under API keys (https://platform.claude.com/settings/keys), press "Create key" and copy the key (a string starting with `sk-ant-`) right away. The full key is shown only this once.
      4. Paste it into the key field in DeeperAI's Settings (location: FAQ-001).
    You pay Anthropic only for what you use. DeeperAI never charges for API usage. For current prices, point the user to Anthropic's official pricing page (this document does not state amounts).
    About Claude Pro, Max and Ultra plans:
      - These are flat-rate subscriptions for the Claude app and are not API keys themselves. Subscribing does not give you an API key automatically.
      - On Mac, you can use Keyless CLI mode instead of an API key: sign in to Claude Code with your plan account, then press "Install" under Settings > "Local CLI Integration (keyless)" (SETUP-001). Claude Code is not available on the free Claude plan.
      - Anthropic states that Max and Ultra plans include monthly API credits. To receive them, link a Claude Console organization under Settings > Billing in Claude. An API key created in that linked organization draws from those credits when used in DeeperAI. Point the user to Anthropic's official article (https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans) for details.
    The same steps are in the in-app Help under "How to Get an API Key".
    Anthropic's screens and terms can change. If anything differs, treat Anthropic's official pages as authoritative.

---

### FAQ-008: The Monthly Plan / Token Packs Are Gone (Former Purchasers, Refunds)

affects: v2.4.0+
ja:
  q: 月額プランやトークンパックはどうなりましたか？ / 以前買ったものはどうなりますか？ / 返金できますか？
  a: |
    アプリが用意した APIキーで AI を使う方式（月額プラン・トークンパックを含む）は終了した。用意していたキーが第三者に不正に使われたため。月額プランとトークンパックの販売も終了している。トークンパックの残りは使えなくなった。
    月額プランまたはトークンパックを購入したことがある人には、お詫びとして買い切りと同じ権利が無償で付いている。操作は要らない（購入の履歴から自動で判定される）。該当する人には、アプリ内にこの件のお知らせが表示される。
    これからは、ご自分の Anthropic の APIキーを設定すれば AI を使える（FAQ-001 / FAQ-007）。Mac では Keyless CLI 方式も使える。
    月額プランやトークンパックの返金は Apple に申請できる。https://reportaproblem.apple.com を開き、該当の購入を選んで申請する。DeeperAI の開発者が直接返金することはできないので、Apple への申請を案内する。
    権利が付いていないように見えるときは、設定のプラン欄で「購入を復元」を試し、同じ Apple ID でサインインしているかを確認する。

en:
  q: What happened to the Monthly plan and token packs? / What about what I already bought? / Can I get a refund?
  a: |
    The option to use AI with an API key supplied by the app (including the Monthly plan and token packs) has ended, because that key was used without authorization by a third party. The Monthly plan and token packs are no longer sold. Any remaining token pack balance can no longer be used.
    Everyone who has ever bought the Monthly plan or a token pack has been given the same rights as the One-time purchase, free of charge, as an apology. No action is needed (it is determined automatically from purchase history). Eligible users see an in-app notice about this.
    From now on, AI works once you set your own Anthropic API key (FAQ-001 / FAQ-007). On Mac, Keyless CLI mode is also available.
    Refunds for the Monthly plan or token packs can be requested from Apple: open https://reportaproblem.apple.com, choose the purchase, and submit a request. The DeeperAI developer cannot issue refunds directly, so direct the user to Apple.
    If the rights do not seem to be applied, try "Restore Purchase" in the plan section of Settings and confirm the user is signed in with the same Apple ID.

---

### FAQ-009: In-App Announcements

affects: v2.4.0+
ja:
  q: アプリに出る「お知らせ」は何ですか？ / 閉じたお知らせをもう一度読みたい。
  a: |
    開発者からの重要な知らせ（提供方式の変更など）を、アプリの更新を待たずに表示する機能。画面上部のバナーで出て、押すと全文を読める。閉じたバナーは再表示されない。
    閉じたお知らせや掲載が終わったお知らせは、設定 >「お知らせ」の一覧で読める。
    同じ一覧の「新しいお知らせを通知で受け取る」をオンにすると、新しいお知らせを通知で受け取れる（iCloud へのサインインと通知の許可が必要）。

en:
  q: What are the "Announcements" shown in the app? / I want to read a dismissed announcement again.
  a: |
    A way for the developer to show important notices (such as changes to how AI is provided) without waiting for an app update. Announcements appear as a banner at the top of the screen; tap or click it to read the full text. A dismissed banner does not come back.
    Dismissed and expired announcements can still be read in the list under Settings > "Announcements".
    Turn on "Get notified of new announcements" in that list to get a notification for each new announcement (requires iCloud sign-in and notification permission).

---

## Section 3: Behavior Reference

### BEH-001: Device Lock (Multi-Device Conflict)

affects: macOS, all versions
ja:
  description: |
    同じデータフォルダを複数の Mac から同時に開こうとすると、2台目の Mac には「別のデバイスで開かれています」という警告が表示される。
    これはデータ破損を防ぐための仕様。ロックは前回開いていた Mac がアプリを終了すると自動解除される。
    強制的に開く「このデバイスで開く」ボタンを使うと前のロックを上書きできるが、両方のデバイスで同時に書き込みが行われるとデータが壊れる可能性があるため推奨しない。

en:
  description: |
    If you try to open the same data folder from two Macs simultaneously, the second Mac shows a "Opened on another device" warning.
    This is by design to prevent data corruption. The lock is automatically released when the previous Mac quits the app.
    The "Open on This Device" button forcibly overrides the lock, but using it while the other device is still writing may corrupt data and is not recommended.

---

### BEH-002: iCloud Download Wait Screen

affects: macOS and iOS, all versions
ja:
  description: |
    データフォルダや DB ファイルが iCloud Drive 上にあるが、ローカルにダウンロードされていない場合、起動時に「iCloudからダウンロード中」という待機画面が表示される。
    この画面が表示されたらダウンロードが完了するまで待つ。通常は数秒〜数分で完了する。
    ダウンロードが進まない場合は: iCloud の設定を確認する、Wi-Fi 接続を確認する、アプリを再起動する。

en:
  description: |
    If the data folder or DB file is on iCloud Drive but not yet downloaded locally, a "Downloading from iCloud" screen appears at launch.
    Wait for the download to complete — this typically takes a few seconds to a few minutes.
    If the download does not progress: check iCloud settings, verify Wi-Fi connectivity, or restart the app.

---

### BEH-003: Launch Campaign (Ended)

affects: all versions
status: ended (2026-07-01)
ja:
  description: |
    ローンチキャンペーン（登録ユーザーへ提供APIキーを自動付与する施策）は 2026-07-01 に終了している。新規の付与は行われず、提供キーによる実行もできない。関連する UI は表示されない。
    ユーザーがキャンペーンについて尋ねた場合は「終了済み」と案内し、現在の選択肢（FAQ-001 の APIキー方式 / Keyless CLI 方式、および BEH-004 のプラン）へ誘導すること。キャンペーンへの参加方法を案内してはならない。

en:
  description: |
    The launch campaign (which auto-granted a provided API key to registered users) ended on 2026-07-01. No new keys are granted, provided keys can no longer be used, and the related UI is not shown.
    If a user asks about the campaign, state that it has ended and direct them to the current options (API Key mode / Keyless CLI mode in FAQ-001, and the plans in BEH-004). Do not give instructions for joining the campaign.

---

### BEH-004: Plans

affects: v2.4.0+
ja:
  description: |
    プランは2つ。どちらでもツリー機能（テーマの作成・編集・整理）は制限なく使える。違うのは AI 機能だけ。
    ・無料: 最初に AI が答えた日から 7 日間、AI 機能を試せる（詳細は BEH-005）。期間が終わると AI 機能は止まる。ツリー機能はそのまま使える。
    ・買い切り: 一度の支払いでアプリのライセンスを得る。お試し期間のあとも AI 機能を使える。アプリ側のトークン上限はない。
    どちらのプランでも、AI の利用料金は含まれない。AI はご自分の Anthropic APIキー（Mac では Keyless CLI 方式も）で動き、利用料はユーザーが Anthropic（または CLI ツールの契約先）へ直接支払う（FAQ-001 / FAQ-007）。
    月額プラン・トークンパックは終了した（FAQ-008）。新しく買うことはできない。
    購入方法 — macOS: ヘルプメニュー >「アップグレード…」。iOS: 画面上部のクラウンアイコン、または設定のプランセクション。別のデバイスで購入済みの場合は、同じ画面の「購入を復元」で復元できる。
    今のプランは設定のプラン欄（クラウンアイコンの色。緑＝買い切り、標準色＝無料）で確認できる。無料のときはお試しの残り日数もそこに出る。
    価格は App Store 側の表示が正本のため、この文書では扱わない。金額を尋ねられたらアプリ内の購入画面か App Store を確認するよう案内すること。

en:
  description: |
    There are two plans. Both include unlimited tree features (creating, editing and organizing themes). They differ only in AI features.
    - Free: AI features can be tried for 7 days from the first day AI answers you (details in BEH-005). When the period ends, AI features stop; tree features keep working.
    - One-time (lifetime): A single payment for an app license. AI features keep working after the trial, with no app-side token cap.
    Neither plan includes AI usage costs. AI runs on your own Anthropic API key (on Mac, Keyless CLI mode as well), and the user pays Anthropic (or their CLI tool provider) directly (FAQ-001 / FAQ-007).
    The Monthly plan and token packs have ended (FAQ-008) and cannot be bought.
    How to buy — macOS: Help menu > "Upgrade…". iOS: the crown icon at the top of the screen, or the plan section in Settings. If already bought on another device, use "Restore Purchase" on the same screen.
    The current plan is shown in the plan section of Settings (crown icon color: green = One-time, default color = Free). On Free, the remaining trial days are shown there too.
    Prices are authoritative on the App Store listing and are intentionally not stated here. If asked about pricing, direct the user to the in-app purchase screen or the App Store.

---

### BEH-005: AI Trial Period (7 Days)

affects: v2.4.0+
ja:
  description: |
    無料プランで AI 機能を使えるのは、最初に AI が答えた日から 7 日間。
    ・APIキー方式と Keyless CLI 方式で共通の1回分。どちらで始めても同じ期間を使う。
    ・1つの Apple ID で、iPhone・iPad と Mac を合わせて1回分（iCloud で共有される）。
    ・アプリを入れただけでは始まらない。まだ AI を使っていない人は、設定のプラン欄に「お試し：まだ始まっていません」と出る。
    ・残り日数は、設定のプラン欄（「お試し：残り N 日」）と画面上部のお試しバッジで確認できる。残り 2 日になるとバッジがオレンジになる。
    ・期限の 2 日前と当日に、アプリ内でお知らせが出る。
    ・期限を過ぎると、APIキー方式でも Keyless CLI 方式でも AI 機能は使えなくなる（方式が自動で切り替わることはない）。ツリー機能はそのまま使える。続けるには買い切り版を購入する。購入すると、選択中の方式のままで使えるようになる。
    以前の版から使っている人:
    ・以前の版の Keyless CLI お試し（30 日）の途中にいる人は、その 30 日をそのまま使える。
    ・以前の版でお試しの記録が付いていて、すでに 30 日を過ぎている人は、次に AI が答えた日からもう一度 7 日間使える（1回だけ）。
    以前の版の「無料枠 25,000 トークン」「Keyless 30 日で APIキー方式へ自動切り替え」は v2.4.0 で廃止された。

en:
  description: |
    On the Free plan, AI features can be used for 7 days from the first day AI answers you.
    - It is one shared trial for API Key mode and Keyless CLI mode. Whichever you start with uses the same period.
    - One trial per Apple ID across iPhone, iPad and Mac combined (shared through iCloud).
    - Installing the app does not start it. Users who have not used AI yet see "Trial: not started yet" in the plan section of Settings.
    - The remaining days are shown in the plan section of Settings ("Trial: N day(s) left") and in the trial badge at the top of the screen. The badge turns orange with 2 days left.
    - The app shows an in-app notice 2 days before the end and on the last day.
    - After the period ends, AI features stop in both API Key mode and Keyless CLI mode (the mode is not switched automatically). Tree features keep working. To continue, buy the One-time purchase; after purchase, AI works again in the mode you already selected.
    Users coming from earlier versions:
    - Users partway through the earlier Keyless CLI trial (30 days) keep those 30 days.
    - Users whose earlier trial record is already more than 30 days old get one more 7-day period starting from the next day AI answers them (once only).
    The earlier "25,000-token free allowance" and "automatic switch to API Key mode after the 30-day Keyless trial" were removed in v2.4.0.

---

### BEH-006: What Works on v2.3.x and Earlier (After the Supplied Key Was Disabled)

affects: v2.3.x and earlier (use when no "Current app:" line is given)
ja:
  description: |
    2026-12-08 に、アプリが用意していた APIキーを止めた（第三者に不正に使われたため）。同じ日に月額プランとトークンパックの販売も終了した。v2.3.x 以前の版では、このキーに頼っていたものが動かなくなっている。
    ・無料プランと月額プランの人: 設定の AI 実行モードで「Anthropic API Key」を選んでいると、キーの欄の代わりに「提供済み」と出るが、そのキーは止まっているので AI は答えない。v2.3.x 以前では、この人たちは自分のキーを入力できない。
    ・買い切りの人: 設定に自分の Anthropic APIキーを入れれば AI を使える（FAQ-007）。ただしトークンパックの残りがある間は、止まったキーの方が使われるので AI が答えない。
    ・Mac の Keyless CLI 方式（v2.0.0 以降）は今も使える。APIキーは要らない（SETUP-001 / FAQ-006）。無料プランでは使い始めてから 30 日まで。30 日を過ぎると AI 実行モードが APIキー方式へ自動で切り替わり、上の理由で AI は答えなくなる。月額（契約が続いている間）・買い切りの人は期限なく使える。
    ・iPhone / iPad には Keyless CLI 方式が無いので、v2.3.x 以前で AI を使えるのは、自分のキーを入れた買い切りの人だけ。
    案内のしかた:
    ・次のアップデート（v2.4.0）で、誰でも自分の APIキーを入力できるようになる。App Store にアップデートが出たら更新するよう案内する。v2.4.0 では、無料プランで AI を 7 日間試せる（BEH-005）。
    ・月額プランかトークンパックを買ったことがある人には、v2.4.0 で買い切りと同じ権利が無償で付く（FAQ-008）。返金は今でも Apple に申請できる（https://reportaproblem.apple.com）。
    ・それまでの間に使いたい人は、Mac なら Keyless CLI 方式、買い切りの人なら自分のキーを使う方法を案内する。
    ・「無料枠 25,000 トークン」「月額は APIキー不要」は、もう使えないものとして扱う。今も使えるように案内してはならない。

en:
  description: |
    On 2026-12-08 the API key the app used to supply was disabled (it was used without authorization by a third party). The Monthly plan and token packs stopped being sold the same day. On v2.3.x and earlier, anything that relied on that key no longer works.
    - Free and Monthly users: with "Anthropic API Key" selected under Settings > AI Execution Mode, the app shows "provided" instead of a key field, but that key is disabled, so AI does not answer. On v2.3.x and earlier these users cannot enter their own key.
    - One-time purchasers: AI works once they enter their own Anthropic API key in Settings (FAQ-007). However, while a token pack balance remains, the disabled key is used instead and AI does not answer.
    - Keyless CLI mode on Mac (v2.0.0+) still works and needs no API key (SETUP-001 / FAQ-006). On the Free plan it is limited to 30 days from first use; after that the AI Execution Mode switches to API Key mode automatically, and AI stops answering for the reason above. Monthly (while the subscription is active) and One-time users can keep using it with no time limit.
    - iPhone / iPad have no Keyless CLI mode, so on v2.3.x and earlier only One-time purchasers who entered their own key can use AI there.
    How to guide the user:
    - The next update (v2.4.0) lets everyone enter their own API key. Suggest updating once the update appears on the App Store. In v2.4.0 the Free plan includes a 7-day AI trial (BEH-005).
    - Anyone who has bought the Monthly plan or a token pack gets the same rights as the One-time purchase, free, in v2.4.0 (FAQ-008). Refunds can be requested from Apple now (https://reportaproblem.apple.com).
    - Until then, suggest Keyless CLI mode on Mac, or, for One-time purchasers, their own key.
    - Treat the "25,000-token free allowance" and "Monthly needs no API key" as no longer available. Never present them as working.

---

## Section 4: Setup Guides

### SETUP-001: Installing Claude Code CLI (for Keyless CLI mode, macOS)

affects: v2.0.0+ (macOS only)
prerequisite: A paid Claude plan (Pro, Max or Ultra) or another qualifying Claude Code entitlement. A free claude.ai account cannot use Claude Code.
related: FAQ-006, BEH-005

ja:
  goal: macOS で Claude Code CLI を導入し、DeeperAI の Keyless CLI 方式（APIキー不要）で使える状態にする。
  steps: |
    【Step 1】Homebrew をインストールする（すでに入っていれば飛ばす）
      ターミナル（アプリケーション > ユーティリティ > ターミナル）を開き、次を実行する。
        /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
      途中で Mac のログインパスワードを求められる。入力しても画面には表示されないのでそのまま Return を押す。
      Apple シリコン（M1 以降）の Mac では、インストール後に PATH の設定が必要。次の2行を実行する。
        echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
        eval "$(/opt/homebrew/bin/brew shellenv)"
      確認: `brew --version` を実行してバージョンが表示されれば成功。

    【Step 2】Claude Code をインストールする
        brew install --cask claude-code
      注意: cask 名は `claude-code`。`claude` は別物（デスクトップ GUI アプリ）なので間違えないこと。
      確認: `claude --version` を実行してバージョンが表示されれば成功。
      更新: Homebrew 版は自動更新されないため、更新は `brew upgrade --cask claude-code` を実行する。

    【Step 3】Claude Code を認証する
      ターミナルで `claude` を実行する。初回はブラウザが開くので、Claude のアカウント（Pro / Max / Ultra などの有料プラン）でログインし、表示される指示に従って認可する。
      認証が済むと以降はターミナルから `claude` がそのまま使える。ここまでが DeeperAI 側の前提条件になる。

    【Step 4】DeeperAI 側で Keyless CLI を有効にする
      1. DeeperAI を起動し、メニューバー > DeeperAI > 設定 を開き、「AI 設定」タブを選ぶ。
      2. 「AI 実行モード」で「Keyless CLI」を選ぶ。
      3. 「ローカルCLI連携（keyless）」の「設置…」ボタンを押す。表示されるパネルで、指定されたフォルダへの書き込みを「許可」する（保存場所は固定なので、他の場所を選ぶ必要はない）。状態表示が「設置済み」になれば成功。
      4. 「CLIエンジン」で Claude Code を選ぶ。
      5. ここで「（未インストール）」と表示される場合は「再検出」ボタンを押す。DeeperAI は検出結果を保持しているため、設定画面を開いたまま CLI を入れた場合などは、再検出を押すまで表示が古いままになる。

    【Step 5】うまくいかないときの確認（トラブルシューティング）
      ・`claude doctor` — Claude Code に組み込まれた診断コマンド。ターミナルで実行すると、どの方式でインストールされているか（Homebrew / 公式インストーラ / npm）とその実体のパス、バージョンと自動更新の可否、複数経路で入れてしまった場合の競合、といった項目を自己点検して表示する。「`claude` が起動しない」「バージョンが上がらない」「DeeperAI から検出されない」ときの一次切り分けに使う。正常なときは特に問題なしと出るだけなので、常用するものではない。
      ・`which claude` — CLI の実体がどこにあるかを確認する。
      ・DeeperAI が CLI を探す場所は `$HOME/.local/bin` → `/opt/homebrew/bin` → `/usr/local/bin` の順。Homebrew 版（/opt/homebrew/bin）でも公式インストーラ版（~/.local/bin）でも検出される。これ以外の場所にだけ入れている場合は検出されないので、上記いずれかの方式で入れ直す。
      ・「設置済み（v…）」ではなく「要再設置」と表示された場合は、連携スクリプトが古い。「設置…」を押し直す。

en:
  goal: Install the Claude Code CLI on macOS and enable DeeperAI's Keyless CLI mode (no API key required).
  steps: |
    [Step 1] Install Homebrew (skip if already installed)
      Open Terminal (Applications > Utilities > Terminal) and run:
        /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
      You will be prompted for your Mac login password. Nothing is echoed as you type — just type it and press Return.
      On Apple silicon Macs (M1 and later), add Homebrew to your PATH after installation:
        echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
        eval "$(/opt/homebrew/bin/brew shellenv)"
      Verify: run `brew --version`; a version number means success.

    [Step 2] Install Claude Code
        brew install --cask claude-code
      Note: the cask name is `claude-code`. `claude` is a different package (the desktop GUI app) — do not confuse the two.
      Verify: run `claude --version`; a version number means success.
      Updating: the Homebrew build does not self-update. Run `brew upgrade --cask claude-code` to update.

    [Step 3] Authenticate Claude Code
      Run `claude` in Terminal. On first run a browser opens; sign in with your Claude account (a paid plan such as Pro, Max or Ultra) and approve the request shown.
      Once authenticated, `claude` works directly from Terminal. This is the prerequisite DeeperAI depends on.

    [Step 4] Enable Keyless CLI in DeeperAI
      1. Launch DeeperAI and open menu bar > DeeperAI > Settings, then the "AI Settings" tab.
      2. Under "AI Execution Mode", choose "Keyless CLI".
      3. Press the "Install…" button under "Local CLI Integration (keyless)". In the panel that appears, grant write access to the folder shown (the location is fixed — there is no need to pick a different one). The status should change to "Installed".
      4. Under "CLI Engine", select Claude Code.
      5. If it shows " (not installed)", press the "Re-detect" button. DeeperAI caches the detection result, so if you installed the CLI while Settings was already open, the label stays stale until you re-detect.

    [Step 5] Troubleshooting
      - `claude doctor` — a diagnostic command built into Claude Code. Run it in Terminal to self-check how Claude Code was installed (Homebrew / official installer / npm) and where the binary actually lives, the version and whether auto-update is possible, and whether multiple installations are conflicting on your PATH. Use it as the first triage step when `claude` will not start, will not update, or is not detected by DeeperAI. When everything is fine it simply reports no problems, so it is not something to run routinely.
      - `which claude` — shows where the CLI binary actually is.
      - DeeperAI searches for the CLI in this order: `$HOME/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin`. Both the Homebrew build (/opt/homebrew/bin) and the official installer build (~/.local/bin) are detected. If the CLI exists only somewhere else, it will not be found — reinstall using one of those methods.
      - If the status reads "Reinstall required" instead of "Installed", the integration script is outdated. Press "Install…" again.
