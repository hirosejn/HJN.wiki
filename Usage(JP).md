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

[**Simulator　シミュレーションシナリオの仕様**](#Simulator)
1. [Simulator-01　サンプル01(1 hour with table block.)の仕様](#Simulator-01)
2. [Simulator-99　サンプル99(for test)の仕様](#Simulator-99)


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
## Simulator
シミュレーションシナリオの仕様　[↑](#)
--------------------------------------

### Simulator-01
サンプル01(1 hour with table block.)の仕様　[↑](#)
-------------------

* 1 hour with table block.
> online[100-500ms 2-5tps]：レスポンス100～500ミリ秒のオンライン取引を２～５tpsで発行
> 
> batch[2-5sec evry3min]：処理時間２～５秒のオン中バッチ取引（DB更新あり）を３分毎に起動

{
"log" : 1,
> エラーログのみ出力　：log（任意、デフォルト3）:詳細ログ出力指定(0:なし, 1:エラー時のみ, 2:+ETAT, 3:+push/pop, 4:+HOLD/FREE)

"start" : "2017/01/02 00:00:00.000",
"end"   : "17.0*h",
> シミュレーション開始時刻/終了時刻",

"resources" : [
> システム構成定義： "type:リソース名、thread:最大同時hold数、timeout：holdタイムアウト時間"、q:最大hold待ち数、qWait:最大hold待ち時間"

  {"type" :"WEB", "thread":1024,"timeout":"300*sec", "q":1280, "qWait":0},
> WEBサーバ：1024スレッド、タイムアウトエラー：300秒、スレッド溢れ時：即時エラー

  {"type" :"AP",  "thread":20,  "timeout":"300*sec", "q":1280, "qWait":0},
> APサーバ：20スレッド、タイムアウトエラー：300秒、スレッド溢れ時：即時エラー

  {"type" :"DB",  "thread":10,  "timeout": "10*sec", "q":10,  "qWait":"10*sec"}
> DBサーバ：10スレッド、SQL処理タイムアウトエラー：10秒、コネクションプール：10個、コネクション取得待ち：10秒でエラー

],

"models" : [
>  "models:clientsで指定するモデル名(model)の定義、以下modelsで指定できる項目",
> 
>  "baseModel:複数リソースのsequenceをまとめて宣言できる、sequenceに展開した後処理される、任意指定",
> 
>  "sequence:指定された順にリソースを取得する、配列内に複数指定可、sequenceも複数指定可",
> 
>  "hold：リソース名、holds(baseModelのみ指定可）：リソース一覧、各々にtat/tatMinが適用される",
> 
>  "tat/tatMin：リソースの取得に要する平均/最小時間、tatMinのデフォルトはtat",
> 
>  "　　　　　　★注：tatはリソースの使用時間ではない、リソース使用時間を指定す場合はfreeで指定",
> 
>  "数値はミリ秒単位、*ms,*sec,*min,*h,*day 指定可",
> 
>  "times：繰返し回数",
> 
>  "thinkTime/thinkTimeMin：繰返し時の間隔の平均/最小時間、thinkTimeMinのデフォルトはthinkTime",
> 
>  "free：[リソース名の配列]、指定リソースを開放する、free指定の無いリソースはシーケンスの最後にfreeされる",

  { "ON-1" : {
    "times": 60, "thinkTimeMin":"3*sec", "thinkTime": "10*sec",
    "baseModel":  {"holds": ["WEB","AP","DB"], "tatMin": "2*ms", "tat":"5*ms"},
    "sequence": [
      {"tatMin":30, "tat":50, "note":"select A"},
      {"tatMin":50, "tat":50, "note":"updateB", "hold":"TBL_B"},
      {"tatMin":80, "tat":100,"note":"updateC", "hold":"TBL_C"}
    ]}},
> オンライン取引１(ON-1)：１取引あたり3～10秒毎に60リクエスト発行、Web-AP-DBの３層AP、各レイヤ呼出し時に2～5msの通信遅延あり、
>　処理内容 30～50ms 参照排他なしSQL　＞　50ms TBL_B排他SQL　＞ 80~100ms TBL_C排他SQL（更新処理を想定）

 { "ON-2" : {
    "times": 60, "thinkTimeMin":"500*ms", "thinkTime": "1*sec",
    "baseModel":  {"holds": ["WEB","AP","DB"], "tatMin": "2*ms", "tat":"5*ms"},
    "sequence": [
      {"tatMin":"100*ms", "tat":"500*ms", "hold":""}
    ]}},
> オンライン取引２(ON-2)：１取引あたり500ミリ秒~1秒毎に60リクエスト発行、Web-AP-DBの３層AP、各レイヤ呼出し時に2～5msの通信遅延あり、
>　処理内容 100～500ms 排他なし（一覧参照処理を想定）

 { "BATCH-1" : {
    "baseModel":  {"holds": ["DB"], "tatMin": "2*ms", "tat":"5*ms"},
    "sequence": [
      {"tatMin":"2*sec","tat":"5*sec","note":"updateB","hold":"TBL_B"}
    ]}}
> バッチ取引２(BATCH-1)：１取引あたり１ジョブ、DB更新のみ、各レイヤ呼出し時に2～5msの通信遅延あり、
> 処理内容 2～5秒 TBL_Bを排他（長時間トランザクションのオン中バッチを想定）

],

"clients" : [
>  "clients：仮想アプリケーションの起動クライアントの定義",
>  "num:作成クライアント数、start～endの間で、ランダム（指数分布）に指定回数起動する",
>  "start/end:仮想クライアント作成/終了時刻、先頭で宣言したstartからの相対時刻",
>  "model:modelsで宣言したモデル名",
>  "user:user+通番 のユーザ名で仮想クライアントが作成される",

  {"num":100,"start":"16.0*h", "end":"17.0*h", "model":"ON-1",  "user" :"userU", "message":"select A update B,C"},
> 16:00～17:00 に、userUが、ON-1（更新系）を100回発行

  {"num": 20,"start":"16.5*h", "end":"16.6*h", "model":"ON-1",  "user" :"userT", "message":"select A update B,C 【増】"},
> 16:30～16:36 に、userTが、ON-1（更新系）を20回発行（一時的取引集中）

  {"num":100,"start":"16.0*h", "end":"17.0*h", "model":"ON-2",  "user" :"userS", "message":"排他なし(WEBのみ)"},
> 16:00～17:00 に、userSが、ON-2（参照系）を100回発行

  {"num": 20,"start":"16.0*h", "end":"17.0*h", "model":"BATCH-1","user":"userB", "message":"バッチ処理 update B＊＊＊＊＊"}
> 16:00～17:00 に、userBが、BATCH-1（更新系）を20回発行

]
}
> 

### Simulator-99
サンプル99(for test)の仕様　[↑](#)
-------------------

> デグレードテスト用シナリオ（描画バリエーションの網羅率の高い短いシナリオ）
