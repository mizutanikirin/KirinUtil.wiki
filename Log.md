### 概要
EditorのConsoleに表示される内容をuGUIのTextに表示可能、htmlとして保存することができます。
![Log](https://user-images.githubusercontent.com/4795806/75511767-8ede0100-5a32-11ea-994f-9a1cf4175ab2.png)

### 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Basic`のLogボタンを押すとUtilのあるGameObjectにLogが追加されます。  
3. このクラスを使うときは`using KirinUtil;`を書いてください。  
  
Logが追加されたあとは以下のInspectorで設定をするとあとは何もしなくても自動的にTextに表示されたり、htmlとして保存されます。
※LogTextがnoneでSaveOnがoffの場合はログ機能は使えません。  
※TextはRich Textでないとカラー表示ができません。

```  
  LogText:
    Textを設定します。
  
  SaveDir:
    Application.dataPathからのパスを指定します。
  
  SaveOn:
    TrueにするとSaveDirで指定した場所にhtml形式でログを保存します。
  
  TimeOn:
    Trueにするとログに時間を追加できます。
  
  MethodOn:
    Trueにすると呼び出し元の関数をログに表示できます。
  
  ViewInRect:
    TrueにするとLogTextのサイズ内に最新ログだけが表示されるようになります。
```
![Log2](https://user-images.githubusercontent.com/4795806/80273674-5c3d4580-870f-11ea-9e1e-9a2a957d1222.png)
![Log1](https://user-images.githubusercontent.com/4795806/80273694-8abb2080-870f-11ea-8e42-43062036c8aa.png)