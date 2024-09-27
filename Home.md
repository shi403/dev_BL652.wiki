Welcome to the dev_BL652 wiki!

# はじめに
本プロジェクトは、BL652を遊んでみての作業記録です  

# 

## UwTerminalX の Config設定
* FT234X と接続する場合は、Handshaking を `Xon/Xoff` を選択する  
![image](https://github.com/user-attachments/assets/c2790711-dc1c-4b8a-95f2-75d1fa955e22)

## DHT20の概仕様
インターフェイスはI2C。アドレスは０ｘ３８。  
電源を入れてからデータを読み出すまで100mseのウエイトが必要。  
コマンド０ｘ７１を送ってデバイスの状態を判断する様なのですが、この部分が良く分かりません。  
原文は：  
If the status word and 0x18 are not equal to 0x18, initialize the 0x1B, 0x1C, 0x1E registers,  
訳ｰ>ステイタスワードと0x18が0x18でなければ、0x1B, 0x1C, 0x1E registersを初期化する？。  
初期化の内容は仕様書に書かれていません。詳細はオフィスサイトを参照との事  
上記のコマンド送信後、約80msec待ってデータを読み込む。  
温湿度データは全部で７バイト。  
１バイト目：ステータス・レジスタ　　　：７ビット（最上位）が０なら測定完了。  
２、３と４バイト目の上位４ビット　　　：湿度データ  
４バイトの下位４ビットと５，６バイト目：温度データ  
７バイト目　　　　　　　　　　　　　　：CRC check用データ。  
データの換算  
湿度　％　＝　湿度データ／２＾２０　＊　１００  
温度　’C 　＝　温度データ／２＾２０　＊　２００　ー　５０  

# 参考ページ
[BL652(smartBasic)・・・YTSのホームページ](http://www.yts.rdy.jp/pic/BL652/BL652.html)  
[BL652(SDK)](http://www.yts.rdy.jp/pic/BL652_SDK/BL652_SDK.html)  
[DHT20（温湿度測定器）を使う(for Arduino)](https://hatakekara.com/dht20-arduino/)