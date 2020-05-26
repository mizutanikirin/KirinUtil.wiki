# 概要
外部のwavファイルを簡単に読み込み、再生などコントロールができるManagerです。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Basic`のSoundManagerボタンを押すとUtilのあるGameObject直下にSoundManagerが追加されます。
3. Inspectorで音声ファイルなどを登録していきます。  
![SoundManager](https://user-images.githubusercontent.com/4795806/76400284-6a374100-63c3-11ea-9cc3-7a02c3123151.png)
4. このクラスをコードで使うときは`using KirinUtil;`を書いてください。

# Inspector/機能説明
### Common
「SE」「BGM」共通の設定をここでします。
```  
  rootPath:
    読み込む画像の基準ルートフォルダを指定します。
    [dataPath] Application.dataPathを基準にします。
    [persistentDataPath] Application.persistentDataPathを基準にします。
    [temporaryCachePath] Application.temporaryCachePathを基準にします。
    [streamingAssetsPath] Application.streamingAssetsPathを基準にします。
  
  soundDirPath:
    rootPathを基準に相対パスで音声ファイルの場所を指定します。
  
  awakeLoad:
    True: Inspectorで登録した音をAwake()で読み込みます。
    False: Inspectorで登録した音をAwake()で読み込みません。
```

### SE
SEは基本的にループ再生させない単発の音を鳴らすときに使います。
```  
  seSound:
    ここにSEの情報を入れていきます。
  
  id:
    seSoundのIDを指定します。
    ※現バージョンではidを使いません。今後idで再生などできるようにする予定です。
  
  fileName:
    音のファイル名を拡張子付きで指定します。
  
  mute:
    [True] 初期状態でMuteにします。
    [False] 初期状態でMuteにしません。
  
  volume:
    音の大きさを指定します。(0.0f～1.0f)
  
  loop:
    [True] ループ再生させます。
    [False] 1度だけ再生されます。
    
```

### BGM
BGMは基本的にループ再生する音を鳴らすときに使います。
```  
  bgmSound:
    ここにBGMの情報を入れていきます。
  
  id:
    bgmSoundのIDを指定します。
    ※現バージョンではidを使いません。今後idで再生などできるようにする予定です。
  
  fileName:
    音のファイル名を拡張子付きで指定します。
  
  mute:
    [True] 初期状態でMuteにします。
    [False] 初期状態でMuteにしません。
  
  volume:
    音の大きさを指定します。(0.0f～1.0f)
    
```

# 共通の関数一覧
### void LoadSounds()
Inspectorに登録されている音ファイル(BGM、SE)を読み込みます。
```
// Example
private void Start(){
  Util.sound.LoadSounds();
}
```

### void AllStop()
BGM、SE全ての再生中の音を止めます。
```
// Example
private void Start(){
  Util.sound.AllStop();
}
```

# SEの関数一覧
### void PlaySE(int index, bool playingPlay = true )
SEの音を再生します。
```  
  index:
    seSoundのList番号を指定します。
  
  playingPlay:
    [True] 同じ音がすでに再生されていても再生します。
    [False] 同じ音がすでに再生されていた場合再生しません。
```

### void SetSEMute(int index, bool mute)
指定した番号のSEのMuteを変更します。
```  
  index:
    seSoundのList番号を指定します。
  
  mute:
    [True] 無音にする。
    [False] 無音にしない。
```

### void SetSEVolume(int index, float volume)
指定した番号のSEのVolumeを変更します。
```  
  index:
    seSoundのList番号を指定します。
  
  volume:
    音の大きさを指定します。(0.0f～1.0f)
```

### void StopSE()
再生されているSEを全て止めます。

### void StopSE(int index)
再生されているSEを全て止めます。
```  
  index:
    seSoundのList番号を指定します。
```

### bool IsPlaying(int index)
指定した番号のSEを止めます。
```  
  index:
    seSoundのList番号を指定します。
```

### float GetCurrntTime(int index) 
指定した番号のSEの現在の再生時間を返します。
```  
  index:
    seSoundのList番号を指定します。
```
```
// Example
private void Start(){
  Util.sound.PlaySE(0);
  float currntTime = Util.sound.GetCurrntTime(0);
}
```

# BGMの関数一覧
### void PlayBGM(int index)
指定した番号のBGMを再生します。他のBGMが鳴っているときはそのBGMを止めて再生されます。
```  
  index:
    bgmSoundのList番号を指定します。
```

### void SetBGMMute(int index, bool mute)
指定した番号のBGMのMuteを変更します。
```  
  index:
    bgmSoundのList番号を指定します。
  
  mute:
    [True] 無音にする。
    [False] 無音にしない。
```

### void SetBGMMute(bool mute)
再生中のBGMのMuteを変更します。
```  
  mute:
    [True] 無音にする。
    [False] 無音にしない。
```

### void SetBGMVolume(int index, float volume)
指定した番号のBGMのVolumeを変更します。
```  
  index:
    bgmSoundのList番号を指定します。
  
  volume:
    音の大きさを指定します。(0.0f～1.0f)
```

### void SetBGMVolume(float volume)
再生中のBGMのVolumeを変更します。
```  
  volume:
    音の大きさを指定します。(0.0f～1.0f)
```

### void StopBGM()
再生されているBGMを止めます。

### void BGMFadeout()
再生されているBGMを徐々に音を小さくしながら止めます。

# LoadAndPlayの関数一覧
LoadAndPlayはループ再生させない単発の音を鳴らすときに使います。これはBGM、SEと違いInspectorに音情報を登録せずに「音読み込み＋再生」をまとめて行います。

### void LoadAndPlay(string soundPath, float volume, string id)
音ファイルを読み込み再生させます。
```  
  soundPath:
    音のファイルを絶対パスで指定します。
    
  volume:
    音の大きさを指定します。(0.0f～1.0f)
    
  id:
    StopOneShotSound()などで指定するidを登録します。
```

### bool LoadedOneShotSound(string id)
LoadAndPlay()で指定したIDのファイルの読み込みが終わっているかをboolで返します。
```  
  id:
    LoadAndPlay()で登録したidを指定します。
```
```
private void Start(){
  Util.sound.LoadAndPlay(Application.dataPath + "test.wav", 1.0f, "test");
  
  // この場合読み込み直後なのでFalseが返ってくるはずです。
  bool loaded = Util.sound.LoadedOneShotSound("test");
}
```

### bool IsPlayingOneShotSound(string id)
LoadAndPlay()で指定したIDが再生中かをboolで返します。
```  
  id:
    LoadAndPlay()で登録したidを指定します。
```

### void StopOneShotSound(string id)
指定したIDの音を止めます。
```  
  id:
    LoadAndPlay()で登録したidを指定します。
```