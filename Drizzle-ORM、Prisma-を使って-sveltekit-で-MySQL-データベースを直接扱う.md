## きっかけ
開発中 q_nine の https://github.com/tecowl/q_nine/issues/5  
- 現状、api と ui とサーバを複数立てる構成
    - api、ui と実装が必要
    - デプロイも api サーバと ui サーバと別々に管理
  
**サーバプログラムのアップデート自動化を考えるにあたりメンテナンスする対象が少ない方が今後の開発運用の難易度が下がるはず**  
  
## 今回の成果物 
- https://github.com/tecyokomichi/ForLearningRepo/tree/main/drizzle-app
- https://github.com/tecyokomichi/ForLearningRepo/tree/main/prisma-app

- ほぼほぼ画面構成が同じこれら  
    - もとになっているのは  
https://github.com/tecowl/q_nine

- AA で使っている FIreBird データベース (Gin)を MySQL に変換した bank_accounts テーブルが対象  
https://github.com/tecowl/AutoAnswer/blob/master/JseHT/JseHT/Scripts/Gin.sql
  
- このテーブルに対して CRUD する処理  

## SvelteKit + TypeScript で MySQL データベースを直接扱う方法
  
### [Drizzle ORM](https://orm.drizzle.team/) を使用する
  
- Drizzle ORM は、TypeScript の型安全性が強力で、SvelteKit との相性が良い ORM
  
### [Prisma](https://www.prisma.io/)
  
- Prisma は、SvelteKit でよく使われる ORM で、型安全なクエリを簡単に記述できる
  
### [mysql2](https://www.npmjs.com/package/mysql2) を直接使用する
  
- シンプルな方法だが、型安全性が低くなる
  
### どの方法を選ぶべきか
  
**SvelteKit なら Drizzle ORM ／ Prisma を使うのがよさそう**
  
- Drizzle ORM を選ぶ理由
    - SQL に慣れている開発者
    - 最適化されたクエリを直接書きたい
    - 軽量な ORM を求めている
    -TypeScript の型安全性をフル活用したい
- Prisma を選ぶ理由
    - SQL の知識が少なくても簡単に扱いたい
    - リレーションをオブジェクト指向的に扱いたい
    - マイグレーションやデータ管理を自動化したい
  
## 懸念、ORM の弊害
[ORM(Object-relational Mapping)](https://ja.wikipedia.org/wiki/%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E9%96%A2%E4%BF%82%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0) はデータベース操作を簡単にし開発の効率を向上させる便利なツールな反面、適切に理解して使用しないとパフォーマンスや設計に悪影響を及ぼす可能性がある  
- SQL を知らなくてもデータベースを操作できる
    - ORM を使えば 直感的なコードでデータベース操作が可能だが、SQL の知識が不要になるわけではない
    - 適切なインデックス設計や結合（JOIN）を意識せずに使うと、意図しないパフォーマンス低下を引き起こすことがある
- 内部的にどんな SQL が発行されているかが分かりにくい
    - ORM は抽象化された API を提供するため、どのような SQL が実行されているのかが見えにくい
    - ORM によっては意図しない複雑な SQL クエリ（N+1 問題など）が発行され、パフォーマンスのボトルネックになることがある
- チューニングを考えると最適化された SQL を書いた方がよい
    - ORM が自動生成する SQL は必ずしも最適なクエリではないため、大量のデータを扱う場合や高負荷環境では、生 SQL の方がパフォーマンスが良いケースもある
    - ORM で柔軟に SQL をチューニングできるものもあるが特定のケースでは直接 SQL を書くことが必要なこともあるかも 
- SQL をきちんと理解した上で使わないと危険
    - ORM の便利さに頼りすぎると、データベース設計やパフォーマンスの理解が浅くなるかもしれない
    - SQL の基本を理解せずに ORM を使用するとパフォーマンスの悪いクエリを無意識に多発してしまうリスクがある
  
