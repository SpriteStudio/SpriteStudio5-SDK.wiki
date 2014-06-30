OPTPiX SpriteStudio 5 SDK
=================

概要
-----------------
本SDKは、[OPTPiX SpriteStudio 5](http://www.webtech.co.jp/spritestudio/)で製作されたデータをユーザーの皆様の再生環境に応じて柔軟にご利用いただくためのライブラリ、およびツール群で構成されます。

- ローダー：SpriteStudio 5 形式のファイル(sspj、ssae、ssce）の読み込みモジュール
- アニメータ：座標変換、補間計算などを行うアニメーションモジュール
- ドローワー：OpenGL を利用した描画モジュール
 - ※[DirectX 版は現在対応中です](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues/2)

上記モジュールを利用した下記のツールも同梱しています。

- ビューアー：Windows/Mac 用ビューアーサンプル
- コンバータ：SpriteStudio 5 形式のファイルから独自のファイル形式へ変換します。

以上で構成されています。

詳しくはページ右側の目次からご覧いただけます。

Pull Request について
-----------------
Pull Request は大歓迎です！  
リクエスト送信前にIssue化しておく必要はありません。  
変更内容はコミット時のコメントに記入していただければ十分です。

使用しているオープンソースライブラリについて
----------------
このサンプル、SDKでは以下のライブラリを使用しています。
各ライブラリのライセンス等につきましては、下記ページよりご確認ください。

ローダー部分
- TinyXML2
http://www.grinninglizard.com/tinyxml/
- Babel
http://tricklib.com/cxx/ex/babel/

レンダラー
- OpenGL 
http://www.opengl.org/
- glew ( WIndows )
http://glew.sourceforge.net/

サンプルのGUI部分
- glfw3 
http://www.glfw.org/
- anttweakbar
http://anttweakbar.sourceforge.net/doc/tools:anttweakbar:download

ビルド方法について
-----------------
本ソースのビルドには以下のライブラリが必要です。
実行時にも下記DLLが必要な場合がありますので、実行形式と同じフォルダに配置して下さい。
viewer_sampleでは本体ソースコードのcmake実行よりも先に下記OpenGL系ライブラリの導入が必要となります。

下記、ライブラリを導入後、SDKを展開してできたフォルダ内にある**Buildフォルダで**cmakeの実行を行うと各プラットフォーム毎にビルドが行えるソリューションファイル等が作成されます。

ただしOPTPiX SpriteStudioのsspj、ssce、ssaeの各XMLファイルの読み込みについては、下記のOpenGL系ライブラリの導入は必要なく、cmakeの実行でビルドが可能です。


Windows/MacOSX共通
---
CMake - http://www.cmake.org/　

2.8.11でビルドを確認済み

Windows
---
- glew  
http://glew.sourceforge.net/

1.10.0でのビルドと動作を確認しています。
Windowsの場合のみ導入が必要です。
下記にビルド済みバイナリもあります。
  
- glfw3	
http://www.glfw.org/

3.0.1での動作を確認しています。
Windows版ではビルド済みバイナリがあります。
	
- anttweakbar
http://anttweakbar.sourceforge.net/doc/tools:anttweakbar:download

1.16で動作を確認しています。
Windows版ではビルド済みのバイナリがあります。


MacOSX
---
- glfw3	
http://www.glfw.org/

http://www.glfw.org/download.html

downloadページでSource archiveからソースをダウンロードして下さい。
cmake用のCmakeListがありますので、cmakeを実行してxcodeもしくは
gcc用のmakeファイルを作成してください。
その後、xcodeであれば、ALLBUILD、Installのプロジェクトを実行してください。

gccの場合は、make installを実行ください。
MacOS Lion以降では、makeを実行するためには、
”Command Line Tools for Xcode”を導入する必要があります。

導入は、XCodeの[Preference] - [Downloads] - [Components] から導入可能です。

Installが実行されると、/usr/local/lib /usr/local/includeへコピーがおこなわれます。

- anttweakbar

Macでは、Brewを使うのが手っ取り早いです。
	下記リポジトリに導入方法がありますのでご参照ください。

https://github.com/davidcox/AntTweakBar

Mac標準ではwgetができないため、これも先にbrewで導入下さい。


ビルド確認環境
------------

- Windows7 Visual Studio 2008 2010 (express)
- MacOSX 10.8.4 XCode Version 4.6.3 (4H1503)

不具合/要望のご報告
-----------------
1. [こちら](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?state=open)で既に同じ内容のIssueが無いかご確認ください。  
 その際にページ左の Labels で対象を絞り込めます。  
 各ラベルの意味は以下の通りです。  
 #### 内容
 - [bug] 不具合
 - [improvement] 改善要望
 - [enhancement] 機能追加要望
 - [critical] 致命的なもの

 #### 対象
 - [Cocos2d-x] SS5Player for Cocos2d-x 関連
 - [Converter] Ss5Converter 関連
 - [Viewer] ビューアー関連
 - [Library] その他、ローダー、アニメーター、ドローワーなどSDKのモジュール全般

1. あった場合、何か追加情報がある場合はコメントに書いてください。

1. ない場合、[New Issue]ボタンを押して新規作成して下さい。
 - ページ右の [Add Labels] で該当するラベルを選択して下さい。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。
