# 概要
簡易的なAssetBundleの読み込みをします。 

# 使い方
1. [Kirinutil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. このクラスを使うときは`using KirinUtil;`を書いてください。
3. 新規GameObjectを作成し、`Inspector > Add Component > AssetBundleManager`をして追加します。

※こちらはデモシーン( `Assets/KirinUtil/Demo/11_AssetBundle/AssetBundleDemo.unity` )を用意しています。そちらもあわせて御覧ください。

# プロパティ一覧
### RootPath rootPath
AssetBundleファイルを置いているRootのパスを指定します。

### string assetDirPath
AssetBundleファイルを置いているRootからのパスを指定します。

# 関数一覧
### List&lt;Object&gt; LoadObjects(string assetName)
指定したAssetBundle名のAssetBundleをObjectとして読み込み、List&lt;Object&gt;を返します。

### List&lt;GameObject&gt; LoadGameObjects(string assetName, GameObject parentObj, bool initVisible = false)
指定したAssetBundle名のAssetBundleをGameObjectとして読み込み、List&lt;GameObject&gt;を返します。

```
  assetName:
    AssetBundle名を指定します。
  parentObj:
    読み込んだGameObjectを入れる親GameObjectを指定します。
  initVisible:
    読み込んだGameObjectを初期状態で表示か非表示するかを指定します。
```