<div align="center">

<h1>👗 MY CLOSET <code>我的衣柜</code></h1>

<p><b>A quiet-luxury wardrobe boutique</b>: number every piece you already own, level it up by wearing it, and let a cooling-off list talk you out of buying more</p>

<p><img src="https://img.shields.io/badge/build-none%20·%20single%20HTML-e34f26" alt="single HTML"> <img src="https://img.shields.io/badge/frontend-Vanilla%20JS-c9a400" alt="frontend Vanilla JS"> <img src="https://img.shields.io/badge/storage-localStorage%20%2B%20JSON%20backup-d94c86" alt="storage localStorage + JSON backup"> <img src="https://img.shields.io/badge/deploy-GitHub%20Pages-222222" alt="deploy GitHub Pages"> <img src="https://img.shields.io/badge/UI-中文-2ea44f" alt="UI 中文"> <img src="https://img.shields.io/badge/dependencies-0-b3263e" alt="dependencies 0"></p>

<p><a href="https://github.com/Shinonome-Laboratory/my-closet/actions/workflows/deploy.yml"><img src="https://github.com/Shinonome-Laboratory/my-closet/actions/workflows/deploy.yml/badge.svg" alt="deploy"></a>
<a href="https://shinonome-laboratory.github.io/my-closet/"><img src="https://img.shields.io/badge/live-shinonome--laboratory.github.io%2Fmy--closet-ff6f9f" alt="live page"></a></p>

<img src="docs/preview.jpg" alt="我的衣柜 screenshot" width="820">

</div>

<details open>
<summary><h3>🇨🇳 中文</h3></summary>

### 简介

我的衣柜用来整理你已经拥有的衣服。每件衣服是一张带编号的吊牌卡片，穿得越多等级越高；想买新衣服时，先把它放进冷静期，页面会告诉你柜子里已经有几件同类。把“收集”的乐趣放在已有的衣服上，买新衣服的冲动自然就少了。

- **吊牌卡片**：每件衣服有编号（No.001 起）、照片或按品类和颜色自动画出的小图，以及品类、颜色、季节、价格、入手日期和备注。
- **越穿越高级**：一键“今天穿了 +1”，记录穿着次数和上次穿的日期，从“新收”一路升到“本命”。
- **算清每次成本**：自动算出单次穿着成本，提醒你哪些衣服好久没穿。
- **冷静期**：想买的东西先等 3、7、14 或 30 天，同时列出已有的同类和同色衣服。
- **图鉴和成就**：颜色图鉴、品类分布、不重样搭配数和 9 个成就徽章。
- **备份与初始化**：导出、导入 JSON，照片一起保存；一键初始化成空衣柜，从零开始。
- **人民币和日元**：每件衣服录入时自己选 RMB 或 JPY；合计按设置里的汇率换算成统计货币。
- **精品店式界面**：纯白底、居中字标、浅灰“橱窗”展示穿得最多的一件，商品格子和胶囊按钮，编辑面板从右侧滑出；自动适配手机。
- **浅色 / 深色**：右上角的太阳 / 月亮按钮切换，默认浅色，选择会记在浏览器里。
- **零依赖**：整个应用是一个 `index.html`，没有构建步骤。

### 页面模块

| 模块 | 内容 |
|---|---|
| 顶栏 | 左边导航，中间字标，右边浅色 / 深色切换和“+”添加按钮（手机上导航在底部） |
| 橱窗 | 穿得最多的一件，点击查看 |
| 数字 | 收藏件数、本月新收 / 每月上限、总穿着次数、冷静期省下的钱 |
| 衣柜 · 品类 | 按品类筛选，右上角是件数 |
| 衣柜 · 卡片 | 编号、等级、图片、名字、品类、颜色、价格、穿着次数、单次成本、上次穿的时间，以及“今天穿了 +1”按钮；点击图片编辑 |
| 衣柜 · 工具栏 | 搜索（名字、颜色、品类、备注）、6 种排序、按季节筛选、显示已退役的衣服 |
| 冷静期 | 每件想买的东西一张卡片：冷静进度、已有的同类和同色衣服、三个自问问题、“不买了”和“买了”按钮 |
| 冷静期 · 记录 | 放弃和买下的历史，以及累计省下的钱 |
| 图鉴 | 不重样搭配数、总花费、平均单次成本、颜色图鉴、品类分布、成就、最值回票价和被冷落的衣服 |
| 设置 | 每月最多新收几件、默认冷静期天数、统计货币、汇率、导出 / 导入备份、一键初始化 |

### 规则

**等级**（按穿着次数）

| 次数 | 0 | 1–4 | 5–14 | 15–29 | 30–59 | 60+ |
|---|---|---|---|---|---|---|
| 等级 | 新收 | Lv1 试穿期 | Lv2 常客 | Lv3 老朋友 | Lv4 心头好 | 本命 |

- **单次成本**：价格 ÷ 穿着次数，用这件衣服自己的货币显示。
- **货币**：每件衣服和每条想买记录各自保存货币（RMB 或 JPY）。总花费、品类花费、平均单次成本和冷静期省下的钱，按“1 RMB = 汇率 JPY”换算成统计货币；混有两种货币时，数字前会加“≈”。汇率默认 23，可以在设置里改。新录入时默认用上一次选的货币。
- **被冷落**：上次穿着超过 90 天，或入手超过 30 天还没穿过。
- **不重样搭配**：上衣件数 × 下装（裤子 + 半裙）件数 + 连衣裙件数。
- **冷静期**：从登记时开始计时。冷静期结束后才能点“买了”；或者三个问题都打勾，也可以提前买：
  1. 衣柜里没有能替代它的
  2. 能和已有的至少 3 件搭配
  3. 不打折我也愿意买
- **买了**：这件衣服自动收进衣柜，编号接在最后。**不买了**：价格计入“冷静期省下”。
- **成就**：首件入册、小有规模（30 件）、四季齐全、颜色收集家（10 色）、本命单品（一件穿满 60 次）、物尽其用（有一件单次成本低于 ¥5）、冷静高手（放弃 5 件）、全员出场（每件至少穿过 1 次）、自律月（本月新收没超过上限）。

### 备份与导入

在“图鉴”页底部：

| 按钮 | 文件 | 内容 |
|---|---|---|
| 导出备份 | `my-closet-<日期>.json` | 全部衣服、想买清单和设置，含照片 |
| 导入备份 | — | 读取上面的文件；编号相同的条目会被覆盖，其他保留 |

**一键初始化**：示例衣柜上方的“清空示例，从零开始”，或设置里的“一键初始化”。会删除全部衣服和冷静期记录，每月上限和冷静期恢复默认（每月 3 件、冷静 7 天），货币和汇率设置保留，示例数据也不再出现。删除前会提示先导出备份，删除后几秒内可以点“撤销”。

JSON 格式：

```json
{
  "app": "my-closet",
  "version": 2,
  "exported": "2026-12-11",
  "docs": [
    { "kind": "item", "id": "i…", "no": 1, "name": "直筒牛仔裤", "cat": "pants", "color": "denim",
      "sea": ["春", "秋"], "price": 329, "cur": "CNY", "date": "2025-04-20", "wears": 64, "last": "2026-12-10",
      "status": "own", "note": "", "photo": "data:image/jpeg;base64,…" },
    { "kind": "wish", "id": "w…", "name": "燕麦色羊绒开衫", "cat": "outer", "color": "beige", "price": 29700, "cur": "JPY",
      "reason": "", "days": 7, "added": 1765400000000, "state": "wait", "q": [false, false, false], "decided": "" },
    { "kind": "cfg", "id": "cfg", "limit": 3, "cool": 7, "cur": "CNY", "rate": 23, "started": true }
  ]
}
```

- `cat`：`top` `outer` `pants` `skirt` `dress` `shoes` `bag` `acc`。
- `color`：`black` `white` `grey` `beige` `brown` `red` `pink` `orange` `yellow` `green` `blue` `navy` `denim` `purple`。
- `status`：`own` 在穿，`gone` 已退役。`state`：`wait` 冷静中，`skip` 放弃，`buy` 买了。`started` 为 `true` 时不再显示示例数据。
- `cur`：`CNY` 人民币（显示为 RMB）或 `JPY` 日元。没有 `cur` 的旧数据按人民币处理。`cfg.cur` 是统计货币和新录入的默认货币，`cfg.rate` 是 1 人民币兑多少日元。
- 导入时逐项校验：未知的品类和颜色会换成默认值，日期必须是 `YYYY-MM-DD`，照片只接受 JPEG、PNG、WebP 的 data URL。

### 快速开始

**在线使用**：https://shinonome-laboratory.github.io/my-closet/

**部署自己的一份**

1. Fork 本仓库（免费版 GitHub Pages 需要公开仓库）。
2. **Settings → Pages → Source** 选择 **GitHub Actions**。
3. 推送到 `main`，或在 **Actions → deploy → Run workflow** 手动运行。

**本地运行**：直接用浏览器打开 `index.html`，或起一个本地服务器：

```bash
python3 -m http.server 8000   # 打开 http://localhost:8000
```

### 自定义

都在 `index.html` 的 `<script>` 开头：

| 常量 | 内容 |
|---|---|
| `CATS` | 品类：id 和中文名 |
| `COLS` | 颜色：id、中文名和色值 |
| `P` | 每个品类的小图（SVG 路径，100 × 100） |
| `LV` / `LVN` | 等级的次数门槛和名字 |
| `QS` | 冷静期的三个自问问题 |
| `CURS` | 货币：显示代码、中文名和小数位数 |
| `demo()` | 第一次打开时的示例衣柜和想买清单 |

### 目录结构

```
index.html                    整个应用：数据、衣柜、冷静期、图鉴、备份
docs/preview.jpg              README 截图
.github/workflows/deploy.yml  推送到 main 后部署到 GitHub Pages
.nojekyll                     让 Pages 原样发布文件
```

### 局限与声明

- 数据保存在浏览器的 localStorage 里，换浏览器、换设备或清除网站数据会丢失，请定期“导出备份”。照片会压缩到约 420 像素，但照片很多时仍可能超出浏览器约 5 MB 的存储上限。
- 作为 Claude artifact 打开时，数据改存到你自己账号下的云端并在设备间同步；这时“导出备份”会复制到剪贴板，不含照片。
- 衣服小图是按品类和颜色画的示意，不代表真实款式。
- 第一次打开看到的是示例数据，收进第一件衣服或点“清空示例，从零开始”后消失。

</details>

<details>
<summary><h3>🇬🇧 English</h3></summary>

### Overview

My Closet is for the clothes you already own. Every piece becomes a numbered swing-tag card that levels up the more you wear it. When you want something new, it goes on a cooling-off list first, and the page shows how many similar pieces are already in your closet. Put the joy of collecting into what you have, and the urge to buy fades on its own.

- **Swing-tag cards**: every piece gets a number (from No.001), a photo or a small drawing made from its category and colour, plus category, colour, seasons, price, purchase date and notes.
- **Levels up as you wear it**: tap “今天穿了 +1” (worn today) to log a wear and the date, from “新收” (new) all the way to “本命” (all-time favourite).
- **Cost per wear**: worked out automatically, with reminders for pieces you have not worn in a long time.
- **Cooling-off list**: wait 3, 7, 14 or 30 days before buying, with the similar and same-colour pieces you already own listed beside it.
- **Collection and badges**: colour collection, category breakdown, outfit combinations and 9 badges.
- **Backup and reset**: export and import JSON, photos included; reset to an empty closet in one click to start from scratch.
- **RMB and JPY**: choose RMB or JPY for each piece as you add it; totals are converted to your stats currency at the rate in Settings.
- **Boutique look**: pure white ground, centred wordmark, a pale stone “window” showing your most-worn piece, product tiles, pill buttons and a drawer that slides in from the right; adapts to phones.
- **Light / dark**: switch with the sun / moon button at the top right; light by default, and the choice is remembered in the browser.
- **Zero dependencies**: the whole app is one `index.html` with no build step.

### Page sections

| Section | Contents |
|---|---|
| Top bar | Navigation on the left, wordmark in the middle, light / dark switch and “+” add button on the right (navigation moves to the bottom on phones) |
| Window | Your most-worn piece; tap to open it |
| Figures | Pieces owned, new this month / monthly limit, total wears, money saved by cooling off |
| Closet · categories | Filter by category, with counts |
| Closet · cards | Number, level, picture, name, category, colour, price, wears, cost per wear, last worn, and the “worn today +1” button; tap the picture to edit |
| Closet · toolbar | Search (name, colour, category, notes), 6 sort orders, season filter, show retired pieces |
| Cooling-off | One card per wanted item: progress, similar and same-colour pieces you own, three questions, “not buying” and “bought” buttons |
| Cooling-off · history | Items given up and bought, and the total saved |
| Collection | Outfit combinations, total spend, average cost per wear, colour collection, category breakdown, badges, best value and neglected pieces |
| Settings | Monthly limit on new pieces, default cooling-off period, stats currency, exchange rate, export / import backup, one-click reset |

### Rules

**Levels** (by number of wears)

| Wears | 0 | 1–4 | 5–14 | 15–29 | 30–59 | 60+ |
|---|---|---|---|---|---|---|
| Level | New | Lv1 Trying out | Lv2 Regular | Lv3 Old friend | Lv4 Darling | All-time favourite |

- **Cost per wear**: price ÷ wears, shown in the piece's own currency.
- **Currency**: every piece and wish keeps its own currency (RMB or JPY). Total spend, spend per category, average cost per wear and money saved are converted to the stats currency at “1 RMB = rate JPY”; when both currencies are mixed the figure gets a “≈”. The rate defaults to 23 and can be changed in Settings. New entries default to the currency you picked last.
- **Neglected**: last worn more than 90 days ago, or owned for more than 30 days and never worn.
- **Outfit combinations**: tops × bottoms (trousers + skirts) + dresses.
- **Cooling-off**: the clock starts when you add the item. “Bought” unlocks when the period ends, or early once all three questions are ticked:
  1. Nothing in my closet can replace it
  2. It goes with at least 3 pieces I own
  3. I would buy it at full price
- **Bought** adds the piece to the closet with the next number. **Not buying** adds its price to the money saved.
- **Badges**: first piece, a real collection (30 pieces), all four seasons, colour collector (10 colours), all-time favourite (one piece worn 60 times), money well spent (a piece under ¥5 per wear), cool head (5 items given up), everyone's been out (every piece worn at least once), disciplined month (new pieces within the monthly limit).

### Backup and import

At the bottom of the Collection page:

| Button | File | Contents |
|---|---|---|
| Export backup | `my-closet-<date>.json` | Every piece, the wish list and settings, photos included |
| Import backup | — | Reads the file above; entries with the same id are replaced, the rest are kept |

**One-click reset**: “清空示例，从零开始” (start from scratch) above the sample closet, or “一键初始化” (reset) in Settings. It deletes every piece and cooling-off record, restores the default limits (3 a month, 7-day cooling-off), keeps the currency and rate and stops showing the sample data. It suggests exporting a backup first, and Undo is available for a few seconds afterwards.

The JSON holds `app: "my-closet"`, `version`, `exported` and a `docs` array of `item`, `wish` and `cfg` records; see the Chinese section for a full example. `cat` is one of `top` `outer` `pants` `skirt` `dress` `shoes` `bag` `acc`; `color` is one of `black` `white` `grey` `beige` `brown` `red` `pink` `orange` `yellow` `green` `blue` `navy` `denim` `purple`. `status` is `own` or `gone`; `state` is `wait`, `skip` or `buy`; `started: true` in `cfg` hides the sample data. `cur` is `CNY` (shown as RMB) or `JPY`; older records without `cur` count as RMB; `cfg.cur` is the stats and default currency and `cfg.rate` the number of yen per yuan. Import validates every field: unknown categories and colours fall back to defaults, dates must be `YYYY-MM-DD`, and photos are accepted only as JPEG, PNG or WebP data URLs.

### Getting started

**Live**: https://shinonome-laboratory.github.io/my-closet/

**Deploy your own copy**

1. Fork this repository (GitHub Pages on the free plan needs a public repository).
2. Set **Settings → Pages → Source** to **GitHub Actions**.
3. Push to `main`, or run **Actions → deploy → Run workflow**.

**Run locally**: open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

### Customising

All at the top of the `<script>` in `index.html`:

| Constant | Contents |
|---|---|
| `CATS` | Categories: id and Chinese name |
| `COLS` | Colours: id, Chinese name and hex value |
| `P` | Drawing for each category (SVG path, 100 × 100) |
| `LV` / `LVN` | Level thresholds and names |
| `QS` | The three cooling-off questions |
| `CURS` | Currencies: display code, Chinese name and decimal places |
| `demo()` | The sample closet and wish list shown on first visit |

### Project layout

```
index.html                    The whole app: data, closet, cooling-off, collection, backup
docs/preview.jpg              README screenshot
.github/workflows/deploy.yml  Deploys to GitHub Pages on push to main
.nojekyll                     Publishes files as they are
```

### Limitations and disclaimer

- Data lives in the browser's localStorage and is lost when you switch browser or device or clear site data, so export a backup regularly. Photos are shrunk to about 420 px, but many photos can still exceed the browser's roughly 5 MB limit.
- When opened as a Claude artifact, data is saved to your own account in the cloud and syncs across devices; there, Export backup copies to the clipboard without photos.
- The garment drawings are illustrations made from category and colour, not the real designs.
- The first visit shows sample data, which disappears once you add your first piece or press “start from scratch”.
- The interface is in Chinese only.

</details>

<details>
<summary><h3>🇯🇵 日本語</h3></summary>

### 概要

「我的衣柜（マイクローゼット）」は、すでに持っている服を整理するためのアプリです。服は 1 着ずつ番号付きの下げ札カードになり、着るほどレベルが上がります。新しい服が欲しくなったら、まず「クールダウン」リストに入れると、同じ種類の服をクローゼットにもう何着持っているかを教えてくれます。集める楽しさを手持ちの服に向ければ、買いたい気持ちも自然と落ち着きます。

- **下げ札カード**：服ごとに番号（No.001 から）、写真またはカテゴリと色から自動で描くイラスト、カテゴリ・色・季節・価格・購入日・メモ。
- **着るほどレベルアップ**：「今天穿了 +1（今日着た）」をタップして着用回数と日付を記録。「新收（新入り）」から「本命（いちばんのお気に入り）」まで上がります。
- **1 回あたりのコスト**：自動で計算し、長く着ていない服をお知らせします。
- **クールダウン**：欲しい物は 3・7・14・30 日待ってから。手持ちの同じ種類・同じ色の服も並べて表示します。
- **図鑑と実績**：色の図鑑、カテゴリ別の内訳、コーディネートの組み合わせ数、9 つの実績バッジ。
- **バックアップと初期化**：JSON の書き出し・読み込み（写真も含む）。ワンクリックで空のクローゼットに初期化し、ゼロから始められます。
- **人民元と日本円**：服ごとに登録時に RMB か JPY を選べます。合計は設定のレートで集計通貨に換算します。
- **ブティック風のデザイン**：真っ白な地、中央のワードマーク、いちばん着た 1 着を飾る淡いグレーの「ウインドウ」、商品タイル、丸いボタン、右から開く編集パネル。スマホ対応。
- **ライト / ダーク**：右上の太陽 / 月のボタンで切り替え。既定はライトで、選択はブラウザに保存されます。
- **依存ゼロ**：アプリ全体が `index.html` 1 枚で、ビルド不要です。

### 画面構成

| セクション | 内容 |
|---|---|
| トップバー | 左にナビ、中央にワードマーク、右にライト / ダーク切り替えと「+」追加ボタン（スマホではナビが下に移動） |
| ウインドウ | いちばん着た 1 着。タップで開きます |
| 数字 | 所持数、今月の新入り / 月の上限、合計着用回数、クールダウンで節約した金額 |
| クローゼット · カテゴリ | カテゴリで絞り込み、枚数つき |
| クローゼット · カード | 番号、レベル、画像、名前、カテゴリ、色、価格、着用回数、1 回あたりのコスト、最後に着た日、「今日着た +1」ボタン。画像をタップで編集 |
| クローゼット · ツールバー | 検索（名前・色・カテゴリ・メモ）、6 種類の並べ替え、季節で絞り込み、引退した服の表示 |
| クールダウン | 欲しい物ごとのカード：経過、手持ちの同種・同色の服、3 つの質問、「買わない」「買った」ボタン |
| クールダウン · 履歴 | 見送った物と買った物、節約した合計金額 |
| 図鑑 | コーデの組み合わせ数、合計金額、平均の 1 回あたりコスト、色の図鑑、カテゴリ別の内訳、実績、コスパの良い服と着ていない服 |
| 設定 | 月に増やせる枚数の上限、クールダウンの初期日数、集計通貨、為替レート、バックアップの書き出し・読み込み、ワンクリック初期化 |

### ルール

**レベル**（着用回数）

| 回数 | 0 | 1–4 | 5–14 | 15–29 | 30–59 | 60+ |
|---|---|---|---|---|---|---|
| レベル | 新入り | Lv1 お試し | Lv2 常連 | Lv3 古い友だち | Lv4 お気に入り | 本命 |

- **1 回あたりのコスト**：価格 ÷ 着用回数。その服自身の通貨で表示します。
- **通貨**：服と欲しい物はそれぞれ通貨（RMB または JPY）を持ちます。合計金額、カテゴリ別の金額、平均の 1 回あたりコスト、節約額は「1 RMB = レート JPY」で集計通貨に換算し、2 つの通貨が混ざるときは数字の前に「≈」を付けます。レートの既定値は 23 で、設定で変更できます。新しく登録するときは前回選んだ通貨が既定になります。
- **着ていない服**：最後に着てから 90 日以上、または購入から 30 日以上一度も着ていない服。
- **コーデの組み合わせ**：トップス数 × ボトムス（パンツ＋スカート）数＋ワンピース数。
- **クールダウン**：登録した時点から数えます。期間が終わると「買った」が押せます。3 つの質問すべてにチェックを入れれば早めに買うこともできます。
  1. クローゼットに代わりになる服がない
  2. 手持ちの服 3 着以上と合わせられる
  3. 定価でも買いたい
- **買った**：服がクローゼットに追加され、次の番号が付きます。**買わない**：価格が節約額に加算されます。
- **実績**：最初の 1 着、コレクション（30 着）、四季がそろった、色のコレクター（10 色）、本命（1 着を 60 回着た）、使い倒し（1 回あたり ¥5 未満の服がある）、冷静の達人（5 点見送った）、全員出番（全部の服を 1 回以上着た）、自制の月（今月の新入りが上限以内）。

### バックアップと読み込み

図鑑ページの下にあります。

| ボタン | ファイル | 内容 |
|---|---|---|
| バックアップを書き出す | `my-closet-<日付>.json` | すべての服、欲しい物リスト、設定（写真を含む） |
| バックアップを読み込む | — | 上記のファイルを読み込みます。同じ ID の項目は上書きされ、それ以外は残ります |

**ワンクリック初期化**：サンプルの上にある「清空示例，从零开始（サンプルを消してゼロから）」、または設定の「一键初始化（初期化）」。すべての服とクールダウンの記録を削除し、上限とクールダウンを既定値（月 3 着、7 日）に戻し（通貨とレートはそのまま）、サンプルも表示しなくなります。実行前にバックアップの書き出しを勧め、実行後も数秒間は「撤销（元に戻す）」できます。

JSON には `app: "my-closet"`、`version`、`exported` と、`item`・`wish`・`cfg` を並べた `docs` 配列が入ります。完全な例は中国語のセクションを参照してください。`cat` は `top` `outer` `pants` `skirt` `dress` `shoes` `bag` `acc` のいずれか、`color` は `black` `white` `grey` `beige` `brown` `red` `pink` `orange` `yellow` `green` `blue` `navy` `denim` `purple` のいずれかです。`status` は `own` または `gone`、`state` は `wait`・`skip`・`buy` のいずれかです。`cfg` の `started: true` はサンプルを表示しないことを表します。`cur` は `CNY`（RMB と表示）または `JPY` で、`cur` のない古いデータは人民元として扱います。`cfg.cur` は集計通貨と登録時の既定通貨、`cfg.rate` は 1 人民元あたりの円です。読み込み時は全項目を検証します：不明なカテゴリと色は既定値に置き換え、日付は `YYYY-MM-DD` のみ、写真は JPEG・PNG・WebP の data URL のみ受け付けます。

### はじめかた

**公開ページ**：https://shinonome-laboratory.github.io/my-closet/

**自分の環境にデプロイ**

1. このリポジトリを Fork します（無料プランの GitHub Pages は公開リポジトリが必要です）。
2. **Settings → Pages → Source** を **GitHub Actions** にします。
3. `main` に push するか、**Actions → deploy → Run workflow** を手動で実行します。

**ローカルで動かす**：`index.html` をブラウザで開くか、フォルダを配信します。

```bash
python3 -m http.server 8000   # http://localhost:8000 を開く
```

### カスタマイズ

すべて `index.html` の `<script>` の冒頭にあります。

| 定数 | 内容 |
|---|---|
| `CATS` | カテゴリ：ID と中国語名 |
| `COLS` | 色：ID、中国語名、カラーコード |
| `P` | カテゴリごとのイラスト（SVG パス、100 × 100） |
| `LV` / `LVN` | レベルのしきい値と名前 |
| `QS` | クールダウンの 3 つの質問 |
| `CURS` | 通貨：表示コード、中国語名、小数点以下の桁数 |
| `demo()` | 初回に表示するサンプルのクローゼットと欲しい物リスト |

### ディレクトリ構成

```
index.html                    アプリ本体：データ、クローゼット、クールダウン、図鑑、バックアップ
docs/preview.jpg              README 用スクリーンショット
.github/workflows/deploy.yml  main への push で GitHub Pages にデプロイ
.nojekyll                     Pages でファイルをそのまま公開
```

### 制約と免責

- データはブラウザの localStorage に保存され、ブラウザや端末の変更、サイトデータの削除で消えます。定期的にバックアップを書き出してください。写真は約 420 px に縮小しますが、枚数が多いとブラウザの約 5 MB の上限を超えることがあります。
- Claude の artifact として開いた場合、データは自分のアカウントのクラウドに保存され、端末間で同期されます。このときの書き出しは写真を含まず、クリップボードにコピーされます。
- 服のイラストはカテゴリと色から描いたイメージで、実際のデザインではありません。
- 初回はサンプルデータが表示され、最初の 1 着を追加するか「ゼロから始める」を押すと消えます。
- 画面は中国語のみです。

</details>
