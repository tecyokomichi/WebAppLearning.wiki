# e-工賃、日次と月次の処理について
  
## きっかけ
e-工賃関連の毎日の作業と月ごとの作業をやってみて感じたこと考えたこと試したことをお話し  
  
## 日次処理  
毎日の作業  
- e-工賃振込口座入金確認
  - 入金があったら
    - ユーザさんを特定してライセンスを発行
    - ユーザさんにライセンス更新連絡メール送信
    - 売上入金処理
  
入金確認の操作が楽になるように試してみた話  
  
[Selenium IDE](https://www.selenium.dev/selenium-ide/)  
ブラウザの操作を記録再生できる拡張機能  
  
https://chrome.google.com/webstore/detail/selenium-ide/mooikfkahbdckldjjndioackbalphokd  
  
実際に入金を確認できるページにいたるまでの手順を作成  
  
手順を作成したら IDE 上から実行  
  
node を使って実行する  
テストランナーとして  
[selenium-side-runner](https://www.selenium.dev/selenium-ide/docs/en/introduction/command-line-runner)  
```
npm install -g selenium-side-runner  
```
  
chrome で実行したいので必要な Driver として chromedriver  
```
npm install -g chromedriver  
```
    
コマンドプロンプトから実行可能  
```
selenium-side-runner -c “browserName=chrome” check.side  
```
  
これを実行する bat を作成して実行  
  
bat の実行をタスクスケジューラに登録  
    
## 月次処理  
月初の作業  
- e-工賃管理画面からライセンスが切れるユーザ一覧 CSV ダウンロード
- ダウンロードした CSV を処理しやすい感じに調整
- e-工賃管理画面からライセンスが切れるユーザ一さんに更新案内メールを送信
  
## 感想  
e-工賃入金確認売上入金処理をやることでリアルにお金がテクノに入ってくるのを目の当たりにすることができて楽しかった  
e-工賃利用者がもう1桁利用者が増えたら素敵  
  
