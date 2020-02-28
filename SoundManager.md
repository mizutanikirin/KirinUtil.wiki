## SoundManager
### 概要
外部のwavファイルを簡単に読み込み、再生ができるCompomentです。  
![SoundManager](https://user-images.githubusercontent.com/4795806/75512231-11b38b80-5a34-11ea-9432-7350644aae95.png)

### 使い方
`Util > Basic`のSoundManagerボタンを押すとUtilのあるGameObject直下にSoundManagerが追加されます。

<b>1. SEの使い方</b>  
SEは基本的にループ再生させない単発の音を鳴らすときに使います。`Inspector > SeSound`に音の情報を登録して使います。以下にSEでできることを書いていきます。

```
using KirinUtil;

void Start(){
  // Inspectorに登録されている音ファイル(BGM、SE)を読み込みます。
  Util.sound.LoadSounds();
}

// InspectorのLoaded Eventにこの関数を登録します。
// そうすると音ファイルの読み込みが終わったあとにこの関数が呼び出されます。
public void Loaded(){
  // 指定した番号のSEを再生
  // この場合SeSoundに登録した0番目の音を再生します。
  Util.sound.PlaySE(0);
  
  // 第2引数をつけた場合
  // True: 同じ番号の音がすでに再生されていても再生されます。
  // False: 同じ番号の音がすでに再生されていても再生されません。
  Util.sound.PlaySE(0, True);
  
  // 指定した番号のSEのMuteを変更します。
  // SetSEMute(int index, bool mute)
  Util.sound.SetSEMute(0, True);
  
  // 指定した番号のSEのVolumeを変更します。
  // SetSEVolume(int index, float volume)
  Util.sound.SetSEVolume(0, 0.5f);
  
  // 再生されているSEを全て止めます。
  Util.sound.StopSE();
  
  // 指定した番号のSEを止めます。
  Util.sound.StopSE(0);
  
  // 指定した番号のSE再生中だとTrueが、停止中だとFalseが返ってきます。
  bool isPlay = Util.sound.IsPlaying(0);
  
  // 指定した番号のSEの現在の再生時間を返します。
  float currntTime = Util.sound.GetCurrntTime(0);
}
```

<b>2. BGMの使い方</b>  
BGMは基本的にループ再生する音を鳴らすときに使います。`Inspector > BgmSound`に音の情報を登録して使います。以下にBGMでできることを書いていきます。

```
using KirinUtil;

void Start(){
  // Inspectorに登録されている音ファイル(BGM、SE)を読み込みます。
  Util.sound.LoadSounds();
}

// InspectorのLoaded Eventにこの関数を登録します。
// そうすると音ファイルの読み込みが終わったあとにこの関数が呼び出されます。
public void Loaded(){
  // 指定した番号のBGMを再生。他のBGMが鳴っているときはそのBGMを止めて再生されます。
  // この場合BgmSoundに登録した0番目の音を再生します。
  Util.sound.PlayBGM(0);
  
  // 指定した番号のBGMのMuteを変更します。
  // SetBGMMute(int index, bool mute)
  Util.sound.SetBGMMute(0, True);
  
  // 再生中のBGMの無音にします。
  Util.sound.SetBGMMute(0);
  
  // 指定した番号のBGMのVolumeを変更します。
  // SetBGMVolume(int index, float volume)
  Util.sound.SetBGMVolume(0, 0.5f);
  
  // 再生中のBGMのVolumeを変更します。
  Util.sound.SetBGMVolume(0.5f);
  
  // BGMを止めます。
  Util.sound.StopBGM();
  
  // 指定した番号のSEを止めます。
  Util.sound.StopSE(0);
  
  // BGMの音を徐々に下げながら停止します。
  Util.sound.BGMFadeout();
}
```

<b>3. LoadAndPlayの使い方</b>  
LoadAndPlayはループ再生させない単発の音を鳴らすときに使います。これはBGM、SEと違いInspectorに音情報を登録せずに「音読み込み＋再生」をまとめて行います。以下にLoadAndPlayでできることを書いていきます。

```
private void Function(){
  // 音読み込み＋再生
  // LoadAndPlay(string soundPath, float volume, string id)
  Util.sound.LoadAndPlay(Application.dataPath + "test.wav", 1.0f, "test");
  
  // 一度LoadAndPlayで読み込んだ音を再度鳴らす
  // LoadedOneShotSound(string id)
  Util.sound.LoadedOneShotSound("test");
  
  // 指定したIDが再生中だとTrueが、停止中だとFalseが返ってきます。
  // IsPlayingOneShotSound(string id)
  bool isPlaying = IsPlayingOneShotSound("test");
  
  // 指定したIDの音を止めます。
  // StopOneShotSound(string id)
  Util.sound.StopOneShotSound("test");
  
}
```