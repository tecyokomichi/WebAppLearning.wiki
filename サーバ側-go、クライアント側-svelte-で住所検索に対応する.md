### きっかけ  
https://github.com/tecowl/merci/issues/2582  
https://github.com/tecowl/merci/pull/2584  
    
メルシーの古い ruby、rails のバージョンアップ対応の中で SQL インジェクションの脆弱性を含んだコードがあることが発覚したこと  
air アプリの住所検索や自動車諸元データの検索用サーバも同様の問題を抱えている  
関連して  
https://github.com/tecowl/techno-people/issues/271  
  
住所検索サーバ、自動車諸元諸費用検索サーバと旧 e -工賃環境でそのまま動かしていたのでこれだけのためにはもったいないコストがかかっているので次回更新までに見直さないといけない    
  
これらのサーバはそこまで複雑な処理を必要としていないので  
進行中の次世代 AA と同じ構成で試してみるにはいい素材であることから
  
go でサーバ、Sveltekit を使って ui 側を作成、を試したものを発表しようと考えた   
  
### サーバ go
  
https://github.com/tecyokomichi/ForLearningRepo/tree/main/address  
  
### クライアント sveltekit
  
https://github.com/tecyokomichi/ForLearningRepo/tree/main/address-ui  
  
### 今後
  
https://github.com/akm/sk-goa-chat  
  
https://github.com/tecyokomichi/ForLearningRepo/tree/main/address-v1   
  
