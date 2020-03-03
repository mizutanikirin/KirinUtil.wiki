# 概要
カメラに映っている映像をキャプチャして画像保存/Texture2Dを返します。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`のCaptureManagerボタンを押すとUtilのあるGameObject直下にCaptureManagerが追加されます。
3. このクラスを使うときは`using KirinUtil;`を書いてください。

コード例:Take(Camera targetCamera, string filePath, bool alpha, ImageFormat format = ImageFormat.PNG)を使う場合
```
// Example
using KirinUtil;

public CaptureManager captureManager;
public Camera targetCamera;

private void Start(){
  captureManager.Take(targetCamera, Application.dataPath + "/../../AppData/test.png", false);
}
```

# 関数一覧
### void Take(Camera targetCamera, string filePath, bool alpha, ImageFormat format = ImageFormat.PNG)
targetCameraに映っている映像をキャプチャして保存します。

```  
  targetCamera:
    キャプチャを撮りたいカメラを指定します。

  filePath:
    キャプチャの保存パスを指定します。

  alpha:
    [True] 透過PNGで保存します。(format = ImageFormat.PNGのときのみ) 
    [False] 画像を透過させずに保存します。

  format:
    ImageFormat.PNGかImageFormat.JPGを指定します。指定しない場合はPNGになります。
```


### void Take(Camera targetCamera, Rect rect, string filePath, bool alpha, ImageFormat format = ImageFormat.PNG)
targetCameraに映っている映像を範囲を決めてキャプチャして保存します。

```  
  targetCamera:
    キャプチャを撮りたいカメラを指定します。
    
  rect:
    キャプチャしたい範囲をRect形式で指定します。

  filePath:
    キャプチャの保存パスを指定します。

  alpha:
    [True] 透過PNGで保存します。(format = ImageFormat.PNGのときのみ) 
    [False] 画像を透過させずに保存します。

  format:
    ImageFormat.PNGかImageFormat.JPGを指定します。指定しない場合はPNGになります。
```

### Texture2D Take(Camera targetCamera, bool alpha)
targetCameraに映っている映像をキャプチャしてTexture2Dで返します。

```  
  targetCamera:
    キャプチャを撮りたいカメラを指定します。

  alpha:
    [True] 透過PNGで保存します。(format = ImageFormat.PNGのときのみ) 
    [False] 画像を透過させずに保存します。
```

### Texture2D Take(Camera targetCamera, Rect rect, bool alpha)
targetCameraに映っている映像を範囲を決めてキャプチャしてTexture2Dで返します。

```  
  targetCamera:
    キャプチャを撮りたいカメラを指定します。
    
  rect:
    キャプチャしたい範囲をRect形式で指定します。

  alpha:
    [True] 透過PNGで保存します。(format = ImageFormat.PNGのときのみ) 
    [False] 画像を透過させずに保存します。
```