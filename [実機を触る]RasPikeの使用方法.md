## はじめに
RasPikeは、LEGOが提供するSpikeにRasberry Piを搭載したロボットです。
タイヤのモータや各種センサーと接続しているSpikeを、Rasberry Piにつないで操作します。

## RasPikeの起動
1. バッテリーから伸びているコードをRasberry Piに接続し、Rasberry Piを起動する
1. (連動して勝手に)Spikeが起動する
1. Spike前方のディスプレイに黄色の模様が表示される
<img src ="https://github.com/KatLab-MiyazakiUniv/etrobocon2025/wiki/images/spike_on.jpg" alt="黄色の模様" width="390" height="300">

## etroboプロジェクトの起動
1. 真ん中のボタンを長押しすると、3×3の黄色いブロックが表示される
2. 真ん中のボタンを短押しする  
このとき、上記の黄色の模様が表示される
3. ```make start```を実行する
4. 画面に"**ET**"の文字が表示され、走行体が動き出す

黄色いブロック  
Spike が停止している時は、この表示になる  
<img src ="https://github.com/KatLab-MiyazakiUniv/etrobocon2025/wiki/images/spike_off.jpg" alt="黄色ブロック" width="390" height="300">

## RasPikeへのSSH接続
Rasberry Piを操作する場合、毎度キーボードやマウスを接続するのは面倒なので、SSH接続を行い操作します。
操作するためには、ロボコン部屋のWi-Fiに接続、もしくはラズパイのBluetooth PANに参加し、以下のコマンドを実行します。

```bash
$ ssh et-katlab@katlab
```
もしくは、
```bash
$ ssh et-katlab@<ラズパイのipアドレス>
```

もしくは、VS Codeの拡張機能 Remote SSH でもOKです。

## SSH以外でのラズパイ操作
SSHでなくても、ラズパイのIPアドレスが分かっている場合は、ほかPCから遠隔でGUI操作することも可能です。
"VNC Viewer"というGUIアプリケーションを使って操作できます。
研究室PCには既にインストールされているので、試してみてください。

## etrobocon2025の更新
SSH接続した際は、`~/work/RasPike-ART/sdk/workspace/`にいるはずです。

その場合は、
```bash
$ cd etrobocon2025
```

いない場合は、
```bash
$ cd ~/work/RasPike-ART/sdk/workspace/etrobocon2025
```

を実行してください。

その後、

`$ git branch`で現在のブランチを確認し、

`$ git status`で、gitに反映されていない変更がないことを確認します。

次に、以下のコマンドを実行し、自分が担当するタスクの番号(X)に対応するブランチを作成し移動します。

```bash
$ git switch -c work-X
```

既にブランチを作っている場合は、
```bash
$ git switch work-X
```
で移動できます。

そして、以下のコマンドで、GitHubに挙げた自身の実装をRasberry Pi上に取り込みます。

```bash
$ git pull origin work-X
```
もちろん、scpコマンドで直接送信してもよいです。

## etrobocon2025の実行
※実装次第、または、前回の停止状況次第では、走行体が走り出すので注意してください。
### etrobocon2025上で実行する場合
```bash
$ make build
```
ビルドが正常に完了したことを確認したら、**etroboプロジェクトの起動**を参考にして、走行体を動かしてください。
### 直接運営側のコマンドを実行する場合

以下のコマンドで、`~/work/RasPike-ART/sdk/workspace/`に戻ります。

```bash
$ cd ../
```

そして、以下のコマンドでetrobocon2025をビルドし、

```bash
$ make img=etrobocon2025
```

以下のコマンドでビルドしたプロジェクトを実行します。

```bash
$ make start
```

## etrobocon2025の停止
`Ctrl+C`で停止してください。  
その後、Spikeの中央のボタンを長押しすると、Spikeは停止します。  
`ps`コマンドでタスクが終了していることも一応確認しておきましょう。  

**`Ctrl+C`でプログラムを停止しても、 Spikeを停止しないと走行体は止まらないので注意。**

## RasPikeの使用終了時にやること
gitのステージング候補になるような変更をしている場合は、必要ならコミットをするか、そうでないならdiscardしてください。
そして、mainブランチに戻るようにしてください。
次に操作する人がブランチ移動できなくて困ります。

問題なさそうでしたら、Rasberry Piをシャットダウンします。
この時はまだラズパイとSpikeは繋げておいてください。モーターなどのポートidがおかしくなる可能性があります。
Spikeが停止していることを確認したら、以下のコマンドを実行してRasberry Piをシャットダウンしてください。

`$ sudo shutdown now`

ラズパイが無事シャットダウン出来たら、ラズパイとSpikeを切り離してよいです。
その後、Spikeとバッテリーの充電ケーブルを刺しておいてください。

Spikeに充電ケーブルを刺すと勝手に起動するので、中央ボタンを長押しし停止させてください。なお、3×3の模様は消えない仕様なのでそのままで良いです。

お疲れさまでした！
