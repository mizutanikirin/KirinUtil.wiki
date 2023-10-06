# 概要
UIのImageをドラッグアンドドロップできるようにした機能です。指定GameObjectに吸着させたりもできます。

# 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Hierarchy > KirinUtil > Inspector > Add Component > UIDragManager` でManagerの追加をします。
3. このクラスを使うときは`using KirinUtil;`を書いてください。

※こちらはデモシーン`Assets/KirinUtil/Demo/10_DragAndDrop/DragAndDropDemo.unity`を用意しています。そちらもあわせて御覧ください。

# プロパティ一覧
### Camera uiCamera
対象のCanvasを映しているCameraを指定します。

### Canvas uiCanvas
対象のCanvasを指定します。

### Rect dragRect
ドラッグ可能エリアを指定します。

### float nearDistanceThreshold
吸着対象物(adsorptionObjs)が指定距離[pixel]以内にあると吸着します。

### bool awakeEnable
Start()時にDragが有効になります。

### List&lt;UIDrag&gt; uiDrags
ドラッグしたいGameObjectを指定します。GameObjectはUIDragがアタッチされている必要があります。

### List&lt;GameObject&gt; adsorptionObjs
吸着させたいGameObjectを指定します。

### DragedEvent(GameObject)
uiDragsに登録されたGameObjectがドラッグアンドドロップされたときに実行されます。ここにEvent関数を指定します。
```
  第1引数:
    ドラッグアンドドロップされたGameObject
```

### FitEvent(GameObject, GameObject)
uiDragsに登録されたGameObjectがドラッグアンドドロップされ、吸着されたら実行されます。ここにEvent関数を指定します。
```
  第1引数:
    ドラッグアンドドロップされたGameObject
  第2引数:
    吸着されたGameObject
```

### ClickEvent(GameObject)
uiDragsに登録されたGameObjectがクリックされたときに実行されます。ここにEvent関数を指定します。
```
  第1引数:
    クリックされたGameObject
```


# 関数一覧
### void StartDrag()
uiDragsに登録されたGameObjectをまとめてドラッグ可能にします。  
※はじめにSetDrag()もしくはAddDragObj()をしないとドラッグできません。

### void AddDrag(GameObject dragObj)
uiDragsに登録されていないGameObjectをドラッグ可能にします。  
※はじめにSetDrag()もしくはAddDragObj()をしないとドラッグできません。
```
  dragObj:
    ドラッグ可能にしたいGameObjectを指定します。(UIDragはアタッチされてなくても構いません。)
```

### void RemoveDrag(GameObject dragObj, bool destroySelf = false)
指定したドラッグ可能GameObjectのドラッグ機能を削除します。destroySelf=Trueの場合は、そのGameObject自体を削除します。  
※削除するとuiDragsからも削除されます。
```
  dragObj:
    ドラッグ可能GameObjectを指定します。
  destroySelf:
    Trueの場合、ドラッグ可能GameObject自体を削除します。Falseの場合はUIDragのみ削除されます。
```

### void AddAdsorption(GameObject addObj)
吸着させたいGameObjectを追加します。 
```
  addObj:
    吸着させたいGameObjectを指定します。
```

### void RemoveAdsorption(GameObject removeObj, bool destroySelf = false)
吸着GameObjectを削除します。 
```
  removeObj:
    吸着GameObjectを指定します。
  destroySelf:
    adsorptionObjsから削除されます。Trueの場合、ドラッグ可能GameObject自体も削除します。
```