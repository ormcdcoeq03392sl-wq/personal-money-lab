# Personal Money Lab v3.1 — Market Intelligence

## 更新方法
既存 personal-money-lab リポジトリの直下へ更新用ZIPの中身9ファイルをすべてアップロード（同名は上書き）。既存のフォルダ・ファイルは削除しない。GitHub Pagesの設定・URLは変更不要。初回更新後は強制再読み込み。全ファイル版は新規公開・バックアップ用。APIキーはGitHubに登録しない。

## 新機能
- ホーム：主要指数をボタンで取得（Twelve Data N225/IXIC/TOPIX、TOPIXはJ-Quantsキーがあれば遅延日足）。APIプラン・銘柄識別情報・CORSに依存。取得不可の場合は保存値を維持し、ETF代用なし。手入力も維持。世界銀行WDIの日本・米国の年次GDP成長率・CPI上昇率・ILO推計失業率（直近10年の利用可能な値）。速報・月次データではない。
- マーケット：既存の米国株取得、IRBANK日本株、CSV、J-Quants遅延参考データ、独自SVGチャートを維持。RSI14（Wilder）、MACD12/26/9（EMA初期値は先頭終値）、Signal、MACD差分値、BB20（母標準偏差×2）を追加。BBは別グラフ。表示範囲の最終足を基準とし、十分な履歴がないと未表示。日足・未調整価格。
- ニュース：Finnhub既存機能に加え、日本銀行・財務省・金融庁のRSS見出しとリンクをブラウザから直接取得（利用者の操作時）。CORS等で失敗する場合は公式RSSへのリンクとXMLファイル読込。記事本文・翻訳なし。RSS取得元の利用条件に従う。
- スクリーナー：既存ウォッチリスト検索に加え、IRBANK /screening で日本株の収録範囲を配当利回り・ROE・業種で検索（100件/ページ）。配当利回り順上位50件も別画面。日本株のみ・契約範囲依存。指標の基準日を表示。
- ウォッチリスト：IRBANK騰落上位100・下位100のサンプルを業種別単純平均で可視化。全銘柄や時価総額加重業種指数ではない。価格アラートは取得済み価格の閾値判定（ページ内バッジと一覧のみ、バックグラウンド通知なし、保存値の日付を表示）。J-Quants遅延値は判定外。
- 資産管理：個人入力データをJSONに出力・復元（ウォッチリスト、実保有資産、資産記録、イベント、アラート、旧仮想口座等）。APIキー・独立した株価/財務キャッシュ・ニュースデータは含めない。資産評価履歴等には取得データからの派生値が含まれるため個人用に保持。復元は対象項目上書き。自分のバックアップのみ使用。
- PWA：manifest、アイコン、service worker、基本画面のオフラインフォールバック、スマホ下部ナビ。オンライン時はネットワーク優先。オフラインでAPIデータ取得や旧ツールページ利用は保証しない。iPhone Safariの共有→ホーム画面に追加。iPhone実機・service worker実配信は未検証。

## 既存機能・API設定
Twelve Dataの既存キーを利用。IRBANK/Finnhubキーはメモリのみ（再読み込み時に再入力）。Twelve Data/J-Quantsは任意保存設定（平文localStorage）を維持、共有端末では保存しない。同一オリジンの他ページからアクセスされ得る。各自の契約範囲で個人的な分析に使い、取得データを再配布しない。実保有資産は手入力、口座連携なし。旧仮想取引・NISAは投資ツールに残る。日米の取引時間は予定表に基づく判定。既存データ保存キーを維持。

## 参照仕様
- https://docs.irbank.net/reference/screening/screen-securities
- https://docs.irbank.net/reference/rankings/get-ranking
- https://docs.irbank.net/guides/data-usage-terms
- https://jpx-jquants.com/en/spec/idx-bars-daily-topix
- https://twelvedata.com/indices
- https://datahelpdesk.worldbank.org/knowledgebase/articles/898599-indicator-api-queries
- https://www.boj.or.jp/rss/whatsnew.xml
- https://www.mof.go.jp/about_mof/rss/index.html
- https://www.fsa.go.jp/kouhou/rss.html

## テスト・制約
ChromiumのテストページでHTML/CSS/JSを直接ロードし、localStorageとAPI応答を模擬。RSI上昇系列、BB表示切替、RSS XML読込、年次経済指標・指数・市場横断スクリーニング・業種サンプル・配当ランキング・アラート登録、画面幅320/390/768/1024/1440で確認。JavaScript構文チェック済み。実ネットワーク経由のブラウザ起動は環境制限で不可、API通信・RSS CORS・公開ページ・iPhone実機・PWAインストール・復元のエンドツーエンドは未検証。無料プランで全指数の取得が可能とは限らない。
