# 概要
uGUIのImageでラインを引きます。  
![UILine](https://user-images.githubusercontent.com/4795806/75755620-53b13a00-5d72-11ea-8946-e7cbc56394b3.png)

# 使い方
1. 空のGameObjectをCanvas内に作成します。
2. そのGameObjectを選択し`Inspector > Add component > UILine`をしてUILineを追加します。(※同時にImageも追加されます。)
3. Inspectorで各値を設定して実行すればラインが表示されます。

![UILine2](https://user-images.githubusercontent.com/4795806/75756144-76901e00-5d73-11ea-8101-6e3a0b3d0884.png)

```  
  startPos:
    線の始まり座標を指定します。

  endPos:
    線の終わり座標を指定します。

  thick:
    先の太さを指定します。
```