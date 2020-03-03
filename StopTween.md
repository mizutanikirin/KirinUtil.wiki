### 概要
StopTweenをつけたGameObjectがOnDisable()、OnDestroy()したときにiTweenを止めます。

### 使い方
iTweenを動作させるGameObjectに`Inspector > Add Component > StopTween`をして`StopTween`を追加します。  
そうするとそのGameObjectがOnDisable()、OnDestroy()したときにGameObjectにAddComponentされているiTweenをStop()します。