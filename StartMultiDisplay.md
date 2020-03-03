### 概要
アプリが複数ディスプレイで表示できるようにします。  
※Windowsでしか動作確認していません。  

### 使い方
以下ディスプレイ2つにアプリを表示したい場合の例です。  

1. 適当なGameObjectを作成し、`Inspector > Add Component > StartMultiDisplay`をして`StartMultiDisplay`を追加します。
2. そのGameObjectを選択し、Inspectorで`maxDisplayCount`を2にします。  
![StartMultiDisplay](https://user-images.githubusercontent.com/4795806/75746272-2312d580-5d5d-11ea-90ea-d9c8597736c6.png)
3. カメラを2つ作成し1つは`Inspector > Target Display > Display1`にしもう一つを`Inspector > Target Display > Display2`に設定します。
4. Buildしてできたアプリを起動すると2つのディスプレイに表示されるはずです。