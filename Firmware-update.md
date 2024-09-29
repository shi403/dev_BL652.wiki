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
![image](https://github.com/user-attachments/assets/c90c14c1-e2c3-400a-8ae8-b7d5d60b1713)

* License code 確認コマンド
```
ati 49406

10    49406    XXXXXX
00
```
![image](https://github.com/user-attachments/assets/64436ce1-d73a-4683-813b-11f2fa2029d2)

## Firmware upgrade
* ファームウェアバージョン確認  
![image](https://github.com/user-attachments/assets/6195de3b-ee4c-4a1f-8a76-96e17d8a5d16)

(作成中・・・)


