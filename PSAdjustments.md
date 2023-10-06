# 概要
Photoshopの色調補正を再現した画像加工ができます。 
![psa](https://github.com/mizutanikirin/KirinUtil/assets/4795806/1130a0ab-15ab-4e01-aabb-236aacc9980c)

# 使い方
1. このクラスを使うときは`using KirinUtil;`を書いてください。
2. 新規GameObjectを作成し、`Inspector > Add Component > PSAdjustments`をして追加します。

※こちらはデモシーンを`Assets/KirinUtil/Demo/14_PSAdjustments/`に2つ用意しています。そちらもあわせて御覧ください。
- 0_MaterialDemo.unity: Materialのデモ
- 1_ConvertDemo.unity: 画像加工のデモ

# プロパティ一覧
### Material adjustmentsMaterial
`KirinUtil/PS Adjustments`のShaderを使用したMaterialを指定します。

# 関数一覧
### Texture Convert(Texture texture, Setting set)
画像加工を実行します。
```
  texture:
    画像加工をしたいTextureを指定します。
  set:
    画像加工の設定をPSAdjustments.Setting型で指定します。
```
<b>Setting型</b>
```
  contrast:
    コントラストの値 (0f~2f)
  saturation:
    彩度の値 (0f~3f)
  brightness:
    明暗の値 (-1f~1f)
  hue:
    色相の値 (0f~1f)
  invertColors:
    階調の反転 (Treu or False)
  binarize:
    二階調化 (Treu or False)
  posterizationLevels:
    ポスタリゼーションの値 (0~256)
    ※0のときはポスタリゼーション効果はなしになります。
```