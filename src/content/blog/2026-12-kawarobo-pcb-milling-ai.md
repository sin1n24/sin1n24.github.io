---
title: "レパードの再起動を追うために、AIに設計させた基板を手持ちのCNCで削ってみた"
date: 2026-12-07
categories: ["かわロボ", "技術"]
image: "/img/blog/pcb-mill-assembled.webp"
relatedProducts: ["B0BYSB66S5", "B07D9BZQDX", "B07BYMF61P", "B0G8KLZ7JF"]
---

**#かわロボアドカレ26** #回路 #AI #試作

この記事は「[かわロボAdventカレンダー2026ベテラン](https://adventar.org/calendars/12837)」「[#かわロボアドカレ26](https://sin1.studio/blog/2026-11-01-kawarobo-advent-calendar-2026/)」の記事です。

レパード（私のかわロボ機体）の制御基板を、Claude Code（AIのプログラミング支援ツール）に設計してもらい、手持ちのCNCで削って作りました。末尾に作り方も載せてます。

![切削した基板に Stamp-S3Bat を載せたところ](/img/blog/pcb-mill-assembled.webp)

切削そのものの手順や細かいはまりどころは[前回の記事](/blog/pcb-milling-with-claude/)にまとめたので、この記事ではかわロボ目線で「なぜ作ったか」「やってみてどうだったか」を書きます。

## レパードの制御基板のこれまで

- 2023年：[かわロボ用 新型制御基板を作りました](/blog/2023-09-05-233955/)
- 2024年：[JLCPCBでかわロボ本大会用基板を作ってもらいました](/blog/2024-08-29-234949/)（本大会のルールに合わせてアンテナ外付けのESP32に変更）
- 2024年：[ESP32による かわロボ用多機能制御基板の紹介](/blog/2024-12-19-000517/)（機能の紹介）
- 2026年：今回の基板（M5StampS3 → Stamp-S3Bat）

## なぜ作ったか：ごくまれな再起動の原因を追いたい

レパードは、試合中にごくまれに再起動することがありました。まれにしか起きず、しかも家では再現せず試合中しか発生しないので、原因を絞り込めません。そこで、**原因を追うための基板**として作り直すことにしました。

マイコンは [M5Stack Stamp-S3Bat](https://docs.m5stack.com/ja/core/Stamp-S3Bat) に乗り換えました。理由は次の通りです。

- **電源を分けられる**：LiPoを直接つなげるので、制御系の電源を駆動系と分けられます。駆動系の電圧が落ちても制御系は生き残るかどうかで、原因を切り分けられます。（充電もしやすいです）
- **電源が落ちてもログが残る**：制御系が自前のバッテリーで動くので、主電源が落ちた瞬間の様子もログに残せます。
- **シールド缶で覆われている**：樹脂の外装カバーを外すと、中はシールド缶で覆われています。ノイズ源に近くでもノイズに強いことを期待しています。
- **アンテナを外せる**：アンテナはIPEX-4コネクタでつながるFPCアンテナなので、外すことができます。（「外部との通信機能を持っていないマイコン」が前提だった以前のルールにも対応）

## 本大会で使えるか

この基板は原因を追うためのもので、今のところ本大会で使う予定はありません。ただ、LiPoもアンテナも外せるので、出場自体はできるはずです。

2026年（第31回）の[競技規則](https://kawasaki-sanshinkaikan.jp/robo/31st/battle/rule.html)では、通信機能を備えたマイコンを載せること自体は規制されておらず、無線通信機能を使わなければよいことになっています（第9条第3項）。以前は「外部との通信機能を持っていないマイコン」が前提だったので、Wi-Fi内蔵のマイコンも載せやすくなりました。それでも、無線を使っていないことを確かめやすいように、本大会用に作るならアンテナを外せることがはっきりしているマイコンをおすすめします。たとえば [Seeed Studio XIAO ESP32S3](https://wiki.seeedstudio.com/ja/xiao_esp32s3_getting_started/) は基板上にアンテナが無く、U.FLコネクタに付属のアンテナを挿して使う作りなので、外すのが簡単です。

<a class="link-card" href="https://www.amazon.co.jp/dp/B0BYSB66S5/?tag=sin1n24-22" target="_blank" rel="noopener noreferrer sponsored"><img class="link-card-image" src="https://m.media-amazon.com/images/I/51FJC0GLipL.jpg" alt="" loading="lazy" /><span class="link-card-body"><span class="link-card-title">Seeed Studio XIAO ESP32S3</span><span class="link-card-domain">amazon.co.jp</span></span></a>

## 切削で作る良さ

- **手持ちのCNC（HAKU）ですぐ作れる**：データ作成込みで数十分で基板が手に入ります。発注して届くのを待つ必要がありません。
- **材料が安い**：紙フェノールの片面基板なので、失敗しても気になりません。
- **エッチング液がいらない**：液の準備も廃液の処理も不要です。
- **作り直しが早い**：練習会や学園祭の前日夜でも、直したデータをすぐ削り直せます。

![切削中の様子](/img/blog/pcb-mill-cutting.webp)

工具はφ0.5のフラットエンドミル1本だけで、溝も穴も外形も削ります。GNDは配線せず、溝の残りの銅箔をそのまま使うベタアースです。

<a class="link-card" href="https://www.amazon.co.jp/dp/B07D9BZQDX/?tag=sin1n24-22" target="_blank" rel="noopener noreferrer sponsored"><img class="link-card-image" src="https://m.media-amazon.com/images/I/31JwXkjVITL.jpg" alt="" loading="lazy" /><span class="link-card-body"><span class="link-card-title">PPLS 回路基板用 切削 エンドミル 超硬刃 先端直径:0.5mm 3本入</span><span class="link-card-domain">amazon.co.jp</span></span></a>

<a class="link-card" href="https://www.amazon.co.jp/dp/B07BYMF61P/?tag=sin1n24-22" target="_blank" rel="noopener noreferrer sponsored"><img class="link-card-image" src="https://m.media-amazon.com/images/I/21qZU6NPvEL.jpg" alt="" loading="lazy" /><span class="link-card-body"><span class="link-card-title">片面銅箔生基板 FR-1紙フェノール銅張積層板（板厚・サイズ選択式）</span><span class="link-card-domain">amazon.co.jp</span></span></a>

## AIに任せたこと、人が確かめたこと

今回の基板はシンプルなものなので、基板データ、FW（ファームウェア）のピン配置変更、Gコード（工作機械を動かす命令）、組立図まで、データ作りはほぼ任せられました。一方で、機械に載せる前の確認は人の目が必要でした。実際にはまったことを、確認項目にまとめておきます。

| 確認すること | 実際に起きたこと |
|---|---|
| 板厚はノギスで測る | AIが1.6mmと決めつけ、実物は1.0mm。捨て板まで削る所だった |
| フットプリントは寸法図と実測で確かめる | 同じ名前の部品でも版違いで列の間隔が1.5mmずれ、モジュールが挿さらなかった |
| Gコードの座標に小数点を付ける | `Y10` が0.010mmと読まれ、原点へ切り込んだまま動く経路になっていた |
| 制御ソフトが読めない書き方をしない | 先頭のコメント行でMach3が止まった |
| 切り込み深さは基板の反りも見て決める | 0.10mmでは基板の半分に溝が入らなかった |
| 外形のタブは切ってから外す | むしり取ったら銅箔が剥がれた |

フットプリントの間違いは、発注前の2層基板データにもありました。先に1層を削って確かめておいて良かったです。今回の失敗を受けて、削る前にGコードを自動で検査するスクリプトも作ってもらいました。板厚はノギスで測るだけなので、削る前に必ず測りましょう。

<a class="link-card" href="https://www.amazon.co.jp/dp/B0G8KLZ7JF/?tag=sin1n24-22" target="_blank" rel="noopener noreferrer sponsored"><img class="link-card-image" src="https://m.media-amazon.com/images/I/41xWGscffuL.jpg" alt="" loading="lazy" /><span class="link-card-body"><span class="link-card-title">デジタルノギス 150mm</span><span class="link-card-domain">amazon.co.jp</span></span></a>

## ピットで便利な組立図

片面基板にはシルク（印刷された文字）が無いので、どの穴が何の端子か分からなくなります。そこで、部品面と、左右反転した切削面の組立図を作ってもらいました。

![実装面の組立図](/img/blog/pcb-mill-board_component_side.svg)

![切削面の組立図（左右反転）](/img/blog/pcb-mill-board_copper_side.svg)

この図はFWにも組み込んであり、基板のローカルサーバーからスマホで開けます。会場で配線を確かめたいときに便利です。

## 結果：中大杯で実戦投入

11/1の中大杯で実戦投入しました。

気になっていた再起動の内最近頻発していたのは、結局**電源系の接触不良**が原因で、基板とは関係ありませんでした。とはいえ、これまで通りごく稀な再起動はあるかもしれないので、この基板でログを取りながら引き続き確認します。原因を追える基板があると、次に起きたときに切り分けられるので安心です。

## 公開しています

Gコードの生成スクリプトと検査スクリプト、Claude Code 用の手順書（スキル）、組立図を GitHub で公開しています。部室や自室にCNCがある方の参考になれば幸いです。

**GitHub：[sin1n24/pcb-mill-mach3](https://github.com/sin1n24/pcb-mill-mach3)**

## みなさんもぜひ

基板は「発注して届くのを待つもの」と思われがちですが、CNCがあれば、データを作ったその日のうちに手元で削れます。データ作りもAIに手伝ってもらえるので、思ったよりずっと気軽です。部室や自室にCNCがある方は、ぜひ自分のロボットの基板を削ってみてください。作ってみたら、ぜひ記事やSNSで教えてください。かわロボの会場で、削った基板を見せ合えたら嬉しいです！
