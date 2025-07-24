PlantUML の操作方法など

# WSLのPlantUmlのプレビューの仕方
 
chihaya edited this page on May 5 · [1 revision](https://github.com/KatLab-MiyazakiUniv/etrobocon2025/wiki/WSL%E3%81%AEPlantUml%E3%81%AE%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E4%BB%95%E6%96%B9/_history)
sudo apt install graphviz -y #graphviz
sudo apt install openjdk-18-jre-headless -y # JAVA

上のコマンドをターミナルで打つ
VSCode拡張機能PlantUMLを導入
VSCodeを開きなおす
.puファイルを開いてalt+Dでプレビュー

# PlantUML のファイルエクスポート

SVG, PNG 画像に出力したい場合は、以下の手順を踏む。

1. Ctrl (Cmd) + P でコマンドパレットを開く
2. PlantUML: Export Current Diagram を入力 (選択) する
3. png, svg, eps, pdf, vdx, xmi, scxml, html から出力形式を選択する