# 概要
PrintManagerでは印刷関連の関数を使うことができます。  
※ Windowsのみ対応となります。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. PrintManagerを追加していない場合`Menu > KirinUtil > Add Class > PrintManager`を選択して追加してください。  
3. PrintManagerでは`System.Drawing.dll`を使用しています。`Assets/KirinUtil/Plugins`に`System.Drawing.dll`を入れてください。
4. `Inspector > Util > Option`でPrintManagerボタンを押すとUtilのあるGameObject直下にPrintManagerが追加されます。  
5. このクラスを使うときは`using KirinUtil;`を書いてください。  

![PrintManager](https://user-images.githubusercontent.com/4795806/75661703-2486c400-5cb1-11ea-8f29-2ad2de3d460a.png)

コード例:CaptureAndPrint(bool originAtMargins, bool onLandscape)を使う場合
```
public PrintManager printManager;

private void Start(){
  printManager.CaptureAndPrint(false, false);
}
```

# 関数一覧
### void CaptureAndPrint(bool originAtMargins, bool onLandscape)
画面をキャプチャ保存して印刷します。
```  
  originAtMargins:
    [True] グラフィックの原点がページの余白から始まっている場合
    [False] グラフィックの原点が印刷可能ページの左上隅にある場合

  onLandscape:
    [True] 横向きで印刷します。 
    [False] 縦向きで印刷します。
```
<b>`Inspector`での設定</b>  
![PrintManager](https://user-images.githubusercontent.com/4795806/75661703-2486c400-5cb1-11ea-8f29-2ad2de3d460a.png)  
```  
  saveCaptureImageWaitMaxTime:
    キャプチャした画像を保存完了するまでに待つ最大の時間(秒)を設定します。この時間を超えても画像が保存されない場合印刷されません。

  rootPath:
    キャプチャした画像を保存するフォルダを指定します。Application.dataPathからの相対パスで指定してください。

  printFilePath:
    キャプチャした画像のファイル名を指定します。
```


### void PrintImage(bool originAtMargins, bool onLandscape, string filePath = null)
指定した画像ファイルを印刷します。
```  
  filePath:
    画像のパスを指定します。

  originAtMargins:
    [True] グラフィックの原点がページの余白から始まっている場合
    [False] グラフィックの原点が印刷可能ページの左上隅にある場合

  onLandscape:
    [True] 横向きで印刷します。 
    [False] 縦向きで印刷します。
```