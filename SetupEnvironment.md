翻訳環境の構築について

先に https://github.com/yamahigashi/unofficial-fabricengine-documents-ja/issues/1 をご一読ください。

## ソースの取得

* 当レポジトリを Fork （ページ右上ىのボタン）
* Forkしたレポジトリページに行き
* ローカルに Clone しソースを取得（SourceTree 便利です）

[このへん](http://lab.planetleaf.com/git/fork-repository-github-01-tracking.html)など参考に

***


## 翻訳
ローカルに落としたソース内
    ```Source/locale/ja/LC_MESSAGES/``` フォルダ以下に po ファイルがあります。
これをエディタで編集します。どのようなエディタを用いても問題ありません
* テキストエディタ
* [BetterPOEditor](https://github.com/mlocati/betterpoeditor/releases)
* [PoEdit](https://poedit.net/)


##### 注意点
いくつかの [Sphinx構文](http://docs.sphinx-users.jp/markup/inline.html) を含む分の訳出には注意が必要です。
```
例)
"default. See :ref:`canvas-programmer-guide-valuepersistance` for technical "
"技術的詳細は :ref:`canvas-programmer-guide-valuepersistance` を参照してく
```

このように ```:ref:`hoge```` 構文を半角スペースで分節させる必要があります。（:ref:以外にもいくつかバリエーションが有りますが同様です）


***


## レポジトリへの反映

1. まずはローカルレポジトリにコミット
1. つぎにフォークしたレポジトリに pushします（自分のGithub上に送られます）
1. 最後にこのレポジトリに pull request を送ります
    * ブラウザからフォークした自分のレポジトリページを開きます
    * 画面左上ブランチ選択ボックスの左 緑色のボタンから pull request を錬成できます
    * [このへん](http://lab.planetleaf.com/git/send-a-pull-request-from-the-repository-you-foke.html)など参考に

本流（このレポジトリ）に回収されるのを待ちます


***

## HTMLの書き出し

[公開ページ](http://yamahigashi.github.io/unofficial-fabricengine-documents-ja/)への反映は私が行います。それとは別にローカルで確認する場合の手順です。

* Sphinx 環境
* Fabric Engine環境

を構築した後

* 書き出し
 * ```shpinx-intl build``` コマンドで po をバイナリにビルド
 * ```make html``` コマンドでhtml に書き出しします

#### Sphinx

python 環境があれば管理者権限付きでコマンドプロンプトより```pip install sphinx``` でok。さらに graphviz([win](http://www.graphviz.org/Download_windows.php)|[他](http://www.graphviz.org/Download.php)) が ```PATH``` 通った場所に必要です。インストーラよりいれたら ```bin``` フォルダに PATH を通しましょう。

#### Fabric Engine

[ドキュメント](http://yamahigashi.github.io/unofficial-fabricengine-documents-ja/GettingStartedGuide/baseinstallation.html)を参考にインストール。更に素のままではドキュメント書き出しでエラーが出るので

* ```Fabricインストールフォルダ/Python/2.7/FabricEngine/Sphinx/Directive``` フォルダの
```
KLMethodListDirectiveImpl.py
KLExtensionTypeListDirectiveImpl.py
KLExtensionInterfaceListDirectiveImpl.py
KLExtensionFunctionListDirectiveImpl.py
KLExtensionConstantListDirectiveImpl.py
KLExtensionFileListDirectiveImpl.py
KLExtensionListDirectiveImpl.py
```
を
```diff
- ASTWrapper import KLManager
+ from FabricEngine.Sphinx.ASTWrapper import KLManager
```

* ```Fabricインストールフォルダ/Python/2.7/FabricEngine/Sphinx/ASTWrapper/KLManagerImpl.py``` を編集
```diff
  @staticmethod
  def getInstance():
+    if not KLmanager.__instance:
+        KLMnager.__instance = KLManager()
    return KLManager.__instance
```

#### 書き出し
 make.bat を使用しない場合は ```$sphinx-build -b html -d _build/doctrees _build/html``` コマンドが同等です。
初回書き出しには１０数分かかります

