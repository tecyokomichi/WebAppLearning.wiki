2020/02/21  
# React を React っぽく使う話
  
今回の全体会議発表内容は [React](https://ja.reactjs.org/) について、です  
この内容で発表しようと思ったのは [こちら](https://github.com/tecowl/AutoAnswer/pull/3977#discussion_r372731173) がきっかけです  
  
## React 
React とは 
https://ja.reactjs.org/  
  
### State と Props 
React コンポーネントがデータを受け取ったりハンドリングしたり表示したりするのための主要な方法として `State` と `Props` があります
  
#### State(状態)
コンポーネントが持っている状態  
- mutable data(可変のデータ)
- maintained by component(コンポーネントによって保持)
- can change it(変更可)
- should be considered private(プライベートであるべき)  
  
State は可変のデータ、State の変更は仮装 DOM との差分をとり実際の DOM を更新しコンポーネントを再描画するための基本的な方法  
State はコンポーネント自体によって保持されコンポーネントからコンポーネントへ渡されることはない  
State の値は this.setState()をコンポーネント内で呼び出すことで更新される  
既存の State が新しい state で置き換えられコンポーネントの render()が実行される  
  
#### Props(プロパティ)
親コンポーネントから渡されたプロパティ
- immutable data(不変のデータ)
- passed in from parent(親から渡される)
- can’t change it(変更不可)
- can be defaulted & validated(デフォルト値の設定検証が可能)
  
Props は一般的に親から子へ渡される値  
Props は不変のデータとして扱われ `getDefaultProps` で定義されたデフォルト値か親コンポーネントから渡された値のどちらかを持つ  
   
##  ふまえて
  
きっかけになったのは HT 車両一覧の実装 PR でした  
これを最初どう実装していたかというと…  
  
https://github.com/tecowl/AutoAnswer/blob/1da11a3e8e09a58bcdc15ba045c71745ba2fea34/JseHT/web/src/views/SrmList.js  
https://github.com/tecowl/AutoAnswer/blob/0326c0a5d5f5402cbffd3061be1c004909cd7c8e/JseHT/web/src/etc/DeleteRow.js  


[render 関数の中に table タグを配置](https://github.com/tecowl/AutoAnswer/blob/1da11a3e8e09a58bcdc15ba045c71745ba2fea34/JseHT/web/src/views/SrmList.js#L248-L263) して検索結果を表示するために [直接 DOM を操作していました](https://github.com/tecowl/AutoAnswer/blob/1da11a3e8e09a58bcdc15ba045c71745ba2fea34/JseHT/web/src/views/SrmList.js#L44-L91)  
  
抜粋すると以下のような感じです  
```
const FIELEDS = ['code', 'kana', 'name', 'mobilePhone', 'phone', 'fax', 'Faddress', 'worker', 'comment']

deleteRow(tblname) {
    const tbl = document.getElementById(tblname);
    const rows = tbl.rows;
    if(!rows || !rows.length) return;
    for(let i=rows.length-1; i>0; i--){
        tbl.deleteRow(i);
    }
}

addRow(results) {
    const tbl = document.getElementById("tom-table")  
    for(let i=0; i<results.length; i++) {
        const ob = results[i]
        let row = tbl.insertRow(-1)
        for(let j=0; j<FIELEDS.length; j++){
            let cell = row.insertCell(-1)
            cell.appendChild(document.createTextNode(ob[FIELEDS[j]]))
        }
    } 
}
```
  
一覧内部でリンクを表示したい関係もあって実際にはも少し手間をかけていましたがここでは省略してます  
state とは全く関係なく直接 DOM を操作して画面表示を更新していました  
そして指摘が入るまで恥ずかしながら自分ではまったく違和感を感じていませんでした  
  
Ract で DOM を直接操作することは流儀違反です  
DOM を参照するための機能はありますが React では、ある限られたケース(state や props で実現できない場合)でのみ利用することが推奨されています  
https://ja.reactjs.org/docs/refs-and-the-dom.html#___gatsby  
  
僕も state を使って画面更新を行うということを頭では理解してるつもりでしたし以下のように state を使ってた操作していた部分もあるにはありました  
https://github.com/tecowl/AutoAnswer/blob/1da11a3e8e09a58bcdc15ba045c71745ba2fea34/JseHT/web/src/views/SrmList.js#L21-L27  
https://github.com/tecowl/AutoAnswer/blob/1da11a3e8e09a58bcdc15ba045c71745ba2fea34/JseHT/web/src/views/SrmList.js#L203-L206  
https://github.com/tecowl/AutoAnswer/blob/1da11a3e8e09a58bcdc15ba045c71745ba2fea34/JseHT/web/src/views/SrmList.js#L224  
https://github.com/tecowl/AutoAnswer/blob/1da11a3e8e09a58bcdc15ba045c71745ba2fea34/JseHT/web/src/views/SrmList.js#L238  
```
constructor (props) {
    super(props)
    this.state = { 
        dataCount: 0,
        slctFldIndexSrm: this.initLocalStorage('slctFldIndexSrm', TARGET_VALUE.CAR_CODE),
        initlChkBoxSelectedSrm: this.initLocalStorage('initlChkBoxSelectedSrm', false) === 'true' ? true:false,
        sortOrderSrm: this.initLocalStorage('sortOrderSrm', 'asc') === 'asc' ? 'asc':'desc'
    }
}
.
.
.
onchangeInitialCheckBox (e) {
    this.setState({initlChkBoxSelectedSrm: e.target.checked})
    this.storeLocalStorage('initlChkBoxSelectedSrm', e.target.checked)
}
.
.
.
const onchangeInitialCheckBox = (e) => this.onchangeInitialCheckBox(e)
.
.
.
 <label className="checkBoxLabel"><input id="initialCheckbox" className="initialCheckbox" type="checkbox" value="initialCheck" checked={this.state.initlChkBoxSelectedSrm === true ? true:false} onChange={onchangeInitialCheckBox}/>先頭</label>

```
  
しかしながら画面表示の大半を占める一覧表示を React  を使っておきながら DOM を直接操作して React が関与しない状態で画面を更新していたわけです  
   
で、直したか。ですが  
state を使わずに画面を更新してたのが指摘された部分以外にもあったのでまずは、state を追加しました  
https://github.com/tecowl/AutoAnswer/blob/9d82b6916dafd92dcf6f69db72e0aeb7d24b890a/JseHT/web/src/views/SrmList.js#L27-L37  
```
constructor (props) {
    super(props)
    this.state = { 
        srmDetails: [],
        dataCount: 0,
        tomLists: [],
        tomKana: '',
        srmValue: '',
        slctFldIndexSrm: this.initLocalStorage('slctFldIndexSrm', TARGET_VALUE.CAR_CODE),
        initlChkBoxSelectedSrm: this.initLocalStorage('initlChkBoxSelectedSrm', false) === 'true' ? true:false,
        sortOrderSrm: this.initLocalStorage('sortOrderSrm', 'asc') === 'asc' ? 'asc':'desc'
    }
}
```
直接  DOM を操作していた部分を追加した state の更新で表示も更新されるように修正しました  
https://github.com/tecowl/AutoAnswer/blob/9d82b6916dafd92dcf6f69db72e0aeb7d24b890a/JseHT/web/src/views/SrmList.js#L55-L68  
https://github.com/tecowl/AutoAnswer/blob/9d82b6916dafd92dcf6f69db72e0aeb7d24b890a/JseHT/web/src/views/SrmList.js#L181-L216  
https://github.com/tecowl/AutoAnswer/blob/9d82b6916dafd92dcf6f69db72e0aeb7d24b890a/JseHT/web/src/views/SrmList.js#L248  
  
  
```
addRow(results) {
    if(results){
      this.setState({srmDetails: results});
      this.setState({dataCount: results.length})
    }else{
      this.setState({srmDetails: []})
      this.setState({dataCount: 0})
      }
  }
.
.
.
renderSrmTable() {
    return (
        <table className="srmTable">
            <thead>
                <tr>
                    <th style={{width: '5%'}}>ｺｰﾄﾞ</th>
                    <th style={{width: '20%'}}>車両登録番号</th>
                    <th style={{width: '9%'}}>車名</th>
                    <th style={{width: '9%'}}>通称名</th>
                    <th style={{width: '15%'}}>得意先名</th>
                    <th style={{width: '10%'}}>携帯電話</th>
                    <th style={{width: '10%'}}>電話番号</th>
                    <th style={{width: '5%'}}>初度</th>
                    <th style={{width: '8%'}}>車検日</th>
                    <th style={{width: '20%'}}>車台番号</th>
                </tr>
            </thead>
            <tbody>
                {this.state.srmDetails.map((detail) =>
                    <tr key={detail['ID'].Value}>
                        <td><a href={"srmdetail/"+detail['ID'].Value}>{detail['F002'].Value}</a></td>
                        <td><a href={"srmdetail/"+detail['ID'].Value}>{detail['F003'].Value}</a></td>
                        <td>{detail['F010'].Value}</td>
                        <td>{detail['F011'].Value}</td>
                        <td><a href={"tomdetail/"+detail['F037'].Value}>{detail['TomName'].Value}</a></td>
                        <td><a href={"tel:"+detail['TomCPhone'].Value}>{detail['TomCPhone'].Value}</a></td>
                        <td><a href={"tel:"+detail['TomTel'].Value}>{detail['TomTel'].Value}</a></td>
                        <td>{detail['F005'].Value}</td>
                        <td>{detail['F040'].Value}</td>
                        <td>{detail['F021'].Value}</td>
                    </tr>
                )}
            </tbody>
        </table>
    )
}
.
.
.
<div>{this.renderSrmTable()}</div>
```
  
表中に表示したい検索結果を state に格納して setState() を実行することで React が自動的に DOM を再レンダリングしてくれるようになりました  
見た目上動作に違いはないですが内部的には大きく変わっています  
  
    
### まとめ
今までこうだったからこれからもこうでいいだろうっていう考え方をやめようとという話が開発会議や担当者会議で出てる中で、まさに今までこうだったからこれもこうでいいだろうっていう安易な実装をしてしまったことを反省してます  
新しいことを試す、取り入れようとしているのに既知の手法に囚われていては進歩も成長もないということを身をもって体験したので、今後同様のことを繰り返さないようにしたいと考えています  
  
  
  
  
  
***********************************************  
  
JSX には独自リテラルがほぼなく JS そのものと言っても過言ではない、かもしれない

- FeceBook 産
- フロントエンドの考え方を根本的に覆すらしい
- VirtualDom
- コンポーネント志向
- リアクティブプログラミング
      - 反応する側と認識する側、反応に対して自動的に対応する      
- 関数型言語

