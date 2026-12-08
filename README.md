# Personal Money Lab V2.2

ログイン不要の学習用・仮想取引サイト。実注文は送信しません。

## 更新方法
既存の personal-money-lab リポジトリのルートに更新用 ZIP の5ファイルを上書き。market/ と simulator/ などは削除しないでください。全ファイル版は新規設置・バックアップ用。GitHub Pages の設定とURLは変更不要。CSS/JSの参照バージョンは22です。

## 追加機能
- サイドバー・スマホメニュー・市場カード・絞り込み・コンパクト表示・配色変更
- 東証銘柄では制限のある外部ウィジェットを読み込まず、独自SVG日足チャートを初期表示。米国株はTradingViewタブも選択可能（制限がある銘柄は外部リンク）。外部ライブラリを読み込まず動作するSVG描画方式。
- API/CSV四本値、出来高、MA5/25/75、期間変更・表示位置・拡大、マウスオーバーの四本値、V2.2以降の仮想売買日マーク。履歴は日付単位、売買価格の縦位置は表していません。
- CSVはUTF-8で `date,open,high,low,close,volume`（volume任意）、日付 YYYY-MM-DD、現地通貨の未調整価格。`date,close` は価格登録のみ。ひな形は架空例なので実データに置換してください。選択中の銘柄に紐付けて端末に保存します。利用権のあるデータのみ入力してください。
- 無料の日本株簡易検索（主要16銘柄。全銘柄検索ではない）、手動登録、J-Quants V2 Free 過去日足、Twelve Data 東証対応プラン。日本株の最新値の無料自動取得は未実装。J-Quants Freeの12週間遅延は注文・保有資産へ自動反映しません。
- 日経平均・TOPIX・NASDAQ総合：外部リンクと手入力の指数カード、前日比・日付保存。指数の自動取得は未実装。指数を仮想売買する機能はありません。
- 市場の開閉は東証・米国通常取引の予定時刻（2026–27年公式休日、米国夏時間・短縮取引対応）。15秒ごと更新。リアルタイム取引所フィードではなく、臨時停止・時間外取引は対象外。2028年以降はカレンダー対象外と表示。
- APIキーは初期状態でメモリのみ。任意保存をONにした場合はlocalStorageに平文で保存。同じオリジン（GitHub Pagesの同一ドメイン内の別ページ含む）のJSからアクセスできるため、共有端末や信頼できないページのあるドメインでは保存しないでください。チェックを外して「設定を反映」で削除。APIキーをGitHubにアップロードしないこと。
- 既存保存キー pml-data-v1、pml-watch-v2、pml-equity-v2、pml-quotes-v21、pml-fx-v21 は維持。端末間同期なし。以前の取引に市場日・銘柄IDがないため売買マークは新規取引のみ。
- APIの無料枠・契約条件を守り、他人にデータを配信しないでください。各利用者が自分の許可されたキーとデータを使う方式です。

## データ・市場時刻の出典
- JPX https://www.jpx.co.jp/equities/trading/domestic/01.html
- JPX休日 https://www.jpx.co.jp/english/corporate/about-jpx/calendar/index.html
- NYSE https://www.nyse.com/trade/hours-calendars
- J-Quants https://jpx-jquants.com/ja
- Twelve Data https://twelvedata.com/pricing

## 検証
JS構文、HTML要素ID、模擬ストレージを使用したChromium DOMテスト（CSV、指数保存、検索、拡大、画面幅320〜1440px、開閉判定）。公開環境へのブラウザ遷移は実行環境の制限により未検証。実API、外部TradingView、iPhone実機は未検証。

## データ接続の操作

「データ接続」に自分のAPIキーを入力し、設定を反映。米国株・USD/JPYの日足はTwelve Data、日本株は手動/CSV、J-Quants Freeまたは東証対応の契約を選択。自動更新は15分間隔、表示中のみ。無料枠の端末内目安はTwelve Data 8件/分・800件/UTC日、J-Quants 5件/分。他端末や他ページの利用量は含まれません。既存のmarket/、simulator/の機能は変更していません。
