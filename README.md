# Personal Money Lab v1.0

金融・投資の学習と試算に特化した静的Webサイト。HTML/CSS/JavaScriptのみ。ログイン・サーバー不要。

## ローカルで起動

VSCodeでこのフォルダを開き、ターミナルで `python3 -m http.server 8000` を実行。`http://localhost:8000/` を開く。

## GitHub Pagesで公開

既存のNagato Labとは分け、新しいPublicリポジトリ `personal-money-lab` を作成。解凍したフォルダの中身（index.html、style.css、home.js、icon.svg、README.md、simulator/、market/）をルートにアップロード。Settings → Pages → Deploy from a branch → main / (root) → Save。公開URLは `https://<username>.github.io/personal-money-lab/`。アカウントが必要なのは公開・更新する人のみ。既存リポジトリは変更しない。

## 機能

- 積立・一括投資比較、個別株の税・手数料・配当込み損益、CSVバックテスト（simulator/）。
- 株価・銘柄検索、100万円の仮想取引、指数・銘柄比較、資産配分、成人向けNISA枠管理、手入力の配当予定、2,000経路のモンテカルロ試算（market/）。
- ライト/ダークテーマ、端末内保存、仮想取引・NISA・配当記録のJSON書き出し（復元画面は未実装）。積立等の結果はCSV出力。

## 市場データについて

Twelve Data (https://twelvedata.com/docs/) のAPIを利用。ユーザー自身のAPIキーを入力（ページメモリ内のみ、保存なし）。キーを公開コードに書かないこと。ブラウザからAPIへ直接送信するため、提供元のログや通信ポリシー、CORS、契約条件に従う。日足終値であり、リアルタイム約定価格ではない。5分ごとの自動更新はページを開き、表示中であるときのみ。API利用回数を消費する。銘柄検索・市場カバレッジ・日本株・指数の利用可否はプラン依存。外貨換算は手入力。実際のAPIキーを使った通信は未検証。CSVまたは手入力だけでも利用できる。

## 注意

NISAは成人向け2024年以降の基本枠（年間120万・240万、総枠1800万、成長1200万、売却簿価の翌年復活）を扱う。金融庁：https://www.fsa.go.jp/policy/nisa2/know/index.html 。実際の口座残高とは連携しない。仮想取引・配当は実際の注文や入金ではない。税は簡易計算。将来予測は一定の仮定に基づき、投資推奨ではない。

端末内データはブラウザのlocalStorageに保存されるため、他端末へ同期しない。履歴を削除すると消える。公開サイトに個人情報やAPIキーをコミットしないこと。

## 検証状況

JavaScript構文、HTMLの参照先・ID、仮想売買の計算、NISA上限・翌年の枠復活、モンテカルロ（ボラティリティ0）、配当、比較の計算をNode.jsの簡易DOMテストで確認。実ブラウザの表示・操作は実行環境の制限で未検証。公開先・実機Safari・API通信も未検証。
