# Index
[**Graphs　グラフの操作方法**](#Graphs)

[**Menu　メニューの操作方法**](#Menu)
1. [> File](#Menu-File)
2. [> Filter](#Menu-Filter)
3. [> Simulator](#Menu-Simulator)
4. [> View](#Menu-View)
5. [> Download](#Menu-Download)
6. [> Bottom detail graph](#Menu-BottomDetailGraph)
7. [> Help](#Menu-Help)

[**Simulator　シミュレーターの操作方法**](#Simulator)
1. [Simulator-scenario　サンプルシミュレーターのシナリオ](#Simulator-scenario)
2. [Simulator-JSON　シミュレーターのJSON構文仕様](#Simulator-JSON)

***
## Graphs
グラフの操作方法　[↑](#)
--------------------------------------

_Under construction_


***
## Menu
メニューの操作方法　[↑](#)
--------------------------------------

### Menu-File
メニュー／Fileの操作方法　[↑](#)
-------------------

### Menu-Filter
メニュー／Filterの操作方法　[↑](#)
-------------------

### Menu-Simulator
メニュー／Simulatorの操作方法　[↑](#)
-------------------
TAT log diver を起動すると、サンプルシミュレーションシナリオ１を初期表示します。
- **Simulate** ボタン：指定したシミュレーションシナリオを実行しグラフを表示します。
- **JSON Editor(Open/Close)** ボタン：シミュレーションシナリオ編集画面を開きます／開いている変種画面を閉じます
- **サンプルシナリオ選択機能** ：サンプルシナリオを選択します。異なるシナリオを選択したタイミングでシミュレーション実行しグラフを再描画します。

### Menu-View
メニュー／Viewの操作方法　[↑](#)
-------------------

### Menu-Download
メニュー／Downloadの操作方法　[↑](#)
-------------------

### Menu-BottomDetailGraph
メニュー／Bottom detail graphの操作方法　[↑](#)
-------------------

### Menu-Help
メニュー／Helpの操作方法　[↑](#)
-------------------


***
## Simulator-scenario
サンプルシミュレーターのシナリオ　[↑](#)
--------------------------------------

* 1 hour with table(B) lock.
> online[100-500ms 2-5tps]：レスポンス100～500ミリ秒のオンライン取引を２～５tpsで発行

> batch[2-5sec evry3min]：処理時間２～５秒のオン中バッチ取引（DB更新あり）を３分毎に起動

* for test
> デグレードテスト用シナリオ（描画バリエーションの網羅率の高い短いシナリオ）


***
## Simulator-JSON
シミュレーターのJSON構文仕様　[↑](#)
--------------------------------------

_Under construction_
