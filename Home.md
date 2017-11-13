Welcome to the Cyborg-Poid wiki!  
サイボーグぽいど　　
======================
### つけるとサイボーグぽくなれるゴーグルです。  
気弱なあなたもつければサイボーグ、鋼鉄の心臓を得れます。  
インスタ映え間違い無し、みなさんかまってくれます。  
やぁ、飲み屋で受けます!!（笑）  

[写真](https://www.instagram.com/p/Bba8wD3AgT-/?taken-by=naranavi7 "サイボーグぽい写真")

### Cyborg-Poidを装着して飲みに行こう！！###

Wio Node(ESP8266)とシリアルLED、リチウムイオン電池で構成されています。  
WiFiを通じてスマホからLEDの色をコントロールすることができます。

[写真](https://www.instagram.com/p/Bba-Nmcg7Xu/?taken-by=naranavi7)

スマホ側のアプリはNishimura氏の「GP Propo WiFi」を使用させていただきました。  
iOS、Androidに対応  
[GP Propo WiFi：iOS](https://itunes.apple.com/us/app/gp-propo-wifi/id1189759473?mt=8)  
[GP Propo WiFi：android](https://play.google.com/store/apps/details?id=net.lipoyang.gppropowifi&hl=ja)  

### 回路    
部品：WioNode、リチウムイオン電池、GROVEコネクタ、シリアルLED2個
はんだ付けは基本９箇所  
[結線図](https://www.instagram.com/p/Bbbs9RqgQw6/?taken-by=naranavi7)  
シリアルLED(WS2812B)に+3.3VとGND、(IO4)信号。


### 操作方法　
事前にスマホアプリ GP Propo WiFiをインストールしておいてください。  

電源スイッチはありません、電源OFFの代わりにディープスリープモードを使っています。  
起動、[RESET]スイッチを押してから[Function]スイッチを押すと青色点灯で起動します。  
スマホのアプリを起動してgpduinoCG-xxxxxxを探してJOINします。  

スマホアプリGP Propo WiFiを起動します。  
レバーの上下が色で左右が左右の明るさのバランスになります。  
指を離した時点の情報が保持されます。  

上下レバーの最大と最小は特殊表示となります。  
・最大値は自動で色が変わるレインボー表示。  
・最小値はエマージェンシーブ赤色点滅になります。  

[RESET]スイッチか[Function]スイッチを押すとディープスリープモードに入ります。  



### 問題点  
いろいろ工夫はしているが掛けるとほとんど前が見えなくなる。　　
[写真](https://www.instagram.com/p/BbbCUmfAWAl/?taken-by=naranavi7)


### 今後  
・女子向けに占いモードの追加  
・皮膚抵抗変化などで感情の表出  
・明滅によるリラクゼーション機能の追加  

### END 


