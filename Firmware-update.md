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
![image](https://github.com/user-attachments/assets/9d344bd2-fc7d-495e-a8ba-5f82e1009f0b)


(作成中・・・)
* BL65xUartFwUpgrade.exe 実行
BL652_SD_APP_magic.uwf 選択  

<img src="https://github.com/user-attachments/assets/96dac520-36cc-44b1-ac1c-328ae10ff053" width=400><br>
<img src="https://github.com/user-attachments/assets/8e1f899c-da84-40c3-b75c-a7e5cf1b9418" width=400><br>  
<img src="https://github.com/user-attachments/assets/907c0cc8-c57d-475c-9830-586771639da5" width=250>
 → <img src="https://github.com/user-attachments/assets/c060de2f-0d0d-471e-bef6-aea44e951c72" width=250>
 → <img src="https://github.com/user-attachments/assets/7450c051-7bcd-41a2-b3a0-a1c3c5b9620b" width=250>

![image](https://github.com/user-attachments/assets/d7d22531-9a1b-4568-9f90-693462dc6592)  

