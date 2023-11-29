# 概要
カウントダウンを簡単に実装できます。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`のCountDownボタンを押すとUtilのあるGameObject直下にCountDownが追加されます。
3. このクラスを使うときは`using KirinUtil;`を書いてください。

# 関数一覧
### void Set(int thisLimitTime, string id="Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときカウントだけがされます。
```  
  thisLimitTime:
    制限時間(秒)を指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

```
// Example
public CountDown countDown;

private void Start(){
  countDown.SetCountDown(10);
}
```

### void Set(int thisLimitTime, Text thisTimerText, string beforeText = "", string afterText = "", string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示されます。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextを指定します。
    
  beforeText:
    thisTimerTextの前に表示するstringを指定します。
    
  afterText:
    thisTimerTextの後ろに表示するstringを指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```
```
// Example
public CountDown countDown;
public Text text;

private void Start(){
  countDown.SetCountDown(10, text);
}
```

### void Set(int thisLimitTime, TextMeshProUGUI thisTimerText, string beforeText = "", string afterText = "", string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示されます。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextMeshProUGUIを指定します。
    
  beforeText:
    thisTimerTextの前に表示するstringを指定します。
    
  afterText:
    thisTimerTextの後ろに表示するstringを指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, Text thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum,　string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、カウントするたびに音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```
```
// Example
public CountDown countDown;
public Text text;

private void Start(){
  // 以下の場合
  // - 10秒カウントダウンをします。
  // - textにカウントを表示します。
  // - 0秒では音を鳴らしません。
  // - soundManagerのseSoundの0番目の音を鳴らします。
  countDown.SetCountDown(10, text, false, 0);
}
```
### void Set(int thisLimitTime, Text thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum, string beforeText, string afterText, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、カウントするたびに音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。
    
  beforeText:
    thisTimerTextの前に表示するstringを指定します。
    
  afterText:
    thisTimerTextの後ろに表示するstringを指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, Text thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum, int thisSoundPreNum, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、thisSoundPreNum秒前から音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 
    
  thisSoundPreNum:
    何秒前から音を鳴らすかを指定します。-1の場合全てのカウントで音がなります。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, Text thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum, int thisSoundPreNum, string beforeText, string afterText, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、thisSoundPreNum秒前から音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 
    
  thisSoundPreNum:
    何秒前から音を鳴らすかを指定します。-1の場合全てのカウントで音がなります。
    
  beforeText:
    thisTimerTextの前に表示するstringを指定します。
    
  afterText:
    thisTimerTextの後ろに表示するstringを指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, TextMeshProUGUI thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、カウントするたびに音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextMeshProUGUIを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, TextMeshProUGUI thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum, string beforeText, string afterText, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、カウントするたびに音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextMeshProUGUIを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 
    
  beforeText:
    thisTimerTextの前に表示するstringを指定します。
    
  afterText:
    thisTimerTextの後ろに表示するstringを指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, TextMeshProUGUI thisTimerText, bool thisZeroSoundPlay,　int thisSoundSENum, int thisSoundPreNum, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、thisSoundPreNum秒前から音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextMeshProUGUIを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 
    
  thisSoundPreNum:
    何秒前から音を鳴らすかを指定します。-1の場合全てのカウントで音がなります。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, TextMeshProUGUI thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum, int thisSoundPreNum, string beforeText, string afterText, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示され、thisSoundPreNum秒前から音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextMeshProUGUIを指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 
    
  thisSoundPreNum:
    何秒前から音を鳴らすかを指定します。-1の場合全てのカウントで音がなります。
    
  beforeText:
    thisTimerTextの前に表示するstringを指定します。
    
  afterText:
    thisTimerTextの後ろに表示するstringを指定します。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void Set(int thisLimitTime, bool thisZeroSoundPlay, int thisSoundSENum, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときカウントするたびに音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### void int thisLimitTime, bool thisZeroSoundPlay, int thisSoundSENum, int thisSoundPreNum, string id = "Main")
カウントダウンをセットします。  
※ Update2()を呼び出したときthisSoundPreNum秒前から音が鳴ります。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisZeroSoundPlay:
    [True] カウントが0になったときに音を鳴らします。 
    [False] カウントが0になったときに音を鳴らしません。
    
  thisSoundSENum:
    soundManagerのseSound(※1)で登録した音の配列番号を指定します。 
    
  thisSoundPreNum:
    何秒前から音を鳴らすかを指定します。-1の場合全てのカウントで音がなります。

  id:
    CountDownを同時に複数使用する際はid(string)を指定します。
```

### bool Update2(string id = "Main")
カウントダウンを進めます。
```
  id:
    CountDownを同時に複数使用する際はSet()で指定したid(string)を指定します。
```
```
// Example
public CountDown countDown;
public Text text;

private void Start(){
  countDown.SetCountDown(10);
}

private void Update(){
  if (countDown.Update2()) {
    // カウントが0になるとここが実行される
  }
}
```

### int CurrentTime(string id = "Main")
現在のカウントダウンの残り秒数を取得します。
```
  id:
    CountDownを同時に複数使用する際はSet()で指定したid(string)を指定します。
```

(※1) [SoundManager](https://github.com/mizutanikirin/KirinUtil/wiki/SoundManager)はこちらを見てください。