# Amazon Pay ってこんな感じ Ⅱ  
  
今回の全体会議発表タイトルは `Amazon Pay ってこんな感じ Ⅱ` となっています  
  
[前回 ( Amazon Pay ってこんな感じ ) ](https://github.com/tecyokomichi/WebAppLearning/wiki/Amazon-Pay-%E3%81%A3%E3%81%A6%E3%81%93%E3%82%93%E3%81%AA%E6%84%9F%E3%81%98) の続編となります  
  
## きっかけ
  
開発会議で e-工賃の現状を共有するために毎週総ユーザ数、ライセンス有効ユーザ数を記録しています  
が、これが前回全体会議以降で600弱からの微減傾向でここのところ570件強あたりを漂っています  
ユーザ数が伸びない要因のひとつにライセンス購入の手段が銀行振込しかないことがありその改善のために Amazon Pay について調べて前回全体会議で紹介したにも関わらず、以降特に改めて対応するでもなく時間だけが過ぎてしまっていました  
常に焦燥感をお腹に抱えたような状態いたのですが、あれどうなったとの社長からの催促もあり、では実際に実装をと考えていたところで Amazon Pay から Amazon Pay 新バージョンリリースの案内がありました  
この機会に e-工賃に支払い方法の追加の具体的対応と思い実際に e-工賃への組込みを試し始めたので今回はこちらの内容で発表をして状況について共有をできたらと考えています  
  
## 前回のおさらい
[前回 ( Amazon Pay ってこんな感じ ) ] の振り返り  
CV1、と呼ばれている当時 Amazon Pay 現行バージョンだったものと CV2と呼ばれている前回時点では次期バージョンだったものをサンプルページを使って紹介していました  
      
## Amazon Pay CV2 と e-工賃 
https://github.com/tecowl/e-coachn/tree/features/introduce_amazonpay/wp2r  
  
組込みにあたっては以下のページを参考にしています    
https://developer.amazon.com/ja/docs/amazon-pay-checkout/overview.html#  
  
https://developer.amazon.com/ja/docs/amazon-pay/intro.html#3-%E9%96%8B%E7%99%BA%E3%83%84%E3%83%BC%E3%83%AB  には SDK とサンプルのところに前回まではなかった Ruby の表示があったので Ruby の SDK も用意されたものだと喜んだのですが…  
残念なことに Ruby についてはサンプルコードの案内のみでした  
https://github.com/amazonpay-labs/amazonpay-sample-ruby-v2  
  
上記を参考に e-工賃の既存のページに Amazon Pay ボタンを組込みます  
  
実際に CV2を組み込んだ画面の遷移についての紹介です  
  
まずはトップ画面、支払い情報部分に AmazonPay ボタンを配置します  
http://localhost:4001/welcome/top   
  
ボタンの設定    
  
- `merchantId` Amazon Pay 事業者アカウント識別子  

- `ledgerCurrency` 指定された出品者IDの登録時に提供された通貨  

- `sandbox` テスト環境指定です  

- `checkoutLanguage` Amazon Pay Hosted pageでボタンとテキストをレンダリングするために使用される言語  

- `productType` 購入者のお届け先と支払い方法を使用した決済を指定します  

- `placement` ウェブサイトへのAmazon Pay ボタンの配置場所です  

- `buttonColor` Amazon Pay ボタンの色の指定です  

- `createCheckoutSessionConfig` Amazon Pay ボタンをレンダリングするにあたり必要なCheckoutSession オブジェクトを作成するために使用するペイロードの設定です  
  
この辺の設定は前回にも少し触れていますが amazon pay Sandbox で設定してる内容を使っている部分になります  
https://sellercentral.amazon.co.jp/external-payments/sandbox/home  
  
  
必要な値は helper に処理を追加して取得するようにしています  
  
アマゾンログイン画面  
ログイン後に支払いに使う情報を選択する画面  
購入ライセンス確認画面
ライセンス購入後画面  
  
決済が正常に終了した時点で送信される購入ありがとうございますメールを送信  
  
##  今後について
この会議くらいをメドに新機能としてのリリースができる状態にまで持っていければと考えていたのですが…  
実は実装にあたってまだ解決ができてない問題があって Amazon Pay のサポートを受けている問題解決をはかっているような状態です  
またエラー処理がまだサンプルのままだったりで考えないといけないことがまだ残っている状態です  
トライ&エラーの繰り返しになるのではと予想しますがリリースにこぎつけることで売上の確保に繋がるようにしていきたいと考えています  

