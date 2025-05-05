# ClangFormatとは
[ClangFormat](https://clang.llvm.org/docs/ClangFormat.html) (クラン・フォーマット) とは、C/C++/C#/Java/JavaScriptなどのソースコードを整形 (フォーマット) するツールです。

「.clang-format」というファイルに、詳細な書式設定を記述し、この書式設定に従ってソースコードをフォーマットします。

# 設定方法
## VSCodeの場合
まず，C++のプラグインをインストールします．

https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools

上記のURLを開き，`インストール`をクリックするとVSCodeのインストール画面に移ります．

<img width="600" alt="スクリーンショット1 2021-05-18" src="https://user-images.githubusercontent.com/56989154/118589134-bf968b80-b7da-11eb-910b-e2895b30cbff.PNG">

下図の青いボタンの`インストール`をクリックすると，プラグインがインストールされます．

<img width="600" alt="スクリーンショット2 2021-05-18" src="https://user-images.githubusercontent.com/56989154/118591754-b0fea300-b7df-11eb-88a5-ce3387c2da05.PNG">

プラグインをインストールできたら，clang-format設定を行います．  
VSCodeのショートカットキー<kbd>ctrl</kbd> + <kbd>,</kbd>（Macの場合<kbd>command</kbd> + <kbd>,</kbd>）で設定画面を開き，右上にあるアイコンをクリックします．

<img width="600" alt="スクリーンショット2 2021-05-18" src="https://user-images.githubusercontent.com/56989154/118597307-7d277b80-b7e7-11eb-94e0-10040c87e9cb.PNG">

 `settings.json`が開かれるので，以下を追記してください．

```json
// ワークスペース内の.clang-formatファイルを探してそのスタイルを適用する．存在しない場合，C_Cpp.clang_format_fallbackStyleの設定が適用される．
"C_Cpp.clang_format_style": "file",
// 保存時に自動整形
"editor.formatOnSave": true,
// エディタで区切りを入力後に自動でフォーマットをするかどうか
"editor.formatOnType": true
```

これで保存時に自動整形してくれるはずです．（<kbd>Ctrl</kbd> + <kbd>s</kbd> または <kbd>Command</kbd> + <kbd>s</kbd>で保存）

整形しない場合は，VSCodeを再起動してください．

この設定は，プロジェクト内の.clang-formatファイルにしたがって整形します．

## Vimの場合
まず，clang-formatをインストールします．

Ubuntuの場合は以下を実行．
```
$ sudo apt install clang-format
```
macOSの場合は以下を実行．
```
$ brew install clang-format
```

次に，vimプラグインをインストールします．  
自分の使っているプラグインマネージャーに合わせて，`kana/vim-operator-use`と`rhysd/vim-clang-format`をインストールしてください．ここでは，プラグインマネージャーにVundleを用いた説明をします．

参考：[Vimにプラグインをインストールする入れ方【Vundleで管理・使い方】](https://howpon.com/20480)

まず，以下のコマンドでvimの設定ファイルを開きます．
```
$ vim ~/.vimrc
```
設定ファイルを開いたら，以下を追記してください．  
```
Plugin 'kana/vim-operator-use'
Plugin 'rhysd/vim-clang-format'
```
追記したら，ノーマルモードで`:PluginInstall`を入力します．これでプラグインのインストールが完了です．

最後に，同じく設定ファイルに，以下のような自動フォーマットの設定を追記します．
```
autocmd FileType cpp ClangFormatAutoEnable
```

これで，`:w`で保存したときに自動整形してくれるはずです．

---
# 参考資料
[C/C++ for Visual Studio Code (Preview)](https://code.visualstudio.com/docs/languages/cpp)

[vscodeのC++用コード整形設定(clang-formatの設定)](https://fastapple.hatenablog.com/entry/vscode/clang-format)

[VisualStudioCodeに自動整形機能があった](https://qiita.com/maron8676/items/017cd830ab0c5fb8bcac)

[C言語のソースコードをvimで自動整形する](https://blog.lorentzca.me/auto-formatting-clang-with-vim/)
