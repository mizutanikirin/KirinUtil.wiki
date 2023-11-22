# 概要
外部Textureの読み込み＋Image,RawImageへの割当の自動化など画像に関する関数をまとめたManagerです。  
  
※ ImageManagerDemo.unityにデモを用意しています。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Basic`のImageManagerボタンを押すとUtilのあるGameObject直下にimageManagerが追加されます。
3. Inspectorで画像ファイルパスなどを登録していきます。  
![ImageManager](https://github.com/mizutanikirin/KirinUtil/assets/4795806/8e9f4aa9-d511-4564-b4f1-308a2cd15be1)
4. このクラスをコードで使うときは`using KirinUtil;`を書いてください。


# Inspector/機能説明
### Common
「UI Image」「Only Texture」共通の設定をここでします。
```  
  rootPath:
    読み込む画像の基準ルートフォルダを指定します。
    [dataPath] Application.dataPathを基準にします。
    [persistentDataPath] Application.persistentDataPathを基準にします。
    [temporaryCachePath] Application.temporaryCachePathを基準にします。
    [streamingAssetsPath] Application.streamingAssetsPathを基準にします。
  
  imageDirPath:
    rootPathを基準に相対パスで画像の場所を指定します。
```

### UI Image
「UI Image」では外部画像を読み込みImage、RawImageに割り当てます。それに必要な情報をここで登録していきます。
```  
  awakeLoad:
    [True] Awake()で登録した画像を読み込みます。
    [False] Awake()で登録した画像を読み込みません。読み込む場合LoadImages()を呼び出してください。
  
  Images:
    ここに配列で画像の情報を登録していきます。
    
  fileName:
    画像のファイル名を拡張子付きで指定します。
    
  obj:
    読み込んだ画像を割り当てるGameObjectをしていします。
    ※ 指定できるのはImage, RawImageがアタッチされているGameObjectのみになります。
    
  visible:
    [True] objへのTextureの割当が終わった後にobjを表示します。
    [False] objへのTextureの割当が終わった後にobjを非表示にします。
    
  LoadedImageEvent():
    UI Imageに登録した全ての画像が読み込まれたら実行されます。
    
```

### Only Texture
「Only Texture」では外部画像を読み込みTexture2DのListに割り当てます。それに必要な情報をここで登録していきます。
```  
  awakeLoadTexture:
    [True] Awake()で登録した画像を読み込みます。
    [False] Awake()で登録した画像を読み込みません。読み込む場合LoadTexture2DList()を呼び出してください。
  
  textureFileNames:
    画像のファイル名を拡張子付きで指定します。読み込んだTexture2Dはtexturesに追加されていきます。
```

# UI Image関数一覧
### void LoadImages()
InspectorのImagesに登録された画像を読み込み、そのTextureをGameObjectに割り当てて行きます。
```
// Example
private void Start(){
  Util.image.LoadImages();
}
```

# Only Texture関数一覧
### void LoadTexture2DList()
InspectorのTextureFileNamesに登録された画像を読み込みます。
```
// Example
private void Start(){
  Util.image.LoadTexture2DList();
}

private void Sample(){
  // LoadTexture2DList()で読み込んだTexture2DはUtil.image.texturesで参照できます。
  Texture2D sampleTexture = Util.image.textures[0];
}
```


# その他関数一覧
### void LoadAndSetImage(string path, Image thisImage)
指定した画像をロードしてImageにセットする。

```  
  path:
    読み込む画像の絶対パスを指定します。
  
  thisImage:
    セットするImageを指定します。
```

### void LoadAndSetRawImage(string path, RawImage thisImage)
指定した画像をロードしてRawImageにセットする。

```  
  path:
    読み込む画像の絶対パスを指定します。
  
  thisImage:
    セットするRawImageを指定します。
```

### Texture2D LoadTexture2D(string path)
指定した画像をロードしてTexture2Dで返す

```  
  path:
    読み込む画像の絶対パスを指定します。
```

### byte[] LoadByte(string path)
指定した画像をロードしてbyte[]で返す

```  
  path:
    読み込む画像の絶対パスを指定します。
```

### void UnloadTexture(Texture texture)
textureをアンロードします。

```  
  texture:
    アンロードしたいTextureを指定します。
```