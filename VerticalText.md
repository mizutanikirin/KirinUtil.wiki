# 概要
TextMeshProを縦書きに表示できる機能です。   
<img width="400" alt="verticalText" src="https://github.com/mizutanikirin/KirinUtil/assets/4795806/13db8d5a-e354-42b5-bbe8-f9710ab66704">

# 使い方
1. 新規TextMeshProを作成し、`Inspector > Add Component > VerticalText`をして追加します。
2. RectTransformのWidthをFontSizeと同じぐらいにします。

※こちらはデモシーン`Assets/KirinUtil/Demo/15_VerticalText/VerticalTextDemo.unity`を用意しています。そちらもあわせて御覧ください。

# プロパティ一覧
### List&lt;char&gt; RotatableCharacters
回転させる文字を指定します。  
※上画像の場合だと「~」「(」「)」がそれにあたります。

### int spaceSize
空白のサイズを指定します。