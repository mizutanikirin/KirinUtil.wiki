# 概要
外部のwavファイルを簡単に読み込み、再生ができるCompomentです。

# 使い方
[Kirinutil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。

例:BasicSetting(bool _cursor)を使う場合
```
using KirinUtil;

private void Start(){
  Util.BasicSetting(false);
}
```

# 関数一覧
### void BasicSetting(bool _cursor)
アプリの基本的な設定ができます。
```  
  _cursor 
    [True] 常にカーソルを表示させます。  
    [False] マウスが動いていないときはカーソルを非表示にします。
```

### void BasicSetting(Vector2 screenSize, bool fullscreen, int targetFps, bool _cursor)
アプリの基本的な設定ができます。
```
  screenSize:
    アプリの大きさを設定できます。

  fullscreen: 
    [True] フルスクリーンでアプリを表示
    [False] screenSizeで指定したサイズでアプリを表示

  targetFps:
    アプリのFPS(preferredRefreshRate)を設定できます。

  _cursor: 
    [True] 常にカーソルを表示させます。
    [False] マウスが動いていないときはカーソルを非表示にします。
```

### int[] ShuffleArray(int[] arr)
int型の配列をランダムに並び替えてint[]で返します。

### float[] ShuffleArray(float[] arr)
float型の配列をランダムに並び替えてfloat[]で返します。

### string[] ShuffleArray(string[] arr)
string型の配列をランダムに並び替えてstring[]で返します。

### Vector3[] ShuffleArray(Vector3[] arr)
Vector3型の配列をランダムに並び替えてVector3[]で返します。

###  bool DayArea(string _startDate, string _endDate)
現在の日が指定された期間(_startDateから_endDate)に入っているかどうか判別しboolで返します。
※_startDate、_endDateで指定した日は期間のうちに含まれます。
```
  _startDate:
    期間の始まり日を指定します。(形式：10/4)

  _endDate: 
    期間の終わり日を指定します。(形式：10/4)
```
```
// Example
bool flag = Util.DayArea("4/1", "6/10");
```

###  bool TimeArea(string startTime, string nowTime, string endTime)
nowTimeが指定された期間(startTimeからendTime)に入っているかどうか判別しboolで返します。
※_startDate、_endDateで指定した時分は期間のうちに含まれます。
```
  startTime:
    期間の始まり時分を指定します。(形式：10:4)

  _endDate: 
    期間の終わり時分を指定します。(形式：10:4)

  _endDate: 
    期間の終わり時分を指定します。(形式：10:4)
```
```
// Example
bool flag = Util.DayArea("6:0", "15:4", "19:20"); // True
bool flag = Util.DayArea("6:0", "6:0", "15:4"); // True
bool flag = Util.DayArea("6:0", "15:4", "15:4"); // True
bool flag = Util.DayArea("6:0", "15:4", "10:0"); // False
```

###  bool WeekArea(int _startWeek, int _endWeek)
現在の曜日が指定された期間(_startWeekから_endWeek)に入っているかどうか判別しboolで返します。
※_startWeek、_endWeekで指定した日は期間のうちに含まれます。
```
  _startWeek:
    期間の始まり曜日(int)を指定します。

  _endWeek: 
    期間の終わり曜日(int)を指定します。
    
  指定する曜日番号: 
    0: Sunday
    1: Monday
    2: Tuesday
    3: Wednesday
    4: Thursday
    5: Friday
    6: Saturday
```
```
// Example
bool flag = Util.DayArea(0, 6);
```

### float Angle2(Vector2 p1, Vector2 p2)
指定した位置2点間の角度を返します。

### float Angle3(Vector2 p0, Vector2 p1, Vector2 p2)
指定した位置3点を結んだ線の角度を返します。

### float To360Angle(float angle)
引数で指定した角度を0～360度になるように返します。
```
// Example
float angle1 = Util.To360Angle(-180);  // 180
float angle2 = Util.To360Angle(640);  // 280
```

### float Deg2Rad(float degAngle)
度からラジアンに変換してfloatで返します。

### float Deg2Rad(float degAngle)
ラジアンから度に変換してfloatで返します。

### string AddZero(int num, int digits)
指定した桁数にしてstringで返します。
```
// Example
string num1 = AddZero(1, 3);  // 001
string num2 = AddZero(10, 3);  // 010
```

### comming soon