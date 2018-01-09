Welcome to the madaaru-mk2 wiki!

# 【重要】WrappedHttpClientクラスについて
従来のHttpClientクラスをラップしたWrappedHttpClientクラスを用意しています  
このクラスでユーザ認証を行う処理を実装する予定です  
今後はこちらを利用するようにお願いします   
また、コピペしてくる場合は置換をお願いします(右クリックのクイック修正で変えてくれる)  
例として、GetObjectsやPostJsonクラスを見るとわかりやすいと思います。

# Tips
### InitializeComponent();の赤線  
madaaru_mk2PageのInitializeComponent();に赤線が付くバグ  
エラー文章: Use expression body for constructors   
http://www.nuits.jp/entry/2016/05/20/215912  

**最も簡単な解決法: 気にしない **

### GetJsonからGetObjectsに改名
GetObjectsに改名したのでコピペしてくるときは適宜書き換えておいてください
GetJson gj = new GetJson();から  
GetObjects go = new GetObjects();に変えましょう  

### 新しいクラスを追加したい時のファイルの追加について
新しいページを追加したい時  
Forms=>フォーム ContentPage Xamlを選択  
  
新しいクラスを追加したい時  
General=>空のクラス

# DependencyServiceを呼び出す方法
DependencyServiceとは、Formsで実装できない機能を、iOS,Androidそれぞれにネイティブで実装して,それを同じコードで呼べるようにしたもの

### トースト通知
DependencyService.Get<IMyFormsToast>().Show("Write " + string + "Messege here");  

主にユーザにエラーを知らせたり、デバッグで使用することを想定  
*iOS版ではトースト表示が短くてすべて表示できないバグあり  
=>iOSのMyFormsToast.csの「トーストのサイズ(固定)」のところを動的に変えるように変更すれば良さそう（誰か！）
### ローカル通知
DependencyService.Get<INotificationService>().On("タイトル", "SubTitle", "本文");  

ちなみに、Androidでタイトルとサブタイトルがどのよな関係で表示されるかはやってみないとよくわかない


# 各ページの役割について

ページの遷移先については写真を見たほうがわかりやすいです

### App
アプリ起動して呼ばれる最初のクラス  
最初に表示するページ(LoginPage)をここで呼ぶ

### LoginPage
Loginするページ  
MainPageを呼ぶ

### madaaru_mk2Page(MainPage)
購入済みリスト(BoughtListPage)、買うものリスト(BuyThingListPage)、Log-in,Log-outなどのボタンを配置

### BoughtListPage
購入済みの商品のリストを表示  
購入したものを登録するための＋ボタンを配置  
＋ボタンでChoiceShopPageを呼ぶ

### ChoiceShopPage
店の一覧を表示（選択可能にする）  
登録する商品の買った店を選択する  
選択した店の情報を持って次のページに行く

### ScanBoughtThingPage
ただのスキャンページ  
ZXingのスキャンライブラリを使うと起動するのでソリューション上に特にファイルはない

### ManualInputBoughtThingPage
サーバがjancodeで商品名を取得できなかった場合、ユーザに商品名等を編集してもらう
BoughtThingResultEditPageに遷移

### BoughtThingResultEditPage
商品名の結果を表示する  
商品の個数を入力してもらう
BoughtThingConcernPageへ


### BoughtThingConcernPage
商品情報の確認ページ  
場合によっては次のCompleteBoughtThingPageと統合してもいいかも？

### CompleteBoughtThingPage
Postのタイミングをよく考えること  
内容の確認して「おわり」,「もう一度」を押して貰う  
おわりが押された場合購入済みリストに戻る  
もう一度の場合はスキャン画面に

### BuyThingListPage
買うものリストを表示  
買うものリストを追加するための＋ボタンを配置  
+ボタンが押されたらしたに書いてあるDisplayActionSheetを呼ぶ

### DisplayActionSheet(新規作成方法を選択する用)
「すでにあるリスト」「スキャンから」「自分で入力」の３選択肢を表示  
それぞれの選択肢に対応したページに遷移する

### ChoiceFromBoughtThingPage
データベースからuserIDを元に過去に登録した商品を検索し、引っ張ってくる  
それらをリスト表示して１つ選択できるようにする  
商品情報を作ったらそれを持ってConcernBuyThingPageに遷移する

### ScanBuyThingPage
スキャンして商品名を引っ張ってくる  
nullの場合下の(ManualInputBuyThingPage)ページに遷移する  
商品情報を作ったらそれを持ってConcernBuyThingPageに遷移する

### ManualInputBuyThingPage
自分で入力するためのUIページ  
商品情報を作ったらそれを持ってConcernBuyThingPageに遷移する

### ConcernBuyThingPage
内容の確認画面  
「もう一度」「OK」ボタンを配置  
「もう一度の場合」は直ぐに買うものリストページ(BuyThingListPage)に遷移する  
「OK」の場合は、PostしてDisplayAlartでPostの処理が完了したことを知らせてBuyThingListPageに遷移する

### DisplayAlart(サーバに登録が完了したことを知らせる用)
サーバに登録が完了したことを知らせる