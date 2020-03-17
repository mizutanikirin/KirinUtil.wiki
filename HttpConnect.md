# 概要
UnityWebRequestを使ったGet、Postと画像送信を簡単に実装できます。

# 使い方
### 導入方法
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. このクラスをコードで使うときは`using KirinUtil;`を書いてください。

# Get
Get関数はtokenありなしの2つ用意しています。以下Exampleを参考にしてください。
### static void Get(string url, Action<UnityWebRequest> onSuccess, Action<UnityWebRequest> onError = null)
Getを実行します。
```  
  url:
    URLを指定します。
  
  onSuccess:
    通信成功時に実行される関数を指定します。
  
  onError:
    通信失敗時に実行される関数を指定します。
```

```
// Example
using KirinUtil;

public string url;

private void Start(){
  HttpConnect.Get(url, HttpSuccess, HttpError);
}

private void HttpSuccess(UnityWebRequest request) {
  print(request.downloadHandler.text);
}

private void HttpError(UnityWebRequest request) {
  print(request.downloadHandler.text);
}
```

### static void Get(string url, string token, Action<UnityWebRequest> onSuccess, Action<UnityWebRequest> onError = null)
token付きのGetを実行します。
```  
  url:
    URLを指定します。
    
  token:
    tokenを指定します。
  
  onSuccess:
    通信成功時に実行される関数を指定します。
  
  onError:
    通信失敗時に実行される関数を指定します。
```

```
// Example
using KirinUtil;

public string url;
public string token;

private void Start(){
  HttpConnect.Get(url, "token HttpSuccess, HttpError);
}

private void HttpSuccess(UnityWebRequest request) {
  print(request.downloadHandler.text);
}

private void HttpError(UnityWebRequest request) {
  print(request.downloadHandler.text);
}
```
# Post
Post関数はtokenありなしの2つ用意しています。以下Exampleを参考にしてください。
### static void Post(string url, List<List<string>> fieldList, Action<UnityWebRequest> onSuccess, Action<UnityWebRequest> onError = null)
token付きのGetを実行します。
```  
  url:
    URLを指定します。
    
  fieldList:
    fieldをList<List<string>>形式で指定します。
  
  onSuccess:
    通信成功時に実行される関数を指定します。
  
  onError:
    通信失敗時に実行される関数を指定します。
```

```
// Example
using KirinUtil;

public string url;

private void Start(){
  List<List<string>> fieldList = new List<List<string>>();
  List<string> field1 = new List<string>();
  field1.Add("test");
  field1.Add("abc");
  fieldList.Add(field1);
  HttpConnect.Post(url, fieldList, HttpSuccess, HttpError);
}

private void HttpSuccess(UnityWebRequest request) {
  print(request.downloadHandler.text);
}

private void HttpError(UnityWebRequest request) {
  print(request.downloadHandler.text);
}
```

### static void Post(string url, string token, List<List<string>> fieldList, Action<UnityWebRequest> onSuccess, Action<UnityWebRequest> onError = null)
token付きのGetを実行します。
```  
  url:
    URLを指定します。
    
  token:
    tokenを指定します。
    
  fieldList:
    fieldをList<List<string>>形式で指定します。
  
  onSuccess:
    通信成功時に実行される関数を指定します。
  
  onError:
    通信失敗時に実行される関数を指定します。
```

```
// Example
using KirinUtil;

public string url;
public string token;

private void Start(){
  List<List<string>> fieldList = new List<List<string>>();
  List<string> field1 = new List<string>();
  field1.Add("test");
  field1.Add("abc");
  fieldList.Add(field1);
  HttpConnect.Post(url, token, fieldList, HttpSuccess, HttpError);
}

private void HttpSuccess(UnityWebRequest request) {
  print(request.downloadHandler.text);
}

private void HttpError(UnityWebRequest request) {
  print(request.downloadHandler.text);
}
```

# 画像送信
SendImage()を使うとサーバに画像を送信できます。  
サーバにあるupload.phpは以下のようになっているとします。  
このコードはUnity側から送られてきた画像をfilesディレクトリに保存します。
```
<?php
$uploads_dir = './files';

if ($_FILES["file"]["error"] == UPLOAD_ERR_OK) {
    $tmp_name = $_FILES["file"]["tmp_name"];
    $name = $_FILES["file"]["name"];
    move_uploaded_file($tmp_name, "$uploads_dir/$name");
}
?>
```

### static void SendImage(string url, Texture2D texture, string varName, string fileName, Action<UnityWebRequest> onSuccess, Action<UnityWebRequest> onError = null)
サーバに画像を送信します。
```  
  url:
    URLを指定します。
    
  texture:
    送りたいtextureを指定します。
    
  varName:
    phpで画像を受け取る変数名を指定します。
    ※この変数名とphp内の$_FILES[varName]は同一である必要があります。
    
  fileName:
    サーバに保存する画像のファイル名を指定します。拡張子はpng,jpg,jpeg,gifのみ対応しています。
  
  onSuccess:
    通信成功時に実行される関数を指定します。
  
  onError:
    通信失敗時に実行される関数を指定します。
```

```
// Example
using KirinUtil;

private void Start(){
  // 
  HttpConnect.SendImage("http://example.com/upload.php", texture, "file", "test.png", HttpSuccess, HttpError);
}

private void HttpSuccess(UnityWebRequest request) {
  print(request.downloadHandler.text);
}

private void HttpError(UnityWebRequest request) {
  print(request.downloadHandler.text);
}
```