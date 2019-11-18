Welcome to the M5StickV wiki!

# M5StickV

## 環境構築 - mac

* ポイント
  * 最新のツール(kflash_gui_v1.5.2)では動作しないため、v1.2.5を使用する
  * 書き込みは、できるかぎり遅くする

* mac
  * Catalina 10.15.1

### 書き込みツールの操作

* 下記のサイトよりkflash_gui_v1.2.5をダウンロードする
  * https://github.com/sipeed/kflash_gui/releases/tag/v1.2.5
* 下記のサイトよりファームウェアをダウンロードする
  * https://docs.m5stack.com/#/en/quick_start/m5stickv/m5stickv_quick_start
* ダウンロード後、インストールする
* kflashを起動する
  * 起動できない場合、設定ーセキュリティとプライバシー：一般で実行許可を与える
* macとM5StickVを繋ぐ
  * 正しくつながっていないと認識しない
  * 認識しない場合、コネクタの向きを変えるなり試行錯誤する
* kflashを以下の設定にする
  * <img width="526" alt="スクリーンショット 2019-11-18 20 27 24" src="https://user-images.githubusercontent.com/13715724/69050669-e0471f00-0a45-11ea-87f4-24495250f9d6.png">
* kflash - downloadを実施する
  * すごく時間がかかる（体感で１０分ぐらい？）
  * 完了すると以下の画面
  * <img width="535" alt="スクリーンショット 2019-11-18 20 27 09" src="https://user-images.githubusercontent.com/13715724/69050928-59df0d00-0a46-11ea-9406-b333b1179340.png">

### micro Pythonでの動作

* MaixPy IDE v0.2.4をダウンロードする
  * https://qiita.com/mayfair/items/d1a4ad360670c61ba0fa
  * ↑のHello Worldの CDNに直リンあり
* MaixPy IDEを実施
  * https://qiita.com/mayfair/items/d1a4ad360670c61ba0fa
  * ↑の手順で動作する
  * <img width="1105" alt="スクリーンショット 2019-11-18 20 38 12" src="https://user-images.githubusercontent.com/13715724/69051164-e093ea00-0a46-11ea-9af4-3bbbcd76a9d2.png">


