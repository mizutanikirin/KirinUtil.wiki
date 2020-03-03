### 概要
PlayerPrefs2はPlayerPrefsを拡張したスクリプトです。

### 使い方
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. このクラスを使うときは`using KirinUtil;`を書いてください。

# 関数一覧
### bool GetBool(string key, bool defalutValue)
指定したキーのbool値を取得します。キーが設定されてなかった場合defalutValueが返ってきます。

```
// Example
bool flag = PlayerPrefs2.GetBool("flag", false);
```

### void SetBool(string key, bool value)
指定したキーのbool値を設定します。

```
// Example
PlayerPrefs2.SetBool("flag", true);
```