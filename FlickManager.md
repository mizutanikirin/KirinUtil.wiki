# 概要
横方向のFlickの判別が可能になります。 

# 使い方
1. [Kirinutil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. このクラスを使うときは`using KirinUtil;`を書いてください。
3. `Inspector > KirinUtil > Option > FlickManager`からFlickManagerを追加します。

※こちらはデモシーン( `Assets/KirinUtil/Demo/17_Flick/FlickDemo.unity` )を用意しています。そちらもあわせて御覧ください。

# プロパティ一覧
### RectTransform targetCanvasRT
Flickを検出したいCanvasのRectTransformを指定します。

### float flickTime
flickと判別する時間を指定します。(MouseDownして横にずらし、MouseUpするまでの時間)

### float flickMagnitude
横にずらす最低距離を指定します。(マウスの移動距離が指定以下だとFlickと判別されません。)

### float flickHeightMagnitude
横にずらしている間に縦にどのくらい移動しても良いかを指定します。(マウスが指定以上に縦方向に移動していた場合だとFlickと判別されません。)

### Flicked OnFlicked (Vector2, Single, Single)
Flickされたら呼び出されます。(Event)Inspectorで関数を指定します。  
関数は以下の形になっていないといけません。
```
// Example
void Flick(Vector2 flickPos, float startPsoX, float endPosX){
  Debug.Log("Flick!!");
}
```
<b>引数説明</b>
```
  第1引数(Vector2):
    Flickされた位置を返します。(Flickの始まり位置と終わりの位置の中央の位置)
  第２引数(float):
    Flickの始まり位置を返します。
  第1引数(Vector2):
    Flickの終わりの位置を返します。
```