# 概要
uGUIでダイアログを作ることができます。 メッセージのみ、ボタンが1つまたは2つのダイアログを作成できます。  
![DialogManager2](https://user-images.githubusercontent.com/4795806/75851728-cd5a2e00-5e2d-11ea-8dca-60e632df8876.png)

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`のDialogManagerボタンを押すとUtilのあるGameObject直下にDialogManagerが追加されます。
3. InspectorでPrefabなど登録していきます。  
![DialogManager](https://user-images.githubusercontent.com/4795806/75851721-ca5f3d80-5e2d-11ea-9bfc-e382a8a57c3d.png)

```  
  dialogUIPrefab:
    [KirinUtil/Prefab/dialogUIPrefab]を登録してください。
    
  parentObj:
    ダイアログGameObjectを入れる親のGameObjectを指定します。
    
  bgOn:
    [True] ダイアログウィンドウの背景を表示させます。
    [False] ダイアログウィンドウの背景を表示させません。
    
  toastTime:
    Pop()でButtonType.Noneを指定したときにダイアログが消えるまでの時間(秒)を指定します。
    
  YesClickEvent(string):
    ここに関数を登録するとYesボタンを押したときに登録された関数が実行されます。
    ※ ダイアログのボタンが2つだったときのみ有効です。
    
  NoClickEvent(string):
    ここに関数を登録するとNoボタンを押したときに登録された関数が実行されます。
    ※ ダイアログのボタンが2つだったときのみ有効です。
    
  OkClickEvent(string):
    ここに関数を登録するとOKボタンを押したときに登録された関数が実行されます。
    ※ ダイアログのボタンが1つだったときのみ有効です。
    
```
4. コードを書き登録したメッセージを表示していきます。このクラスをコードで使うときは`using KirinUtil;`を書いてください。

# 関数一覧
### void Popup(string id, Vector2 pos, string message, ButtonType btnType)
ダイアログが表示されます。
```  
  id:
    ダイアログIDを指定します。
  
  pos:
    ダイアログを表示させる位置を指定します。
  
  message:
    ダイアログに表示させる文字列を指定します。
  
  btnType:
    [ButtonType.None] ボタン表示されません。toastTimeで指定した時間になるとダイアログが消えます。
    [ButtonType.OK] OKボタン1つが表示されるタイプです。
    [ButtonType.YesNo] YesボタンとNoボタンが表示されるタイプです。
```

```
// Example
using KirinUtil;

public DialogManager dialog;

private void Start(){
  dialog.Popup("toast", Vector2.zero, "abcd", DialogManager.ButtonType.None);
  dialog.Popup("okDialog", Vector2.zero, "abcd", DialogManager.ButtonType.OK);
  dialog.Popup("yesNoDialog", Vector2.zero, "abcd", DialogManager.ButtonType.YesNo);
}
```