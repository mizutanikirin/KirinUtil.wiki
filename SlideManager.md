# 概要
uGUIで画像/動画のスライドを簡単に作ることができます。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。(※MovieManagerを使うため[AVProVideo](https://assetstore.unity.com/packages/tools/video/avpro-video-56355)が必要です。)
2. `Inspector > Util > Option`のSlideManagerボタンを押すとUtilのあるGameObject直下にSlideManagerが追加されます。
3. InspectorでPrefabなど登録していきます。  
![SlideManager](https://user-images.githubusercontent.com/4795806/75853826-35127800-5e32-11ea-8d44-22e9da50a12a.png)  

```  
  imgaePrefab:
    [KirinUtil/Prefab/imagePrefab]を指定してください。
    
  moviePrefab:
    [KirinUtil/Prefab/moviePrefab]を指定してください。
    
  rootPath:
    スライドコンテンツが入っているルート基準を指定します。
    [dataPath] Application.dataPathを基準にします。
    [persistentDataPath] Application.persistentDataPathを基準にします。
    [temporaryCachePath] Application.temporaryCachePathを基準にします。
    [streamingAssetsPath] Application.streamingAssetsPathを基準にします。
    
  slideList:
    スライドコンテンツをここに登録していきます。複数登録可能です。
    
  id:
    スライドIDを指定します。このIDを使ってコードでコントロールしていきます。
    
  parentObj:
    スライドGameObjectを入れる親のGameObjectを指定します。
    
  folderPath:
    スライドコンテンツが入っているフォルダを指定します。rootPathからの相対パスで指定します。
  
  fileName:
    読み込むファイル名を指定していきます。使用できる拡張子はjpg,png,mp4になります。
  
  timeList:
    各コンテンツを表示させる時間を指定します。動画の場合は動画の長さ表示されるので指定しても無視されます。
  
  SlideEndEvent(string):
    ここに関数を登録するとスライドが終わったら実行されます。
```
4. コードを書き登録したスライドを表示していきます。このクラスをコードで使うときは`using KirinUtil;`を書いてください。

# 関数一覧
### void Set()
Inspectorに登録されたスライドを作成します。  
※ Inspectorで動画を登録した場合Set()をした後にLoadUIMovies()を実行してください。
```
// Example
public SlideManager slide;

private void Start(){
  slide.Set();

  // 動画を登録した場合LoadUIMovies()する。
  //Util.movie.LoadUIMovies();
}
```

### void Play(string id)
指定したIDのスライドを始めます。  
※ スライドは複数同時に再生できません。
```
// Example
public SlideManager slide;

private void Start(){
  slide.Set();
  
  slide.Play(0);
}
```

### void Stop()
指定したIDのスライドを止めます。
```
// Example
public SlideManager slide;

private void Start(){
  slide.Set();
  
  slide.Play("slide1");
  slide.Stop();
}
```