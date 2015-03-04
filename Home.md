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
- コンバータ：SpriteStudio 5 形式のファイルから汎用バイナリファイルssbpへ変換します。
- PlayStationMobile：PlayStationMobile SDK で使用しやすいxml形式に変換するコンバータです。

Sprite Studio 5で作成したアニメデータを再生するためのプレイヤーが同梱されています。

- SS5Player for cocos2d-x：cocos2d-xでアニメの再生を行うためのプレイヤーです。
- SS5Player for PlayStationMobile：PlayStationMobileSDKでのアニメを行うためのプレイヤーです。
- ssbpLib：C++環境でアニメを再生するための汎用ライブラリです。
- ssbpLib for HSP：HSPでアニメを再生するための拡張プラグインです。

プレイヤーを使用したサンプルプログラムが含まれています。

- cocos2d-xでのアニメ再生サンプルプログラム
- PlayStationMobile SDKでのアニメ再生サンプルプログラム
- DXライブラリ＋sspbLibを使用したアニメ再生サンプルプログラム
- HSP＋sspbLibを使用したアニメ再生サンプルプログラム

以上で構成されています。


SDKとは別のリポジトリとして次のプレイヤーもございます。  
- [SS5Player for Unity](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki)：Unityでのアニメ再生を行うためのプレイヤーです。
- [SS5Player for Unreal Engine 4](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/wiki)：Unreal Engine 4でのアニメ再生を行うためのプレイヤーです。


詳しくはページ右側の目次からご覧いただけます。

ブランチ について
-----------------
SpriteStudioSDKにはmasterとdevelopがあり、プレイヤーを含む最新のコードはdevelopにコミットされます。  
安定版と判断した段階で、developからmasterへマージしてバージョンをつけています。  
現在のmasterに存在する不具合の修正はdevelopに反映されますので、不具合か判断が難しい場合はdevelopブランチのログを確認してみてください。  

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

SDKのビルド方法について
-----------------
SDKをビルドする事によってSS5Converterとビュアーを作製する事ができます。

本ソースのビルドには以下のライブラリが必要です。  
実行時にも下記DLLが必要な場合がありますので、実行形式と同じフォルダに配置して下さい。  
viewer_sampleでは本体ソースコードのcmake実行よりも先に下記OpenGL系ライブラリの導入が必要となります。  

下記、ライブラリを導入後、SDKを展開してできたフォルダ内にあるBuildフォルダでcmakeの実行を行うと各プラットフォーム毎にビルドが行えるソリューションファイル等が作成されます。

ただしOPTPiX SpriteStudioのsspj、ssce、ssaeの各XMLファイルの読み込みについては、下記のOpenGL系ライブラリの導入は必要なく、cmakeの実行でビルドが可能です。


Windows/MacOSX共通
---
CMake - http://www.cmake.org/　

2.8.11でビルドを確認済み

Windows
---
####　VisualStudioのインストール
 - ダウンロードサイト：http://www.microsoft.com/ja-jp/download/confirmation.aspx?id=34673
 - Microsoft Visual Studio Express 2012 for Windows Desktopを使用します。
 - Microsoft Visual Studio Express 2013 for Windows Desktopではビルドできないのでご注意ください。


####　CMakeの導入
 - ダウンロードサイト：http://www.cmake.org/
 - CMakeのリンクをクリック。
 - ダウンロードのリンク画像をクリックするとダウンロードが始まります。

####　プロジェクトファイルの作成
 - フォルダの作成
 - SpriteStudio5-SDKはチェックアウトしたSDKフォルダのパスになります。
 - SpriteStudio5-SDK\Build\project フォルダを作成します。
 - SpriteStudio5-SDK\Build\program フォルダを作成します。

####　Cmake(cmake-gui)を実行
 - Where is the source code:　に　SpriteStudio5-SDK\Build を設定します。
 - Where to build the binaries: に　SpriteStudio5-SDK\Build\project を設定します。

####　configureボタンを押す。
 - visual studioのバージョンを選択する画面が表示されるので、
 - Visual Studio 11 2012
 - Use default native compilers
 - を選択し、Finishボタンを押します。

####　画面中央に赤字で表示される項目の変更
 - CMAKE_INSTALL_PREFIX　の Valueをクリックし、
 - SpriteStudio5-SDK\Build\program
 - を設定しconfigureボタンを押します。

 - 赤で表示される項目がなくなったら、Generateボタンを押します。
 - SpriteStudio5-SDK\Build\projectフォルダににVisual Studioのソリューションファイルが作成されます。

####　ライブラリのインストール
 - Python
 - ダウンロードサイト：http://www.python.jp/
 - 動作確認バージョン：Python 2.7.8
 - Windows x86 MSI Installer (2.7.8)をクリックして　python-2.7.8.msi　をダウンロードします。
 - ディフォルトではC:\Python27にインストールが行われます。

####　Boost C++ Libraries
 - ダウンロードサイト：http://www.boost.org/
 - 動作確認バージョン：1.56.0
 - boost_1_56_0.zipをダウンロードし、zipファイルを解凍後、適当なフォルダに移動します。
 - VS2012 の開発者コマンド プロンプトを起動します。資料（http://msdn.microsoft.com/ja-jp/library/ms229859(v=vs.110).aspx）

 - コマンドプロンプトで次のコマンドを実行します。
 - cd (解凍したディレクトリ)
 - bootstrap.bat

 - b2.exe、bjam.exeが作成されます。
 - ここではC:\boost\フォルダにインストールします。
 - Program Filesのような管理者権限が必要なフォルダは権限がないとインストールに失敗するので避けたほうがよいでしょう。

 - 続けて次のコマンドを実行します。
 - b2.exe install -j2 toolset=msvc-11.0 --prefix=C:\boost\
 - msvc-11.0　が　VisualStudio2012用ライブラリ作成の設定になります。

####　glew
 - ダウンロードサイト：http://glew.sourceforge.net/
 - 動作確認バージョン：1.11.0
 - glew-1.11.0-win32.zipをダウンロードし、zipファイルを解凍後、適当なフォルダに移動します。

 - C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\include に　glew-1.11.0\include\GL フォルダをコピーします。
 - C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\lib　に　glew-1.11.0\lib\Release\Win32\glew32.lib をコピーします。

####　glfw
 - ダウンロードサイト：http://www.glfw.org/download.html
 - 動作確認バージョン：Version 3.0.4
 - 32-bit Windows binariesをクリックして　glfw-3.0.4.bin.WIN32.zip　をダウンロードし、zipファイルを解凍後、適当なフォルダに移動します。

 - C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\include に　glfw-3.0.4.bin.WIN32\include\GLFW フォルダをコピーします。
 - C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\lib　に　glfw-3.0.4.bin.WIN32\lib-msvc110\glfw3.lib をコピーします。

####　AntTweakBar
 - ダウンロードサイト：http://anttweakbar.sourceforge.net/doc/
 - 動作確認バージョン：Version 1.16
 - AntTweakBar_116.zip　をダウンロードしzipファイルを解凍後、適当なフォルダに移動します。
	
 - C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\include に　AntTweakBar\include\AntTweakBar.h をコピーします。
 - C:\Program Files (x86)\Microsoft Visual Studio 11.0\VC\lib　に　AntTweakBar\lib\AntTweakBar.lib をコピーします。

####　ソリューションのビルド
 - ライブラリパスの設定
 - ソリューションを開き、ソリューションエクスプローラーから次のプロジェクトのプロパティを開き設定を変更します。
 - scriptbase_converter
 - viewer_sample_gl

 - プロパティの設定
 - VC++ディレクトリを選択
 - C/C++＞全般
 - 追加のインクルードディレクトリに設定されているboostライブラリのパスを変更する。
 - C:\boost\include\boost-1_56　へ変更。
 - Pythonを別のフォルダへインストールした場合は変更を行う。

 - リンカー＞全般
 - 追加のライブラリディレクトリに設定されているboostライブラリのパスを変更する。
 - Pythonを別のフォルダへインストールした場合は変更を行う。

 - ALL_BUILDプロジェクトのビルドを行う。
 - scriptbase_converter は　python27_d.lib　が存在しないためデバッグでのビルドができません。
 - viewer_sample_gl は　glfw3d.lib　が存在しないためデバッグでのビルドができません。
	
####　実行
 - SpriteStudio5-SDK\Build\project\Debugフォルダにデバッグ版の実行ファイルが作成されます。
 - SpriteStudio5-SDK\Build\project\Releaseフォルダにリリース版の実行ファイルが作成されます。
 - scriptbase_converter.exe　の実行には同じフォルダに　AntTweakBar.dll　をコピーする必要があります。
 - viewer_sample_gl.exe　の実行には同じフォルダに　AntTweakBar.dll、glew32.dll　をコピーする必要があります。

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

- Windows8.1 Pro 64bit　Microsoft Visual Studio Express 2012 for Windows Desktop
- MacOSX 10.8.4 XCode Version 4.6.3 (4H1503)

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=question" target="_blank">FAQ</a>

#### <a name="target_label">対象を示すラベル

投稿時には下記のうちから該当するラベルを指定してください。  
閲覧時に対象を絞り込むにはIssues ページ左の Labels で指定します。  

- [Cocos2d-x] SS5Player for Cocos2d-x 関連
- [Converter] Ss5Converter 関連
- [Viewer] ビューアー関連
- [Library] その他、ローダー、アニメーター、ドローワーなどSDKのモジュール全般

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=bug&state=open" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - ページ右の [Add Labels] で[対象のラベル](#target_label)と[bug]を選択します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用の SDK または Player のバージョンを記載
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SS5SDK]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、添付ファイルを暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=question" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - ページ右の [Add Labels] で[対象のラベル](#target_label)と[question]を選択します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=question" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - ページ右の [Add Labels] で[対象のラベル](#target_label)と[request]を選択します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。