# 概要
UDPの送信ができます。

# 使い方
### 導入方法
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`のUDPSendManagerボタンを押すとUtilのあるGameObjectにudpManagerが追加されそこにUDPSendManagerが追加されます。
3. 送信コードを書きます。※このクラスをコードで使うときは`using KirinUtil;`を書いてください。

```
// Example
using KirinUtil;

public UDPSendManager uDPSenderManager;

void Start () {
  uDPSenderManager.Init("127.0.0.1", 7001);
}
	
void Update () {
  uDPSenderManager.UDPSend("test");
}
```