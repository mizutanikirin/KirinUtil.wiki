# 概要
uGUIで吹き出しメッセージを作ることができます。  
![BalloonMessageManager](https://user-images.githubusercontent.com/4795806/75847165-c4635f80-5e21-11ea-92b5-a4b512002d10.png)

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`のBalloonMessageManagerボタンを押すとUtilのあるGameObject直下にBalloonMessageManagerが追加されます。
3. 吹き出しで表示したい内容をInspectorで登録していきます。  
![BalloonMessageManager2](https://user-images.githubusercontent.com/4795806/75849888-5327aa80-5e29-11ea-9296-231eb688a625.png)
```  
  balloonPrefab:
    [KirinUtil/Prefab/balloonPrefab]を登録してください。
    
  balloonMargin:
    吹き出しのマージンを指定します。
    
  infoList:
    吹き出しの情報のセットを登録していきます。
    
  info:
    一つずつの吹き出しの情報を登録していきます。
    
  type:
    角の位置を指定します。
    [TopLeft] 吹き出しの上部左側に角が付きます。
    [TopCenter] 吹き出しの上部中央に角が付きます。
    [TopRight] 吹き出しの上部右側に角が付きます。
    [RightTop] 吹き出しの右側面上部に角が付きます。
    [RightCenter] 吹き出しの右側面中央に角が付きます。
    [RightBottom] 吹き出しの右側面下部に角が付きます。
    [BottomRight] 吹き出しの底右側に角が付きます。
    [BottomCenter] 吹き出しの底中央に角が付きます。
    [BottomLeft] 吹き出しの底左側に角が付きます。
    [LeftBottom] 吹き出しの左側面下部に角が付きます。
    [LeftCenter] 吹き出しの左側面中央に角が付きます。
    [LeftTop] 吹き出しの左側面上部に角が付きます。
    
  alignment:
    テキストの揃えを指定します。
    [Left] 左揃えにします。
    [Center] 中央揃えにします。
    
  fontSize:
    フォントの大きさを指定します。
    
  pos:
    吹き出しの表示位置を指定します。
    
  startTime:
    PlayAll()を実行してから何秒後に表示させるかを指定します。
    
  time:
    何秒間表示させるかを指定します。
    
  soundPath:
    吹き出し表示時に再生させる音のファイルパス(Application.dataPathからの相対パス)を指定します。
    
  message:
    テキストで表示させる文字列を指定します。<br>で改行を入れる事が可能です。
    
```
4. コードを書き登録したメッセージを表示していきます。このクラスをコードで使うときは`using KirinUtil;`を書いてください。

# 関数一覧
### void Create(GameObject parentObj, int id)
Inspectorで登録した吹き出しを作成します。
```  
  parentObj:
    吹き出しのGameObjectを入れる親のGameObjectを指定します。
  
  id:
    Inspectorで登録したinfoListの番号を指定します。
```

```
// Example
using KirinUtil;

public BalloonMessageManager balloon;
public GameObject balloonParentObj;

private void Start(){
  balloon.Create(balloonParentObj, 0);
}
```

### void PlayAll(int id)
指定されたIDの吹き出しを再生していきます。
```
  id:
    Inspectorで登録したinfoListの番号を指定します。
```

```
// Example
using KirinUtil;

public BalloonMessageManager balloon;
public GameObject balloonParentObj;

private void Start(){
  balloon.Create(balloonParentObj, 0);
  
  balloon.PlayAll(0);
}
```

### void StopAll(int id)
指定されたIDの吹き出しを停止します。
```
  id:
    Inspectorで登録したinfoListの番号を指定します。
```

```
// Example
using KirinUtil;

public BalloonMessageManager balloon;
public GameObject balloonParentObj;

private void Start(){
  balloon.Create(balloonParentObj, 0);
  balloon.PlayAll(0);
  
  balloon.StopAll(0);
}
```

### Play(int id, int balloonNum)
単独で吹き出しを表示します。startTimeで指定した秒数に関係なく即座に表示されます。
※ PlayAll()で再生中はPlay()は使えません。
```
  id:
    Inspectorで登録したinfoListの番号を指定します。
    
  balloonNum:
    Inspectorで登録したinfoの番号を指定します。
```

```
// Example
using KirinUtil;

public BalloonMessageManager balloon;
public GameObject balloonParentObj;

private void Start(){
  balloon.Create(balloonParentObj, 0);
  
  balloon.Play(0, 1);
}
```

### Stop(int id, int balloonNum)
Play()で表示させた吹き出しを停止します。
```
  id:
    Inspectorで登録したinfoListの番号を指定します。
    
  balloonNum:
    Inspectorで登録したinfoListの番号を指定します。
```

```
// Example
using KirinUtil;

public BalloonMessageManager balloon;
public GameObject balloonParentObj;

private void Start(){
  balloon.Create(balloonParentObj, 0);
  balloon.Play(0, 1);
  
  balloon.Stop(0, 1);
}
```