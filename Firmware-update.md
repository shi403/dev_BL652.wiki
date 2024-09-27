[[_TOC_]]

# BL652ブレークアウトボード(AE-BL652-BO) のFirmware update

## 用意したもの
* BL652 ブレークアウトボード AE-BL652-BO (秋月電子通商)  
* HT232HX(1ch)高速USBシリアル変換モジュールキット(ストロベリーリナックス)  
<img src="https://github.com/user-attachments/assets/4de8e16b-1efd-49f8-9a55-39abdc543d17" height=300>
<img src="https://github.com/user-attachments/assets/a89f76ad-a208-4664-ae50-2748a5eb9c52" height=300> 

* Windows PC
* UwTerminalX  
* BL652 firmwre upgrade データ  

## 事前準備
### 接続
* AE-BL652-BO シリアル変化モジュールを接続する

|AE-BL652-BO|シリアル|
|:---|:---|
|+5V|VBUS|
|TXD|RXD|
|RXD|TXD|
|CTS|RTS|
|RTS|CTS|

* Windows PCとシリアル変換モジュールをUSBで接続する

## 接続確認・License code確認

* UwTerminalX を起動、シリアル接続設定  
* 接続確認コマンド
```
at

00
```
* License code 確認コマンド
```
ati 49406

10    49406    XXXXXX
00
```
## Firmware upgrade
(作成中・・・)


