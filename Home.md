
logに出力
disp("出力する内容")
disp(var)com//変数 varの内容が反映される
もしなら
if (var=var)
com//この中に実行する内容
}}com//if時の内容の終了を告げる
else
com//でなければの内容は実行する
}}com//この空間の終わりを告げる
コメントアウト
com//コメント
HTMLで<script>のようなもん javascriptを実行　javascriptを実行しないときはいらない！
++StartScript++
HTMLで</script>のようなもん　javascriptを終了　javascriptを実行しないときはいらない!
++endscript++　　
計算　+以外にも* / -などが使える
cal("3+2")
cal(var"+"var2)//変数足す変数だとこんな感じ
変数に代入(javascriptと同じ)
var="変数に入れるテキスト"
//cal要素と合わせるとこんな感じ
var=cal("3+2")
JS,var="こんにちは"
com//JSの変数もお取り寄せしたりこちらから値を変えたりできるように...
++StartScript++
let var=こんにちは //varの値をこんにちはに設定
++endScript++
disp(JS,var)　com// 文頭にJS,と打つことでjavascriptの変数がお取寄できる　この場合　こんにちは　と表示される
入力
ent　com//ログに入力欄が現れ　エンターキーを打つと内容を確定できる
ent,var com//入力されたテキストをvarという名の変数に入れることができる
キーボード
keypush"A"{ com//scratchだとAキーが押された時　イベントに相当する　Shiftキー・Ctrl・Enterはそのとおりに打つといい　必ず文字は大文字にする必要がある
com//ここに実行したいものを書く
}
{{"1"}}  com// 1秒待つという意味もちろん中身は2にも3にも変えられる　もちろん""を消せば変数も入れられる
リスト
{R}["りんご","ばなな"]  com//　Rというなのリストを作成し内容を押す　リスト名は何でも良いが変数はNO　ただリストの内容は""をなくせばOK
{R,push="ぶどう","みかん"} com//Rというリストの一番下にぶどうとみかんを入れる　リストになにかを追加するというスクラッチと同じだ
(R="0")com//リストの0番目を引き出す JSと同様　0から始まるので注意
{R,De="0"} com//リストの0番目を削除
{R,De} comリストの内容を全消し
コピー
icp("コピーする内容")com//""無しは変数
com//icp("""log""")と入れると文字列logではなくlogがコピーされる"を左右さん個づつで！　logの部分をscriptにするとコードをコピー
com//icp("1""log""")と入れるとlogの1番目をコピー可能　数字は可変化
com//一番上の標準icp以外は変数不対応
エラーログ
ere("エラー")
com//これもdispと同じで""がなければ...
警告ログ
cav("警告")
com//これもエラーやdispと...
com//alertやpromptなどは許可します
com//実行logは画像を反映させましょう
com//kaiprognを実行するときは++StartScript++と++endScript++は入りません
com//新しくerrorlogと　cav(警告)logを追加しました
com//cavは黄色errorは赤色で表示しましょう
com//cavはcalとにているので注意しましょう
com//いろんな機能を追加したのでミスなくやりましょう
com//説明機能を忘れないで！
com//説明機能には書いてないものもあるから追加して！
com//if文に注意！
com//画像系はなくしました
com//保存しましたと読み込みましたはalertで
com//コードとログをコピーできるようにボタンを
com//コード・ログコピー系追加
com//JS変数直して