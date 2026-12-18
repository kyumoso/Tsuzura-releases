# Tsuzura（葛籠）

<img src="images/icon.png" alt="Tsuzura のアイコン" width="96" align="right">

Tsuzura は、Windows 11 のエクスプローラーのように使える Mac 用のファイル マネージャーです。
タブ、分割表示、Windows と同じキー操作、元に戻す、ごみ箱の「元の場所」などがあります。
加えて、Git、ターミナル、ファイルの変換、オンデバイス AI も入っています。画面の文字は日本語です。

**[最新版をダウンロード（dmg）](https://github.com/kyumoso/Tsuzura-releases/releases/latest)**

| ライト | ダーク |
|---|---|
| ![ホーム（ライト）](images/home-light.png) | ![ホーム（ダーク）](images/home-dark.png) |

（画像は架空のデータで表示したものです）

## 動く環境

- macOS 14 Sonoma 以上
- Apple シリコンの Mac（M1 以降）。Intel Mac では動きません
- オンデバイス AI は、macOS 26 以上で Apple Intelligence がオンのときだけ使えます
- Git の機能には、Xcode のコマンドライン ツールが必要です（無ければ、初めて起動したときに入れる画面が出ます）

## 入れ方

1. [リリースのページ](https://github.com/kyumoso/Tsuzura-releases/releases/latest)から `Tsuzura-<バージョン>.dmg` をダウンロードして開き、`Tsuzura.app` を「Applications」へドラッグします
2. 初めて開くとき：Tsuzura は Apple の公証を受けていないため、macOS が止めます
   - 一度 Tsuzura を開こうとして、出てきた画面は「完了」で閉じます
   - システム設定 → プライバシーとセキュリティを開き、下の方の「“Tsuzura”は…」の横にある「このまま開く」を押します
   - macOS 14 では、Finder で Tsuzura を右クリック →「開く」でも開けます
3. フルディスクアクセス（ごみ箱の中身を見るため。1 回だけ）
   - システム設定 → プライバシーとセキュリティ → フルディスクアクセスを開きます
   - 「＋」で `/Applications/Tsuzura.app` を追加してオンにし、Tsuzura を開き直します
4. 初めて「ネットワーク」を開くと、ローカルネットワークを使ってよいか聞かれます（近くのコンピューターを表示するため）

## 新しい版に入れ替える（アップデート）

1.0.2 からは、アプリの中から新しい版に入れ替えられます。dmg を毎回ダウンロードし直す必要はありません。

- Tsuzura が 1 日に 1 回、新しい版が出ていないかを確かめます。新しい版があれば変更点が出るので、「アップデートをインストール」を押すと入れ替わって開き直します
- 自分で確かめるときは、Tsuzura メニュー（またはメニューバーの右側の Tsuzura のメニュー）の「アップデートを確認…」を選びます
- 自動で確かめるかどうかは、設定 → 一般 →「自動でアップデートを確認する」で選べます
- Tsuzura を「Applications」に入れてから開いてください。dmg の中から直接開いていると、入れ替えられません
- 1.0.1 までの版にはこの仕組みがありません。1 回だけ、手で入れ替えてください：Tsuzura を終了し、新しい dmg を開いて `Tsuzura.app` を「Applications」へドラッグし、「置き換える」を押します

設定やピン留め、ごみ箱の元の場所の記録は、アプリとは別の場所に保存しているので、入れ替えてもそのまま残ります。

## できること（一部）

- タブ、分割表示、9 種類の表示形式、プレビュー、クイック スイッチャー（⌘K）、コマンドパレット（⌘⇧P）
- 画像ビューアー（一覧の場所いっぱいに出し、← → で前後の画像）、シェルやコマンドのファイルを実行せずに読む「中身を見る」（F3）
- コピー・移動・名前の変更などを ⌘Z で元に戻す。一括名前変更、ZIP の圧縮・展開
- コピー・移動の待ち行列（一時停止・再開・残り時間）、フォルダーの比較と同期（ミラー）
- 画像・PDF・動画・音声の変換（元のファイルは変えず、隣に新しいファイルを作る）
- ごみ箱：元の場所を記録し、「元に戻す」で戻す
- 名前・中身での検索（正規表現・.gitignore に従う）、スマートフォルダー、最近の変更
- このフォルダーを整理、空き容量を増やす、容量の内訳、ダウンロードのルール、シェルフ
- Git（状態の印、コミット、プル、プッシュ、ブランチ、ログ、Blame、worktree など）、GitHub の PR・Issue、組み込みのターミナル
- オンデバイス AI（言葉で探す、名前の提案、3 行で要約）。文はこの Mac の外へ送りません

## ライセンス

Tsuzura の中には、次のものを使っています。ライセンスの全文は [LICENSES](LICENSES) にあります。

- ファイルの種類のアイコン：[Material Icon Theme](https://github.com/material-extensions/vscode-material-icon-theme)（MIT License）
- 画面の記号：[Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons)（MIT License）
- ターミナルの画面：[SwiftTerm](https://github.com/migueldeicaza/SwiftTerm)（MIT License）
- Git のロゴ：Jason Long（CC BY 3.0）

アプリ名やアイコンに、Microsoft や Windows の商標とロゴは使っていません。
