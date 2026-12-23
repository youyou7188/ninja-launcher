# 忍者ランチャー プライバシーポリシー

最終更新日：2026年12月23日

[English version below](#english)

## 日本語

忍者ランチャー（以下「本アプリ」）は、Android向けのホームアプリです。本アプリは、利用者のプライバシーを大切にし、必要最小限の情報だけを、端末の中で扱います。

### 1. 収集しない情報
本アプリは、氏名・メールアドレス・電話番号・連絡先・位置情報・広告ID などの個人情報を収集しません。アカウント登録もありません。利用状況の分析（アナリティクス）や広告の仕組みも入っていません。

### 2. 端末の中だけで扱う情報
次の情報は、本アプリの機能のためだけに端末の中で読み取り・保存します。開発者や第三者に送信することはありません。

| 情報 | 使う目的 |
|---|---|
| インストール済みのアプリの一覧 | ホーム画面・アプリ一覧への表示、検索、フォルダへの自動の振り分け |
| ホームの配置・設定 | ホーム画面を前回と同じ状態で表示するため（端末内に保存） |
| カレンダーの予定（許可した場合のみ） | 予定カード・カレンダーカードと、時計の下の「次の予定」への表示。編集は行いません |
| 通知の件数と、再生中の曲の情報（「通知へのアクセス」を許可した場合のみ） | アイコンへの未読件数の表示、音楽カードへの曲名・アーティスト・ジャケット画像の表示。通知の本文や送信者は読み取りません |
| 引き継ぎで選んだ画像（「前のホーム画面を引き継ぐ」で、利用者がスクリーンショットを選んだ場合のみ） | 写っているアプリを見分けて、同じ場所に並べるため。引き継ぎで選んだ画像はスマホの中だけで確認し、保存も送信もしません |
| 不具合の記録 | アプリが停止したときの原因調査のため。端末内にのみ保存し、利用者が自分でコピーしない限り外部に出ません |

### 3. ユーザー補助（アクセシビリティ）機能の利用
本アプリは、利用者が設定でオンにした場合に限り、「2回タップで画面を消す」操作のためにAndroidのユーザー補助機能を使います。画面の内容や入力した文字は読み取らず、情報を収集・送信することもありません。

### 4. インターネットへの接続
本アプリは、次の情報カードを表示するときだけ、外部のサービスに接続します。送信するのは、表示に必要な最小限の内容（通貨の種類、都市の緯度・経度）だけで、利用者を特定する情報は含みません。

| サービス | 用途 | 送信する内容 |
|---|---|---|
| Frankfurter（api.frankfurter.dev） | 為替レート | 通貨の種類 |
| exchange-api（cdn.jsdelivr.net） | 金・銀・プラチナなどの価格 | なし（共通のデータを取得） |
| ノルウェー気象局（api.met.no） | 天気予報 | 選んだ都市（はじめは東京、またはスマホの時間帯の代表の都市）の緯度・経度 |
| Androidの位置検索（Geocoder） | 天気の都市を名前で探すとき | 入力した都市名 |
| Twelve Data（api.twelvedata.com） | 株価（利用者が自分のAPIキーを入力した場合のみ） | 銘柄の記号と利用者のAPIキー |

インターネットの仕組み上、接続先のサービスには、お使いの回線のIPアドレスが伝わります。これらのサービスでの通信の扱いは、各サービスのプライバシーポリシーに従います。

### 5. バックアップ
設定の「ファイルに保存」を使うと、配置と設定を、利用者が選んだ場所にファイルとして保存できます。このファイルには個人情報やAPIキーは含まれません。

### 6. 子どものプライバシー
本アプリは、子どもを対象としたものではなく、子どもの情報を意図して収集することはありません。

### 7. このポリシーの変更
内容を変更する場合は、このページを更新し、最終更新日を改めます。

### 8. お問い合わせ
GitHub のお問い合わせページに書き込んでください：https://github.com/youyou7188/ninja-launcher/issues
（だれでも読める場所です。個人情報は書かないでください）

---

## English

Ninja Launcher ("the app") is a home screen launcher for Android. The app handles only the minimum information it needs, and keeps it on your device.

### 1. Information we do not collect
The app does not collect personal information such as your name, email address, phone number, contacts, location or advertising ID. There are no accounts, no analytics and no ads.

### 2. Information handled only on your device
The following is read and stored on your device only to provide the app's features. It is never sent to the developer or to third parties.

| Information | Purpose |
|---|---|
| List of installed apps | Showing apps on the home screen and in the app drawer, search, and sorting apps into folders |
| Home layout and settings | Restoring your home screen (stored on the device) |
| Calendar events (only if you grant access) | Showing events on the agenda and calendar cards, and your next event under the clock. The app never edits your calendar |
| Notification counts and now-playing information (only if you grant Notification access) | Showing unread badges on icons, and the song title, artist and artwork on the music card. Notification text and senders are never read |
| Pictures you choose for “Bring over my old home screen” (only if you pick screenshots) | Recognizing the apps shown and placing them in the same positions. The pictures are checked only on your phone, and are never saved or sent |
| Crash log | Investigating crashes. Stored on the device only, and never leaves it unless you copy it yourself |

### 3. Accessibility service
Only if you turn it on in the settings, the app uses Android's accessibility service to turn off the screen with a double tap. It does not read screen content or anything you type, and it does not collect or send any information.

### 4. Internet connections
The app connects to the services below only to show information cards. It sends only what is needed (a currency code, or the latitude and longitude of a city), and nothing that identifies you.

| Service | Used for | Data sent |
|---|---|---|
| Frankfurter (api.frankfurter.dev) | Exchange rates | Currency codes |
| exchange-api (cdn.jsdelivr.net) | Prices of gold, silver, platinum and other metals | None (shared data) |
| MET Norway (api.met.no) | Weather forecast | Latitude and longitude of the chosen city (at first, Tokyo or the main city of your phone's time zone) |
| Android Geocoder | Searching for a city by name | The city name you type |
| Twelve Data (api.twelvedata.com) | Stock prices (only if you enter your own API key) | Ticker symbol and your API key |

As with any internet connection, these services can see your IP address. Each service handles these requests under its own privacy policy.

### 5. Backups
"Export to file" saves your layout and settings to a location you choose. The file contains no personal information and no API keys.

### 6. Children
The app is not directed at children and does not knowingly collect information from children.

### 7. Changes
If this policy changes, this page will be updated along with the date above.

### 8. Contact
Please open an issue on GitHub: https://github.com/youyou7188/ninja-launcher/issues
(Issues are public. Please do not include personal information.)
