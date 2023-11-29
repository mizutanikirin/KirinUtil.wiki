# 概要
xmlなどで設定したTextの色、アウトラインなどを、指定したTextMeshProに簡単に適用するClassです。

# 使い方
デモシーン`Assets/KirinUtil/Demo/19_SetTMP/SetTMPDemo.unity`を用意しています。そちらを見てください。  
※SetTMPは他のClassのようにUtilをAdd Componentしなくても使えます。

# 関数一覧
### Xml2TMPData(XmlNodeList nodeList)
xmlをTMPData型に変換します。
```  
  nodeList:
    XmlNodeListを指定します。
```

TMPData型は以下のようになっています。
```
[Serializable]
public class TMPData
{
    public string message;

    public Vector3 textPos;
    public float width;
    public MinMax fontSize;
    public Color fontColor;

    public bool outlineEnable;
    public Color outlineColor;
    public float outlineThikness;
    
    public Align align;
}

public enum Align
{
    Left, Center, Right
}
```

xmlは以下の形式になっている必要があります。
```
<text x="0" y="0" align="Center" width="300" sizeMin="20" sizeMax="50" color="#ff0000" outline="True" outlineColor="#ffffff" outlineThickness="0.5">ABCD 0123</text>
```
    

### Custum(TextMeshProUGUI targetText, TMPData textData)
targetTextにtextData設定を適用します。
```  
  targetText:
    設定を適用したいTextMeshProUGUIを指定します。

  textData:
    TMPData型の設定を指定します。
```