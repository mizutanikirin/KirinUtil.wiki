# 概要
ProcessManagerでは外部アプリを実行/終了制御ができる関数を集めたComponentです。  
※ Windowsのみ対応となります。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`でProcessManagerボタンを押すとUtilのあるGameObject直下にProcessManagerが追加されます。  
3. このクラスを使うときは`using KirinUtil;`を書いてください。  

コード例:Run(string path, bool workingDirectoryOn, bool minimize = false)を使う場合
```
public ProcessManager processManager;

private void Start(){
  processManager.Run(Application.dataPath + "/../../App/test.exe", true);
}
```

# 関数一覧
### void Run(string path, bool workingDirectoryOn, bool minimize = false)
指定したパスの外部アプリを起動します。
※ 起動したアプリは`Exit()`で終了するか`OnDestroy()`したときに終了します。
```  
  path:
    外部アプリのパスを指定します。

  workingDirectoryOn:
    [True] pathで指定したディレクトリを作業ディレクトリを設定します。
    [False] この関数を実行しているアプリの実行場所を作業ディレクトリにします。

  minimize:
    [True] Windowを最小化した状態でアプリを起動します。 
    [False] Windowを通常の大きさでアプリを起動します。
```

### void Exit()
Run()で起動したアプリを終了します。

### RunApp(string path, bool workingDirectoryOn, bool minimize = false)
指定したパスの外部アプリを起動します。
※ Exist()をしたい場合は`Run()`を使用してください。
```  
  path:
    外部アプリのパスを指定します。

  workingDirectoryOn:
    [True] pathで指定したディレクトリを作業ディレクトリを設定します。
    [False] この関数を実行しているアプリの実行場所を作業ディレクトリにします。

  minimize:
    [True] Windowを最小化した状態でアプリを起動します。 
    [False] Windowを通常の大きさでアプリを起動します。
```

###  void ExitApp(string processName)
指定したprocessNameのアプリを終了させます。
※ここでいうprocessNameはC#のSystem.Diagnostics.Process.processNameです。

### bool IsRunning(string processName)
指定したprocessNameのアプリが起動状態をboolで返します。
※processNameはC#のSystem.Diagnostics.Process.processNameです。

### void RunCommand(string exePath, bool workingDirectoryOn, string option)
指定したパスの外部アプリをコマンドラインで実行します。
```  
  exePath:
    外部アプリのパスを指定します。

  workingDirectoryOn:
    [True] pathで指定したディレクトリを作業ディレクトリを設定します。
    [False] この関数を実行しているアプリの実行場所を作業ディレクトリにします。

  option:
    コマンドラインの引数を指定します。
```