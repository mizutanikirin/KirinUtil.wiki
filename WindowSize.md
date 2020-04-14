### 概要
アプリのウィンドウを指定した位置、大きさにします。また最小化、最小化前のウィンドウ表示に戻すことができます。  
※Windowsでしか動作確認していません。

### 使い方
適当なGameObjectを作成し、`Inspector > Add Component > WindowSize`をして`WindowSize`を追加します。  
このクラスを使うときは`using KirinUtil;`を書いてください。  
以下サンプルコードです。

```
public WindowSize windowSize;

private void Start(){
  // x:100, y:200の位置に1980x540の大きさでウィンドウを表示します。
  // ※その際はタイトルバーは表示されません。
  windowSize.Init(100, 200, 1980, 540);
  
  // ウィンドウを最小化します。
  windowSize.SetScreenMini();
  
  // ウィンドウを最小化前の大きさ、位置に戻し表示します。
  windowSize.SetScreenNormal();
}
```