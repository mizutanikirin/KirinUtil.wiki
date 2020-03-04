# 概要
カウントダウンを簡単に実装できます。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`のCountDownボタンを押すとUtilのあるGameObject直下にCountDownが追加されます。
3. このクラスを使うときは`using KirinUtil;`を書いてください。

# 関数一覧
### void SetCountDown(int thisLimitTime)
カウントダウンをセットします。  
※ Update2()を呼び出したときカウントだけがされます。
```  
  thisLimitTime:
    制限時間(秒)を指定します。
```

```
// Example
using KirinUtil;

public CountDown countDown;

private void Start(){
  countDown.SetCountDown(10);
}
```

### void SetCountDown(int thisLimitTime, Text thisTimerText)
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示されます。
```
  thisLimitTime:
    制限時間(秒)を指定します。
    
  thisTimerText:
    カウントを表示させたいTextを指定します。
```
```
// Example
using KirinUtil;

public CountDown countDown;
public Text text;

private void Start(){
  countDown.SetCountDown(10, text);
}
```

### void SetCountDown(int thisLimitTime, Text thisTimerText, bool thisZeroSoundPlay, int thisSoundSENum, int thisSoundPreNum = -1)
カウントダウンをセットします。  
※ Update2()を呼び出したときthisTimerTextに現在のカウントが表示されます。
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
```
```
// Example
using KirinUtil;

public CountDown countDown;
public Text text;

private void Start(){
  // 以下の場合
  // - 10秒カウントダウンをします。
  // - textにカウントを表示します。
  // - 0秒では音を鳴らしません。
  // - soundManagerのseSoundの0番目の音を鳴らします。
  // - カウント音は5秒前から鳴らします。
  countDown.SetCountDown(10, text, false, 0, 5);
}
```

### bool Update2()
カウントダウンを進めます。
```
// Example
using KirinUtil;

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

(※1) [SoundManager](https://github.com/mizutanikirin/KirinUtil/wiki/SoundManager)はこちらを見てください。