### 概要
EditorのConsoleに表示される内容をuGUIのTextに表示可能、htmlとして保存することができます。
![Log](https://user-images.githubusercontent.com/4795806/75511767-8ede0100-5a32-11ea-994f-9a1cf4175ab2.png)

### 使い方
`Inspector > Util > Basic`のLogボタンを押すとUtilのあるGameObjectにLogが追加されます。  
追加されたあとは以下のInspectorで設定をするとあとは何もしなくても自動的にTextに表示されたり、htmlとして保存されます。
- `LogText` Textを設定します。
- `SaveDir` Application.dataPathからのパスを指定します。
- `SaveOn` TrueにするとSaveDirで指定した場所にhtml形式でログを保存します。
- `TimeOn` Trueにするとログに時間を追加できます。
- `MethodOn` Trueにすると呼び出し元の関数をログに表示できます。
- `ViewInRect` TrueにするとLogTextのサイズ内に最新ログだけが表示されるようになります。
