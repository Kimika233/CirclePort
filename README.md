# CirclePort

## [▶ ブラウザで開く · 直接使用 · Open CirclePort](https://1786958869shindou-ctrl.github.io/CirclePort/)

**スマホ・タブレット・PC 対応　·　无需下载或解压　·　No sign-in required**

[日本語](#日本語)　/　[简体中文](#简体中文)　/　[English](#english)

## 日本語

CirclePort は、同人誌即売会で使えるレジ・在庫管理ツールです。新刊とグッズを単品でもセットでも頒布でき、会計のたびに各商品の残数が更新されます。イベント終了後は出品者別に売上を確認できます。

### まずはデモでお試しください

[CirclePort を開く](https://1786958869shindou-ctrl.github.io/CirclePort/) → 右上の **Language → 日本語** を選択。スマホやタブレットでは、普段使うブラウザで開いてブックマークすると次回もすぐに使えます。

初回はデモ商品が表示されます。「レジ」で「星屑セット」を1点選び、5,000円を預かった場合の会計を試してみてください。販売価格は2,300円、お釣りは2,700円です。会計後に「履歴 → 取消」を選ぶと、セットに含まれる各商品の在庫が戻ります。

### イベント当日の使い方

1. **準備** — 右上のスライダーアイコンから「設定 → 新規作成」を開き、イベント名、サークル名、通貨（JPY / CNY）を設定します。
2. **商品登録** — 「商品 → 商品追加」で商品名、出品者、販売価格、原価、在庫数を入力します。画像は任意です。「セット追加」では組み合わせと点数、セット価格を指定します。
3. **会計** — 商品をタップして数量を調整します。スマホでは画面下部からカートを開きます。「お会計」で支払い方法を選び、実際に代金を受け取ってから「入金を確認」を押します。決済自体は別途行ってください。
4. **精算** — 「精算」で売上・粗利と出品者ごとの内訳を確認し、CSV を出力します。セットの売上は指定した1人に計上され、原価は構成商品の合計です。出展料などの共通経費は含みません。
5. **次回の出展** — 「イベント管理 → イベント追加」で商品と残数を引き継げます。新しいイベントの注文はゼロから始まり、以降の在庫は別々に管理されます。

### 保存・端末変更・オフライン利用

- **イベント終了後**は「イベント管理 → 全イベント保存 JSON」でファイルを保存し、別の場所にも保管してください。CSV は集計用で、復元には使えません。
- **端末やブラウザを変えるとき**は、移行先で「設定 → 復元 JSON」を選択します。各イベントがコピーとして追加されます。元の記録は上書きされません。
- **オフラインで使うとき**は、事前に「設定 → オフライン版 HTML」から単一ファイルを保存し、会場で使う端末で開けるか確認してください。オンライン版のデータは JSON で移します。
- データは端末のブラウザ内（IndexedDB）に保存されます。クラウド同期はありません。会計には1台の端末と1つのタブを使い、プライベートブラウズは避けてください。ブラウザのデータを消去するとローカルの復元ポイントも消えます。

## 简体中文

CirclePort 是为同人展摊位设计的收银和库存管理工具。单品和套装共用库存，卖出套装后自动扣除对应单品。撤展时可按成员查看销售额和毛利。

### 先试卖一单

[直接打开 CirclePort](https://1786958869shindou-ctrl.github.io/CirclePort/)，点击右上角 **Language → 简体中文**。手机、平板和电脑都可以直接用，建议收藏这个链接。**不需要下载仓库 ZIP，也不用解压。**

首次打开时，在演示摊位点一次「星屑セット」。结账时选择现金，输入实收 5,000 日元。套装售价为 2,300 日元，应找零 2,700 日元。确认后进入「订单 → 撤销」，套装里的单品库存就会恢复。

### 正式出摊

1. **开摊** — 点击右上角滑杆图标，选择「摊位设置 → 新建空白摊位」，填写展会名、摊位名，选择日元或人民币。
2. **登记商品** — 在「商品 → 新增商品」中填写名称、归属成员、售价、单件成本和库存，图片可选。用「新增套装」设置组合、每种商品的数量和套装价。
3. **收银** — 点击商品加入订单，调整数量。手机上从底部打开订单。点击「结账」选择支付方式，实际收到款项后再点「确认已收款」。应用只记账，不代收款。
4. **结算** — 在「结算」查看销售额、毛利和各成员明细，导出 CSV 对账。套装销售额归指定的一名成员，成本为单品成本合计，毛利未扣除摊位费等公共开支。
5. **下一届** — 在「展会管理 → 新建展会」复制商品和余量。新展会订单从零开始，之后两届库存互不影响。

### 备份、换设备与离线使用

- **每次撤展后**，点击「展会管理 → 备份全部展会 JSON」，确认下载成功并另存一份。CSV 只用于对账，不能恢复数据。
- **换设备或浏览器**，在新设备打开「摊位设置 → 恢复 JSON」，选择备份文件。恢复会添加独立副本，不覆盖原记录。
- **现场网络不稳定**，提前从「摊位设置 → 下载离线版 HTML」保存单文件，无须解压。请先在现场要用的设备上试开。线上和离线版之间用 JSON 转移数据。
- 数据保存在当前浏览器的 IndexedDB 中，不会跨设备同步。请用一台设备、一个标签页收银，避免无痕模式。清除浏览器数据也会删除本机恢复点。

## English

CirclePort is a browser-based register and inventory tracker for artists selling at conventions. Singles and bundles draw from the same stock. At the end of the event, you can review sales and gross profit by artist.

### Try a demo sale

[Open CirclePort](https://1786958869shindou-ctrl.github.io/CirclePort/) and select **Language → English** in the upper right. Bookmark the link on your phone, tablet or computer. No ZIP download or installation is required.

On your first visit, tap **星屑セット** once in the demo booth. At checkout, enter ¥5,000 in cash. The bundle costs ¥2,300, so the change is ¥2,700. Confirm the demo sale, then choose **Orders → Void** to return each item to stock.

### Run a booth

1. **Set up** — Open the sliders icon in the upper right, then choose **Settings → New empty booth**. Enter your event and booth names and select JPY or CNY.
2. **Add products** — Under **Products → Add product**, enter the name, owner, price, unit cost and stock. Images are optional. Use **New set** to specify the items, quantities and bundle price.
3. **Record sales** — Tap products and adjust quantities. On phones, open the order from the bottom bar. Select **Checkout** and choose a payment method. Collect payment separately before tapping **Confirm payment**.
4. **Reconcile** — Open **Payouts** for sales, gross profit and totals by owner. Export CSV for your records. Bundle revenue goes to one designated owner. Costs include all items in the bundle and exclude shared expenses such as booth fees.
5. **Start the next event** — Choose **Events → New event** to copy products and remaining stock. The new event starts with no orders. Subsequent stock changes are independent.

### Backups, device transfers and offline use

- **After each event**, choose **Events → Backup all JSON**. Verify the download and keep a separate copy. CSV reports cannot restore your data.
- **To switch devices or browsers**, use **Settings → Restore JSON** on the destination. This adds separate copies of the events and preserves existing records.
- **For offline use**, save **Settings → Offline copy HTML** in advance and test the file on your event device. Use JSON to transfer records between the hosted and offline versions.
- Data stays in your browser’s IndexedDB. There is no cloud sync. Use one device and one tab for sales, avoid private browsing and back up before clearing browser data. Clearing site data also removes local snapshots.

---

**v0.5** · HTML / CSS / JavaScript / SVG · 開発には生成AIを使用しています。开发过程中使用了生成式 AI。Developed with generative AI assistance.
