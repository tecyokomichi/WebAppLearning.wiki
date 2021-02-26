# Amazon Pay ってこんな感じ  
  
今回の全体会議発表タイトルは `Amazon Pay ってこんな感じ` になります  
  
## きっかけ  
きっかけはテクノ HP への1本の問合せメールでした  
ニュージーランドで輸入車検を行っているという方から e-工賃について問合せがありました  
  
```
….

貴社の製品を使用したいと考えているのですが、
支払い方法は振り込み以外にありますでしょうか？
….
```
  
以前にも e-工賃ライセンス料金について、振込以外の支払い方法についての問合せは受けてたことがありましたが、現状できない回答のみで終了していました  
その時には今はできないし振込では使えるのだからと安易に考えていた記憶があります  
そして今回、時間をおいて改めて同じようなお問合せをいただいたわけですが…  
また同じように現状できない回答を繰り返せざるをえない状況でした  
この状況に歯がゆさを覚えどうにか改善したいと思ったところで  
遡ること1年くらい前に開発会議の際に Amazon Pay ってワードが出てたなと思い出したこと  
これがきっかけでした  
  
## Amazon Pay とは  
https://pay.amazon.co.jp/   
Amazon.co.jp のアカウントを持っていれば、登録してある氏名、配送先住所、電話番号、クレジットカードなどの情報を使って Amazon 以外のサイトでもログインやショッピングの支払いができるサービスになります  
導入することで自社 EC サイトで簡単安心な決済ができるようになります  

## Amazon  Pay を自社運営の EC サイトに組み込むには  
- Amazon Pay 対応ソリューションプロバイダを使っている場合には簡単な設定の切り替えで導入が可能
- 上記以外のシステム会社または自社開発の場合はシステム開発が必要 
  
e-工賃に組み込みたいと思ったら、e-工賃は自社開発になるので要システム開発になります  
  
##  どう組み込むか  
まずは Amazon Pay 用にセラーアカウントを作成する必要があります  
が、これが実はすでに作成済だったのでこの作成済アカウントを使用することができました  
https://sellercentral.amazon.co.jp/gp/pyop/seller/mwsaccess/ref=xx_pyopacc_dnav_xx  
  
アカウント作成後の手順について、Amazon Pay サポートからのメールがきてましたので、手順をそこから確認しました  
https://m.media-amazon.com/images/G/09/AmazonPayments/QuickStartGuide.pdf  
  
テスト用のアカウントの登録が必要なので済ませておきます  
https://sellercentral.amazon.co.jp/gp/pyop/seller/testing/ref=xx_pyoptest_dnav_xx?  
  
手っ取り早くじっさいにどう組み込んだらいいかを試すのに `CodeGenerator` というものがありました  
https://go.amazonpayments.com/q7BR0y1Feo0aXe33Q0s800w  
  
セラー ID、クライアント ID を入力して何を使うかを選択して、とするとこちらの入力、選択の状態に応じたコードが生成されます  
  

ここまで試してたものが CV1と呼ばれる現行バージョンのもので、今後は CV2と呼ばれる次期バージョンへの移行が予定されていることを知ります  
http://amazonpay-integration.amazon.co.jp/amazonpay-faq-v2/index.html  
  
Cv1、CV2の違いについては以下で説明されてます  
https://amazon-pay-v2.s3-ap-northeast-1.amazonaws.com/doc/V2_OneTime_APIv2_FirstGuide.pdf  
  
- ITP ( intelligent tracking prevention ) へ対応
- サイトデザインへの影響が減少
-  オーソリのエラー制御が容易に
  
Cookie 依存がなくなったり、ウィジェット組込みがなくなったり、オーソリ制御の複雑な判定ロジックを実装しなくてもよくなったりといった改善がされているようです  
API のレスポンスが CV1では XML  だったものが CV2では JSON に、Amazon への遷移がリダイレクトに統一されたり細かな部分でも改善され CV1と比較した場合より実装しやすくなっているようです  

CV1の終了時期は未定とありますが、いずれ終了するもので対応するよりも今後移行が予定されている CV2で対応しておく方がよりベターだろうと考えました  

ただし CV1では ruby の SDK が準備されていましたが CV2ではまだ準備されていない状態でした  
https://amazonpaycheckoutintegrationguide.s3.amazonaws.com/amazon-pay-api-v2/introduction.html  
  
CV2でサポートされている言語はいまのところ `PHP`  `Java` `.NET`  `Node.js`  のみです  
  
ruby で実装するには  
http://amazonpay-integration.amazon.co.jp/amazonpay-faq-v2/detail.html?id=QA-153  
  
上記サンプルコードを参考に CV2で Amazon Pay を使った支払い処理一連の流れを確認することができました    
  
http://localhost:4567/cart  
   
- ユーザが画面に配置された Amazon Pay ボタンをクリック  
- Amazon にリダイレクトされるので Amazon アカウントでログインする  
- ログイン後に、発送先住所や支払い情報を選択する  
- ユーザの選択確定後にサイトにリダイレクトされる  
    - このとき支払いセッションの ID となる checkoutSessionId がリダイレクト先の URL に付与される
    - 以降の支払い情報の設定や取得にはこの checkoutSessionId を使う
    - checkoutSessionId を使って checkout Session object を取得、届け先住所などを表示する、みたい感じ
- ユーザが購入ボタンをクリックすることで購入意思を表示  
    - 支払額を設定するリクエストを Amazon へ
    - リクエストが成功すると Amazon サイトへのリダイレクト URL がレスポンスで返ってくるのでサイト側でその URL にリダイレクトする
- リダイレクトされて Amazon サイトでオーソリ判定が行われる  
- オーソリ判定処理完了後にサイトへリダイレクトされる  
- サイト側で支払いセッションを完了するリクエストを送信し成功のレスポンスが返ってくれば決済完了
    - カードエラーがある場合は等はこの支払いセッション完了のリクエスト時点でエラーになる
  
## 試してみて
ライセンス購入のハードルを下げることができたらきっとユーザ数も増えるのではなかろうかという期待有り、売上確保につながる改善につなげていきたいです  
  
