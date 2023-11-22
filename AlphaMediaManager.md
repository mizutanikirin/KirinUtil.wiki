# 概要
アルファ付きのシーケンス画像再生/動画の読み込み・制御などが行えるManagerです。(元々ImageManagerにあったPlayImageの機能を独立して機能を追加させました。)  
  
※ AlphaMediaDemo.unityにデモを用意しています。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Basic`のAlpnaMediaManagerボタンを押すとUtilのあるGameObject直下にalpnaMediaManagerが追加されます。
3. Inspectorで画像ファイルパスなどを登録していきます。  
![AlpnaMediaManager](https://github.com/mizutanikirin/KirinUtil/assets/4795806/b65aa087-11c6-4caa-a5d2-aef6f1e8550d)
4. このクラスをコードで使うときは`using KirinUtil;`を書いてください。


# Inspector/機能説明

### Common
共通の設定をここでします。
```  
  rootPath:
    読み込む画像/動画(以下メディアと呼びます)の基準ルートフォルダを指定します。
    [dataPath] Application.dataPathを基準にします。
    [persistentDataPath] Application.persistentDataPathを基準にします。
    [temporaryCachePath] Application.temporaryCachePathを基準にします。
    [streamingAssetsPath] Application.streamingAssetsPathを基準にします。
  
  mediaDirPath:
    rootPathを基準に相対パスでメディアの場所を指定します。

  startLoad:
    AlpnaMediaManagerのStart()でメディアの読み込みができます。
  
  medias:
    読み込むメディアの設定をします。

    type:
    メディアの種類が画像か動画の選択をします。  

    id:
    Play/Pause/Stop関数で使うIDを指定します。

    path:
    画像の場合は、画像が入っているフォルダ名(パス)を指定し、動画の場合はファイル名を指定します。
    ※ mediaDirPathから相対パスで指定します。

    isLoop:
    ループするかを指定します。

    playOnAwake:
    メディアを読み込んだ後すぐに再生させるかを指定します。

    startVisible:
    メディアを読み込んだ後表示させるかを指定します。
    ※playOnAwake=trueのときstartVisible=falseにした場合、表示されます。
  
    parentObj:
      メディアGameObjectを入れる親のGameObjectを指定します。
    
    pos:
      表示する位置を指定します。(parentObjからの位置)
    
    angle:
      z軸回転を指定します。
    
    scale:
      大きさを指定します。
```

### Event
「Event」ではメディアが読み込まれた後、再生が終了した後に呼び出す関数を指定できるようになっています。
```  
  LoadedEvent():
    メディアの読み込みが終わったら実行されます。

  PlayEndEvent(string):
    メディアの再生が終わったら実行されます。stringはidになります。
    
```

# 関数一覧
### void LoadAlphaMedias()
medias変数に登録されたメディアを読み込みます。startLoad=trueのときはこの関数の実行は必要ありません。
```
// Example
[SerializeField] private AlphaMediaManager alphaMediaManager;

// Start is called before the first frame update
void Start()
{
    alphaMediaManager.LoadAlphaMedias();
}
```

### void Play(string id)
メデイアを再生します。
```  
  id:
    メディアID(media.id)を指定します。
```

### void Pause(string id)
メデイアを一時停止します。
```  
  id:
    メディアID(media.id)を指定します。
```

### void Stop(string id)
メデイアを停止します。
```  
  id:
    メディアID(media.id)を指定します。
```

### void Destroy(string id)
メデイアを安全にDestroyします。
```  
  id:
    メディアID(media.id)を指定します。
```