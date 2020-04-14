# 概要
KRNFileにはファイルを扱うときに簡略化できる関数を用意しています。

# 使い方
[KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
このクラスを使うときは`using KirinUtil;`を書いてください。  

例:OpenTextFile(string filePath)を使う場合
```
private void Start(){
  string data = Util.file.OpenTextFile("path");
}
```

# 関数一覧
### string OpenTextFile(string filePath)
text形式のファイルを開き中の内容をstringで返します。

### void WriteTextFile(string _filePath, string _contents, bool addWrite, string encode = "UTF-8")
text形式で保存できます。
```  
  _filePath:
    書き込むファイルのパスを指定します。

  _contents:
    ファイルに書き込む内容を指定します。

  addWrite:
    [True] 追記して保存します。  
    [False] 上書き保存します。

  encode:
    エンコード形式を指定してください。指定しなかった場合はUTF-8になります。
```

### void AllDelFile(string dirPath)
指定したフォルダ内のファイルをすべて消します。
※指定したフォルダ自身は残ります。

### List<string> GetAllFilePath(string dirPath)
指定したフォルダ内のファイルパスをListで返します。

### string GetNowFileName(string extention)
現在の年月日時分秒ミリ秒のファイル名を返します。
```
// Example
string fileName = Util.file.GetNowFileName("csv");  // 20200302162354.csv
```

### string GetNowFileName(string format, string extention)
指定したフォーマットで現在の時刻のファイル名を返します。
```
// Example
string fileName = Util.file.GetNowFileName("yyyy_MM_dd", "csv");  // 2020_03_02.csv
```

### string GetSpecialFolderPath(SpecialFolder folder)
特殊なフォルダのパスを返します。
```  
  folder:
    指定できるフォルダ (MyDocuments, Desktop, ProgramFiles, Startup, System)
```
```
// Example
string fileName = Util.file.GetSpecialFolderPath(SpecialFolder.Desktop);  // C:\Users\[UserName]\Desktop
```

### void SaveXml(string xmlContents, string[] tagName, string[] value, string filePath)
xmlをタグごとに更新して値を保存します。

<b>[想定利用シーン]</b>  
設定xmlをアプリ起動時に読み取り、アプリ内であるタグの内容を変更します。そのあとそのタグだけ変更したいというときにこの関数を使います。
```
// Example
string filePath = Application.dataPath + "/../../test.xml";

// xmlを読み込む
string xmlContents = Util.file.OpenTextFile(filePath);
// 読み込んだxmlは以下になっている
//<?xml version="1.0" encoding="UTF-8"?>
//<setting>
//   <id>000</id>
//   <place>Tokyo</place>
//   <point>0</point>
//</setting>

// 変更したいタグと値を指定する
string[] tagName = new string[2] {"id", "place"};
string[] valueList = new string[2] {"001", "Kyoto"};

// 上記で指定したタグのみを更新してxmlを保存する
Util.file.SaveXml(xmlContents, tagName, valueList, filePath);

// 以下の内容でtest.xmlに保存されます。
//<?xml version="1.0" encoding="UTF-8"?>
//<setting>
//   <id>001</id>
//   <place>Kyoto</place>
//   <point>0</point>
//</setting>
```

### int CountChar(string s, char c)
文字列の中に指定した文字が何個あるかカウントしintで返します。