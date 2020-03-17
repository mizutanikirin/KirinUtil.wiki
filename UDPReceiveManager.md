# 概要
UDPの受信ができます。  
![udpReceiveManager](https://user-images.githubusercontent.com/4795806/76827821-04373780-6863-11ea-82b4-86eefc8ba397.png)

# 使い方
### 導入方法
1. [KirinUtil](https://github.com/mizutanikirin/KirinUtil)が導入されていない場合導入作業をしてください。
2. `Inspector > Util > Option`のUDPReceiveManagerボタンを押すとUtilのあるGameObjectにudpManager(GameObject)が追加されそこにUDPReceiveManagerが追加されます。
3. Inspectorのportでポート番号を指定します。
4. InspectorのUDPReceivedEvent(string)に受信したときに実行したい関数を指定します。