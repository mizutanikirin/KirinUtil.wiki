# 概要
Timerはいわゆるタイマーの機能を持っているComponentです。  

# 使い方
1. [Kirinutil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. このクラスを使うときは`using KirinUtil;`を書いてください。

# プロパティ一覧
### float CurrentTime
Timerの現在の時間(秒)を取得できます。

### float RemainingTime
Timerの現在の残り時間(秒)を取得できます。

### float LimitTime
Timerの制限時間を設定、取得できます。

### bool IsEnable
Timerの有効/無効の設定、取得できます。

# 関数一覧
### bool Update()
Timerを進めます。

```
// Example
using KirinUtil;

private Timer timer;

void Start(){
  timer = new Timer();
  timer.LimitTime = 10;
}

void Update(){
  if(timer.Update()){
    // LimitTimeで設定した時間が経つとここが実行される
  }
}
```