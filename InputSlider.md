# 概要
InputField付きのSliderを簡単に導入できます。  
Sliderを移動させるとInputFieldのテキストが変わり、その逆もできます。  
![InputSlider](https://user-images.githubusercontent.com/4795806/75758701-ca9d0180-5d77-11ea-9f40-957a6591c44b.png)

# 使い方
Editor上で`KirinUtil/Prefabs/inputSliderPrefab`をCanvasに入れるだけで使えます。  
スクリプトからInputSliderのvalueを取得したい場合以下のコードを書くと取得できます。

```
// Example
using KirinUtil;

public InputSlider inputSlider;

void Update(){
  Debug.Log(inputSlider.value);
}
```