# マネー管理（個人用の家計アプリ）

iPhoneのホーム画面に置いて使う、自分専用の家計PWA。日本語UI。

## 構成
- `index.html` … アプリ本体のすべて（HTML・CSS・JSが1ファイル。ビルドなし。ここを直接編集する）
- `sw.js` … オフライン用。保存版をすぐ表示し、最新版は裏で取る（直した内容は、次に開いたときに出る）。`sw.js`の保存のしかたを変えたら `CACHE` の名前（`money-v4`）を変える
- `manifest.webmanifest`、`icon-*.png` … ホーム画面用
- 公開: GitHub Pages（main ブランチ）。pushすると1〜3分で反映

## ルール
- 画面の文言は日本語。サンプルデータは入れない
- データは端末の localStorage（`money-app-v2`）。クラウド同期は Supabase（`money_state` テーブル、設定は `money-sb`）
- 秘密鍵（`sb_secret_*`）は絶対に書かない。使うのは Publishable/anon キーだけ
- 状態は `S`（accounts / cards / loans / recs / txns / budgets / cats）。保存は `save()`

## 主な関数（検索用）
- 支払い一覧: `paymentsOf(m)`（収支・カレンダーの元）、副業判定 `isSideT` / `SIDE_RE`、給与判定 `isSal` / `SAL_RE`
- カード: `cardInfo` / `stmtOf` / `payMonthOpts`、土日祝: `jpHol` / `nextBiz` / `payDayStr`
- 残高: `accBal` / `shownBal` / `settle`
- 画面: `payV`（収支）、`calV`（カレンダー）、`cardCmpV`（カード比較）、`openTxn`（入力）
- 収入は「給与＋副業」だけを収支に数える

## 確認のしかた
ブラウザで `index.html` を開き、localStorage に仮のデータを入れて確認する（Playwright など）。本物のデータは使わない。

## 注意
- claude.ai のアーティファクト版は別物（保存場所も別）。こちらを直しても自動では変わらない
