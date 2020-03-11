# 概要
GameObjectの作成、フェードなどGameObjectに関する関数を主にまとめたComponentです。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. このクラスをコードで使うときは`using KirinUtil;`を書いてください。

# 関数一覧
### void FadeInOut(GameObject _nowObj, GameObject _nextObj, float _fadeTime, float _delayTime)
同時に_nowObjをフェードアウトし、_nextObjをフェードインさせます。  
※ uGUIのGameObjectはあとに書くFadeInOutUI()を使用してください。  
※ _nowObj、_nextObjともにmaterialのshaderはStandardのTransparent設定にするなど透過できる設定にしておいてください。
```  
  _nowObj:
    フェードアウトしたいGameObjectを指定します。
  
  _nextObj:
    フェードインしたいGameObjectを指定します。
  
  _fadeTime:
    フェードする時間(秒)を指定します。
  
  _delayTime:
    フェードするまでの時間(秒)を指定します。
```

```
// Example
using KirinUtil;

public GameObject nowObj;
public GameObject nextObj;

private void Start(){
  Util.media.FadeInOut(nowObj, nextObj, 0.5f, 0);
}
```

### void FadeIn(GameObject _obj, float _fadeTime, float _delayTime, float toAlpha = 1)
GameObjectをフェードインさせます。  
※ uGUIのGameObjectはあとに書くFadeInUI()を使用してください。  
※ _objはmaterialのshaderはStandardのTransparent設定にするなど透過できる設定にしておいてください。
```  
  _obj:
    フェードインしたいGameObjectを指定します。
  
  _fadeTime:
    フェードする時間(秒)を指定します。
  
  _delayTime:
    フェードするまでの時間(秒)を指定します。
  
  toAlpha:
    フェードインするアルファの値を指定します。
```

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.FadeIn(nowObj, 0.5f, 0, 0.8f);
}
```

### void FadeOut(GameObject _obj, float _fadeTime, float _delayTime, float toAlpha = 0)
GameObjectをフェードインさせます。  
※ uGUIのGameObjectはあとに書くFadeOutUI()を使用してください。  
※ _objはmaterialのshaderはStandardのTransparent設定にするなど透過できる設定にしておいてください。
```  
  _obj:
    フェードアウトしたいGameObjectを指定します。
  
  _fadeTime:
    フェードする時間(秒)を指定します。
  
  _delayTime:
    フェードするまでの時間(秒)を指定します。
  
  toAlpha:
    フェードアウトするアルファの値を指定します。
```

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.FadeOut(nowObj, 0.5f, 0, 0.1f);
}
```

### void FadeInOutUI(GameObject inObj, GameObject outObj, float time, float delay, iTween.EaseType easetype = iTween.EaseType.easeOutCubic)
同時にinObjをフェードインし、outObjをフェードアウトさせます。  
※ GameObjectにFadeGuiクラスがアタッチされていない場合追加されます。
```  
  inObj:
    フェードインしたいGameObjectを指定します。
  
  outObj:
    フェードアウトしたいGameObjectを指定します。
  
  time:
    フェードする時間(秒)を指定します。
  
  delay:
    フェードするまでの時間(秒)を指定します。
  
  easetype:
    フェードするiTween.EaseTypeを指定します。
```

```
// Example
using KirinUtil;

public GameObject inObj;
public GameObject outObj;

private void Start(){
  Util.media.FadeInOutUI(inObj, outObj, 0.5f, 0, iTween.EaseType.easeInOutCubic);
}
```

### void FadeInUI(GameObject obj, float time, float delay, float toAlpha = 1, iTween.EaseType easetype = iTween.EaseType.easeOutCubic)
GameObject(uGUI)をフェードインします。  
※ GameObjectにFadeGuiクラスがアタッチされていない場合追加されます。
```  
  obj:
    フェードインしたいGameObjectを指定します。
  
  time:
    フェードする時間(秒)を指定します。
  
  delay:
    フェードするまでの時間(秒)を指定します。
  
  easetype:
    フェードするiTween.EaseTypeを指定します。
  
  toAlpha:
    フェードインするアルファの値を指定します。
    
  easetype:
    フェードするiTween.EaseTypeを指定します。
```

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.FadeInUI(obj, 0.5f, 0, 1, iTween.EaseType.easeInOutCubic);
}
```

### void FadeOutUI(GameObject obj, float time, float delay, float toAlpha = 1, iTween.EaseType easetype = iTween.EaseType.easeOutCubic)
GameObject(uGUI)をフェードアウトします。  
※ GameObjectにFadeGuiクラスがアタッチされていない場合追加されます。
```  
  obj:
    フェードアウトしたいGameObjectを指定します。
  
  time:
    フェードする時間(秒)を指定します。
  
  delay:
    フェードするまでの時間(秒)を指定します。
  
  easetype:
    フェードするiTween.EaseTypeを指定します。
  
  toAlpha:
    フェードインするアルファの値を指定します。
    
  easetype:
    フェードするiTween.EaseTypeを指定します。
```

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.FadeOutUI(obj, 0.5f, 0, 1, iTween.EaseType.easeInOutCubic);
}
```

### void CloneGameObject(GameObject obj, GameObject parentObj, string name = "")
指定した親GameObjectに指定したGameObjectをコピーします。
```  
  obj:
    コピーしたいGameObjectを指定します。
  
  parentObj:
    親GameObjectを指定します。
  
  name:
    新しくできたGameObjectの名前を指定します。
```

```
// Example
using KirinUtil;

public GameObject obj;
public GameObject parentObj;

private void Start(){
  Util.media.CloneGameObject(obj, parentObj);
}
```

### void SetCenter(GameObject obj, Camera cam)
カメラの中央にGameObjectを移動させます。
```  
  obj:
    中央に表示させたいGameObjectを指定します。
  
  cam:
    カメラを指定します。
```

```
// Example
using KirinUtil;

public GameObject obj;
public Camera camera;

private void Start(){
  Util.media.SetCenter(obj, camera);
}
```

### List<GameObject> GetAllGameObject(GameObject parentObj)
指定した親GameObjectに入っている全ての子GameObjectをList<GameObject>にして返します。

```
// Example
using KirinUtil;

public GameObject parentObj;

private void Start(){
  List<GameObject> objList = Util.media.GetAllGameObject(parentObj);
}
```

### List<GameObject> GetAllGameObject(GameObject parentObj, string name)
指定した親GameObjectに入っている指定の文字が入っている子GameObjectをList<GameObject>にして返します。
```
// Example
using KirinUtil;

public GameObject parentObj;

private void Start(){
  List<GameObject> objList = Util.media.GetAllGameObject(parentObj, "abc");
}
```

### List<GameObject> GetChildGameObject(GameObject parentObj)
指定した親GameObject直下の子GameObjectをList<GameObject>にして返します。
```
// Example
using KirinUtil;

public GameObject parentObj;

private void Start(){
  List<GameObject> objList = Util.media.GetChildGameObject(parentObj);
}
```

### List<GameObject> GetChildGameObject(GameObject parentObj, string name)
指定した親GameObject直下の指定の文字が入っている子GameObjectをList<GameObject>にして返します。
```
// Example
using KirinUtil;

public GameObject parentObj;

private void Start(){
  List<GameObject> objList = Util.media.GetChildGameObject(parentObj, "abc");
}
```

### void DeleteAllGameObject(GameObject parentObj, bool delParent)
指定した親GameObjectにある子GameObjectを全てDestroy()します。
```  
  parentObj:
    親GameObjectを指定します。
  
  delParent:
    [True] 親GameObjectも消す。
    [False] 親GameObjectは残す。
```

```
// Example
using KirinUtil;

public GameObject parentObj;

private void Start(){
  Util.media.DeleteAllGameObject(parentObj, false);
}
```

### void SetAlpha(GameObject obj, float alpha)
GameObjectを透過させます。  
※ objはmaterialのshaderはStandardのTransparent設定にするなど透過できる設定にしておいてください。
```  
  obj:
    透過したいGameObjectを指定します。
  
  alpha:
    アルファを指定します。(0.0f~1.0f)
```

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.SetAlpha(obj, 0.5f);
}
```

### void SetAlphaAllGameObject(GameObject parentObj, float alpha)
parentObjに入っている子GameObjectを全て透過させます。  
※ objはmaterialのshaderはStandardのTransparent設定にするなど透過できる設定にしておいてください。
```  
  parentObj:
    透過したいGameObjectを指定します。
  
  alpha:
    アルファを指定します。(0.0f~1.0f)
```

```
// Example
using KirinUtil;

public GameObject parentObj;

private void Start(){
  Util.media.SetAlphaAllGameObject(parentObj, 0.5f);
}
```

### void ChangeTextureBright(GameObject obj, float bright)
GameObjectのマテリアルのTextureの明るさを変更できます。
```  
  obj:
    透過したいGameObjectを指定します。
  
  bright:
    明るさを指定します。(0~255)
```

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.ChangeTextureBright(obj, 100);
}
```

### Color HexToColor(string hex)
色をhex形式からColorへ変換します。

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Color color = Util.media.HexToColor("#ffcc00");
}
```

### string GetGameObjectPath(GameObject targetObj)
GameObjectのパスを返します。

```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  string path = Util.media.GetGameObjectPath(obj);  // 例: Canvas/parentObj/obj
}
```

### void ChangeAllLayer(GameObject prentObj, string layerName)
親GameObjectに入っているGameObjectを全て指定したレイヤに変更します。
```  
  parentObj:
    透過したいGameObjectを指定します。
  
  layerName:
    レイヤ名を指定します。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.ChangeAllLayer(obj, "UI");
}
```

### GameObject CreateUIObj(GameObject prefab, GameObject parentObj, string name, Vector3 pos, Vector3 rotate, Vector3 scale)
名前、位置、回転、大きさを一度に決めてGameObjectを作成します。  
※ 位置はlocalPositionになります。
```  
  prefab:
    prefabを指定します。
  
  parentObj:
    親GameObjectを指定します。
  
  name:
    名前を指定します。
  
  pos:
    位置を指定します。
  
  rotate:
    回転をVector3で指定します。
  
  scale:
    大きさを指定します。
```
```
// Example
using KirinUtil;

public GameObject prefabObj;
public GameObject parentObj;

private void Start(){
  GameObject obj = Util.media.CreateUIObj(prefabObj, parentObj, "obj", Vector3.zero, new Vector3(0, 90, 0), Vector3.one);
}
```

### GameObject CreateObj(GameObject prefab, GameObject parentObj, string name, Vector3 pos, Vector3 rotate, Vector3 scale)
名前、位置、回転、大きさを一度に決めてGameObjectを作成します。  
※ 位置はpositionになります。
```  
  prefab:
    prefabを指定します。
  
  parentObj:
    親GameObjectを指定します。
  
  name:
    名前を指定します。
  
  pos:
    位置を指定します。
  
  rotate:
    回転をVector3で指定します。
  
  scale:
    大きさを指定します。
```
```
// Example
using KirinUtil;

public GameObject prefabObj;
public GameObject parentObj;

private void Start(){
  GameObject obj = Util.media.CreateObj(prefabObj, parentObj, "obj", Vector3.zero, new Vector3(0, 90, 0), Vector3.one);
}
```

### Vector2 AdjustResolutionHeight(Vector2 originalResolution, float height)
高さを基準に縦横比を維持して大きさを変更したときの縦横の値を返します。
```  
  originalResolution:
    元の大きさを指定します。
  
  height:
    基準となる高さを指定します。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Vector2 size = Util.media.AdjustResolutionHeight(new Vector2(320, 240), 120);
  // size = (160, 120)
}
```

### void UIDisplay(GameObject obj, FadeType fadeType, Direction direction, float animTime = 1f, float movePixel = 10f)
GameObject(uGUI)がフェードイン+少し移動しながら表示/非表示します。  
※ メッセージボックスやパネルがフェードしながら移動表示/非表示される使用を想定しています。
```  
  obj:
    表示させたいGameObjectを指定します。
  
  fadeType:
    フェードの種類を指定します。
    [FadeType.FadeIn] フェードイン
    [FadeType.FadeOut] フェードアウト
  
  direction:
    どちらの方に移動するかを指定します。
    [Direction.Up] 上へ移動
    [Direction.Down] 下へ移動
    [Direction.Left] 左へ移動
    [Direction.Right] 右へ移動
  
  animTime:
    アニメーションの時間(秒)を指定します。
  
  movePixel:
    移動させるピクセル数を指定します。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.UIDisplay(obj, FadeType.FadeIn, Direction.Up, 1f, 10f);
}
```

### Vector2 GetUISize(GameObject uiObj)
GameObject(uGUI)の縦横ピクセル数を返します。

### Vector2 GetUISize(Image uiObj)
Imageの縦横ピクセル数を返します。

### Vector2 GetUISize(RawImage uiObj)
RawImageの縦横ピクセル数を返します。

### Vector2 GetUISize(Button uiObj)
Buttonの縦横ピクセル数を返します。

### void SetUISize(GameObject uiObj, Vector2 size)
GameObject(uGUI)をsizeの大きさに変えます。

### void SetUISize(Image uiObj, Vector2 size)
Imageをsizeの大きさに変えます。

### void SetUISize(RawImage uiObj, Vector2 size)
RawImageをsizeの大きさに変えます。

### void SetUISize(Button uiObj, Vector2 size)
Buttonをsizeの大きさに変えます。

### void MoveHorizon(GameObject obj, float moveValue, float moveTime, float delay, int times = -1, bool islocal = true, bool returnInitPos = false)
左右横移動を繰り返します。
```  
  obj:
    移動したいGameObjectを指定します。
  
  moveValue:
    移動したい距離を指定します。
  
  moveTime:
    移動する時間(秒)を指定します。
    
  delay:
    開始するまでの時間(秒)を指定します。
  
  times:
    移動する回数を指定します。
  
  islocal:
    [True] localPositionで移動します。
    [False] positionで移動します。
  
  returnInitPos:
    times=-1以外のとき有効になります。
    [True] 最後に元の位置に戻る。
    [False] 最後に元の位置に戻らない。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveHorizon(obj, 20, 0.5f, 0, 5, true, true);
}
```

### void StopMoveHorizon(GameObject obj)
MoveHorizon()で動いているGameObjectを止めます。
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveHorizon(obj, 20, 0.5f, 0, 5, true, true);
  Util.media.StopMoveHorizon(obj);
}
```

### void MoveVertical(GameObject obj, float moveValue, float moveTime, float delay, int times = -1, bool islocal = true, bool returnInitPos = false)
上下移動を繰り返します。
```  
  obj:
    移動したいGameObjectを指定します。
  
  moveValue:
    移動したい距離を指定します。
  
  moveTime:
    移動する時間(秒)を指定します。
    
  delay:
    開始するまでの時間(秒)を指定します。
  
  times:
    移動する回数を指定します。
  
  islocal:
    [True] localPositionで移動します。
    [False] positionで移動します。
  
  returnInitPos:
    times=-1以外のとき有効になります。
    [True] 最後に元の位置に戻る。
    [False] 最後に元の位置に戻らない。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveVertical(obj, 20, 0.5f, 0, 5, true, true);
}
```

### void StopMoveVertical(GameObject obj)
MoveVertical()で動いているGameObjectを止めます。
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveVertical(obj, 20, 0.5f, 0, 5, true, true);
  Util.media.StopMoveVertical(obj);
}
```

### void MoveRandom(GameObject obj, float moveValue, float moveTime, float delay, int times = -1, bool islocal = true, bool returnInitPos = false)
元いた場所を基準にランダム移動を繰り返します。
```  
  obj:
    移動したいGameObjectを指定します。
  
  moveValue:
    移動したい距離を指定します。
  
  moveTime:
    移動する時間(秒)を指定します。
    
  delay:
    開始するまでの時間(秒)を指定します。
  
  times:
    移動する回数を指定します。
  
  islocal:
    [True] localPositionで移動します。
    [False] positionで移動します。
  
  returnInitPos:
    times=-1以外のとき有効になります。
    [True] 最後に元の位置に戻る。
    [False] 最後に元の位置に戻らない。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveRandom(obj, 20, 0.5f, 0, 5, true, true);
}
```

### void StopMoveRandom(GameObject obj)
MoveRandom()で動いているGameObjectを止めます。
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveRandom(obj, 20, 0.5f, 0, 5, true, true);
  Util.media.StopMoveRandom(obj);
}
```

### void MoveShuffle(GameObject obj, float moveValue, float moveTime, float delay, int times = -1, bool islocal = true, bool returnInitPos = false)
元いた場所を基準にブルブルした震えを繰り返します。
```  
  obj:
    移動したいGameObjectを指定します。
  
  moveValue:
    移動したい距離を指定します。
  
  moveTime:
    移動する時間(秒)を指定します。
    
  delay:
    開始するまでの時間(秒)を指定します。
  
  times:
    移動する回数を指定します。
  
  islocal:
    [True] localPositionで移動します。
    [False] positionで移動します。
  
  returnInitPos:
    times=-1以外のとき有効になります。
    [True] 最後に元の位置に戻る。
    [False] 最後に元の位置に戻らない。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveShuffle(obj, 20, 0.5f, 0, 5, true, true);
}
```

### void StopMoveShuffle(GameObject obj)
MoveShuffle()で動いているGameObjectを止めます。
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveShuffle(obj, 20, 0.5f, 0, 5, true, true);
  Util.media.StopMoveShuffle(obj);
}
```

### void MoveRotate(GameObject obj, float moveAngle, float moveTime, float delay, int times = -1, bool returnInitPos = false)
左右回転を繰り返します。
```  
  obj:
    回転したいGameObjectを指定します。
  
  moveAngle:
    回転させたい角度を指定します。
  
  moveTime:
    回転する時間(秒)を指定します。
    
  delay:
    開始するまでの時間(秒)を指定します。
  
  times:
    移動する回数を指定します。
  
  returnInitPos:
    times=-1以外のとき有効になります。
    [True] 最後に元の位置に戻る。
    [False] 最後に元の位置に戻らない。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveRotate(obj, 20, 0.5f, 0, 5, true);
}
```

### void StopMoveRotate(GameObject obj)
MoveRotate()で動いているGameObjectを止めます。
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveRotate(obj, 20, 0.5f, 0, 5, true);
  Util.media.StopMoveRotate(obj);
}
```

### void MoveScale(GameObject obj, float scaleValue, float moveTime, float delay, int times = -1, bool returnInitPos = false)
元の大きさを基準に大きくなったり小さくなったりを繰り返します。
```  
  obj:
    移動したいGameObjectを指定します。
  
  scaleValue:
    伸縮させる大きさを指定します。
  
  moveTime:
    移動する時間(秒)を指定します。
    
  delay:
    開始するまでの時間(秒)を指定します。
  
  times:
    移動する回数を指定します。
  
  returnInitPos:
    times=-1以外のとき有効になります。
    [True] 最後に元の位置に戻る。
    [False] 最後に元の位置に戻らない。
```
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveScale(obj, 20, 0.5f, 0, 5, true);
}
```

### void StopMoveScale(GameObject obj)
MoveScale()で動いているGameObjectを止めます。
```
// Example
using KirinUtil;

public GameObject obj;

private void Start(){
  Util.media.MoveScale(obj, 20, 0.5f, 0, 5, true);
  Util.media.StopMoveScale(obj);
}
```