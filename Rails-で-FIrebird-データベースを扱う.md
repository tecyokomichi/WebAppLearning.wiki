# Rails で Firebird データベースを扱う
  
## 背景
e-工賃の基になる(車種や作業点数の)データは Windows 上で稼働する WORKGRADE というシステムで入力されている    
このシステムは DB として Firebird データベースを使用  
e-工賃は DB として MySQL を使用  
これらは異なるデータベースを使っているため WORKGRADE から e-工賃へ直接データをインポートする方法がなく、またそれぞれの DB のスキーマも異なるためスクリプトによる処理が必要な状態である    
このコンバートに関して古い環境に依存している状態を解決するべく https://github.com/tecowl/e-coachn/issues/489 の対応を進めてきた  
  
## 技術スタック
- ruby 2.7
- rails 6.0
- mysql8
- Firebird3
  
Firebird データベース用 adapter　として `firebird_adapter ６．０`  
https://github.com/FabioMR/firebird_adapter  
  
https://github.com/tecyokomichi/ForLearningRepo/tree/main/f_to_m#readme  
    
＊ 現在の WORKGRADE は Firebird2系が使われていて firebird_adapter では Firebird3系を使用するため2の環境でバックアップした FBK ファイルを3の環境でリストアした FDB で処理を行う  
    
## 環境構築
https://github.com/tecyokomichi/ForLearningRepo/blob/main/f_to_m/Gemfile  
  
bundle install  
  
## コンバート処理
既存の DB の状態に合わせて models を生成  
https://github.com/tecyokomichi/ForLearningRepo/tree/main/f_to_m/app/models  
  
コンバート処理自体は既存のものをバージョンアップした ruby と rails で動くように修正したもの  
https://github.com/tecyokomichi/ForLearningRepo/blob/main/f_to_m/lib/migrate_points_to_mysql.rb  
https://github.com/tecyokomichi/ForLearningRepo/tree/main/f_to_m/lib/migrate_points 
  
` rails runner "MigratePointsToMysql.execute" `  
  
### models
https://github.com/tecyokomichi/ForLearningRepo/blob/main/f_to_m/app/models/book_car_type.rb  
  
https://github.com/tecyokomichi/ForLearningRepo/blob/main/f_to_m/app/models/work_number.rb  
  
### database.yml
https://github.com/tecyokomichi/ForLearningRepo/blob/main/f_to_m/config/database.yml  
  
### 感想
ruby、rails、そして gem のバージョンの沼にはまるとつらい部分がある  
個人的には好き  
  
今回は目論見では次期 AA Q NINE のベースになるものをお見せできるくらいにはと考えていたのだが...  
  