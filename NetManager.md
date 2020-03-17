# 概要
単純化したOSCの送信/受信やローカルIPアドレス取得などネットワーク系のManagerです。
![netManager](https://user-images.githubusercontent.com/4795806/76820144-98969f80-684d-11ea-8afb-5dff8b6cbf8d.png)

# 使い方
### 導入方法
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Basic`のNetManagerボタンを押すとUtilのあるGameObjectにNetManagerが追加されます。
3. このクラスをコードで使うときは`using KirinUtil;`を書いてください。

### 送信方法
OSCStart()でOSC通信を始め、OSCSend()で送信をします。  
それぞれの関数の詳細は「関数一覧」を御覧ください。
```
using KirinUtil;

private void Start(){
  Util.net.OSCStart("127.0.0.1", 6000, 7000);
}

private void Update(){
  Util.net.OSCSend("/test", "12345");
}
```

### 受信方法
1. InspectorでreceiveOnにチェックを入れます。  
![netManager](https://user-images.githubusercontent.com/4795806/76820144-98969f80-684d-11ea-8afb-5dff8b6cbf8d.png)
2. 適当なスクリプトにOSCStart()を書きます。
3. InspectorのOscReceiveEventに関数を登録するために実行される関数を書きます。2、3をまとめると以下のようになります。
```
using KirinUtil;

private void Start(){
  Util.net.OSCStart("127.0.0.1", 6000, 7000);
}

public void OSCReceived(List<NetManager.OSCData> oscData) {
  for (int i = 0; i < oscData.Count; i++) {
    print("OSCReceived: " + oscData[i].Key + "  " + oscData[i].Address + "  " + oscData[i].Data);
    // 送信側で[/test ,s abc]と送った場合以下の表示になります。
    // OSCReceived: OscClient  /test  abc
  }
}
```
4. InspectorのOscReceiveEventに3の関数(OSCReceived())を登録します。


# 関数一覧
###  string GetLocalIPAddress()
実行しているマシンのローカルIPアドレスが取得します。
```
// Example
using KirinUtil;

private void Start(){
  Util.net.GetLocalIPAddress();
}
```

###  void OSCStart(string ipAddress, int inComingPort, int outGoingPort)
OSC通信を開始します。
```  
  ipAddress:
    IPアドレスを指定します。
  
  inComingPort:
    送信ポート番号を指定します。
  
  outGoingPort:
    受信ポート番号を指定します。
```

```
// Example
using KirinUtil;

private void Start(){
  Util.net.OSCStart("127.0.0.1", 6000, 7000);
}
```

###  void OSCStop()
OSC通信を停止(Close)します。

```
// Example
using KirinUtil;

private void Start(){
  Util.net.OSCStart("127.0.0.1", 6000, 7000);
  
  Util.net.OSCStop();
}
```

### void OSCSend(string address, string message)
OSCをstringで送信します。
```  
  address:
    アドレスを指定します。
  
  message:
    送信内容をstringで指定します。
```

```
// Example
using KirinUtil;

private void Start(){
  Util.net.OSCStart("127.0.0.1", 6000, 7000);
}

private void Update(){
  Util.net.OSCSend("/test", "12345");
}
```