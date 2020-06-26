# 音声認識と SMS 発信をためしてみた
  
## 音声認識  
きっかけは https://github.com/tecowl/AutoAnswer/issues/2921 です  
ブラウザで音声認識を試すとしたらどんなのがあるかなと  
  
- [Google Cloud Speech API](https://www.google.com/search?rlz=1C5CHFA_enJP797JP797&sxsrf=ALeKk00Up-WUZzyrhtReWl14PnrFwLFq3Q%3A1593070472015&ei=iFP0XrU-y9uHA4PXnNAE&q=Google+Cloud+Speech+API&oq=Google+Cloud+Speech+API&gs_lcp=CgZwc3ktYWIQAzIECCMQJzICCAAyAggAMgIIADICCAAyAggAMgIIADICCABQ3a4BWN2uAWDotAFoAHAAeACAAX6IAfABkgEDMC4ymAEAoAECoAEBqgEHZ3dzLXdpeg&sclient=psy-ab&ved=0ahUKEwi1otj8uZzqAhXL7WEKHYMrB0oQ4dUDCAw&uact=5)
- [Microsoft Azure Text to Speech API](https://www.google.com/search?rlz=1C5CHFA_enJP797JP797&sxsrf=ALeKk03GCsb-pxNCkCkCOhymzctRlYc-PQ%3A1593070415291&ei=T1P0XvKuEdLN-Qa76LDoCg&q=Microsoft+Azure+Text+to+Speech+API&oq=Microsoft+Azure+Text+to+Speech+API&gs_lcp=CgZwc3ktYWIQAzICCAA6BAgjECdQy64DWMuuA2DZtQNoAHAAeACAAeYBiAHzBJIBBTAuMy4xmAEAoAECoAEBqgEHZ3dzLXdpeg&sclient=psy-ab&ved=0ahUKEwiyktLhuZzqAhXSZt4KHTs0DK0Q4dUDCAw&uact=5)
- [aws Amazon polly](https://www.google.com/search?rlz=1C5CHFA_enJP797JP797&sxsrf=ALeKk031UmpLvYrvOasqJFJY673IbRE88g%3A1593070410995&ei=SlP0XoCyPNml-QbDjYCYBg&q=aws+Amazon+polly&oq=aws+Amazon+polly&gs_lcp=CgZwc3ktYWIQAzIECCMQJ1DOEljOEmCwHGgAcAB4AIABggGIAd0BkgEDMS4xmAEAoAEBqgEHZ3dzLXdpeg&sclient=psy-ab&ved=0ahUKEwiA_8vfuZzqAhXZUt4KHcMGAGMQ4dUDCAw&uact=5)
  
有名どころだとこんな感じ    
  
ですが今回は時間的にも少々厳しいものがあったのでもっと手軽に簡単に試せるものがないかと  
  
### Web Speech API
少し調べ出したところで[Web Speech API](https://developer.mozilla.org/ja/docs/Web/API/Web_Speech_API)というものがあることを知ります  
  
- Web ページで、ブラウザの音声認識(マイクの音声を文章に変換)、音声合成(文章を読み上げる)機能を使うためのAPI
- Web サービスではないので非常にお手軽に使える(登録、認証キー、利用料金一切不要)
- ちょこっとした JavaScript の知識があれば誰でも使える
- HTML/CSS/JS だけの静的ページでも動く(ブラウザ上で動くのでバックエンドサーバ不要)
- ブラウザのネイティブ API なので JavaScript ライブラリをインポートする必要もない
  
ちょっと試すに十分良さげです  
が、ブラウザの実装状況を見たところで…  
#### 音声認識 (Speech Recognition)
ほぼ Chrome のみの対応です  
  
#### 音声合成 (Speech Synthesis)
こちらは IE 以外はほとんどが対応してます
  
今回はサクッと試すのが目的なので Chrome で動作が見れれば OK ってことで ひとまずこれを試すことにします  
  
[音声認識](https://github.com/tecyokomichi/WebAppLearning/blob/master/WebSpeechAPI/index1.html)   
  
[音声合成](https://github.com/tecyokomichi/WebAppLearning/blob/master/WebSpeechAPI/index2.html)  
  
## SMS 
簡単に SMS について  
こちらは https://github.com/tecowl/AutoAnswer/issues/3463 がきっかけです  
最初は考慮の範囲になかったけど別に普通に node でも SMS って送れるよなぁと思って少し調べてみました  
[node sms free](https://www.google.com/search?rlz=1C5CHFA_enJP797JP797&sxsrf=ALeKk00a5UQTsITq04WjbNuoLzYzFKgpNw%3A1593067376044&ei=cEf0XpumAszX-QbLxbeYBg&q=node+sms+free&oq=node+sms&gs_lcp=CgZwc3ktYWIQAxgBMgQIIxAnMgYIIxAnEBMyBQgAEMsBMgUIABDLATIFCAAQywEyBQgAEMsBMgQIABAeMgQIABAeOgQIABBDOgcIABCxAxAEOgUIABCxAzoFCAAQgwE6AggAOgcIABAKEMsBOgQIABATOggIABANEB4QEzoGCAAQHhATOgoIABAIEA0QHhATOggIABAIEB4QEzoMCAAQCBANEAoQHhATOgQIABAEUOqwrQJY88-tAmC34q0CaANwAHgBgAH3AYgB6AySAQYwLjEwLjGYAQCgAQGqAQdnd3Mtd2l6&sclient=psy-ab)  
さすがに完全に無料で使えるなんてムシのいい話はないようで  
こちらもとにかくまず試してみたいと思って [VONAGE 社](https://www.vonage.com/)のサービスを試してみました  
VONAGE 社、ビジネス向けクラウドコミュニケーションサービスの大手プロバイダーらしいです  
VONAGE 社 では CX向上を支援する基盤として CPaaS(Communication Platform as a Service)「Nexmo」というサービスを提供してます  
Nexmo はモバイルアプリや Webサイトに電話、SMS、SNS、メール、ビデオ通話といったコミュニケーション機能を API で簡単に組み込めるものです  
これを試してみようと考えて、フリーのアカウントを作成  
[API ダッシュボード](https://dashboard.nexmo.com/)から [SMS](https://dashboard.nexmo.com/getting-started/sms) のページへ  

こんなコードを書くといいよって教えてくれます  
サンプルに中に node があるのでこれを HT のコードに中に入れてみます  
  
今回試したことが今後の開発にそっくりそのまま適当できるとは微塵も考えていませんが、SMS 機能を実装するにあたって最適なサービスを選択することができたら素敵だなと感じました
