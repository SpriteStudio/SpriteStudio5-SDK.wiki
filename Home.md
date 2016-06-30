==============================================================================

# SpriteStudio 5 SDK v1.7.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## <a name="abut">概要  
本SDKは、[OPTPiX SpriteStudio 5](http://www.webtech.co.jp/spritestudio/)で製作されたデータ(sspj,ssce,ssae)をユーザーの皆様の再生環境に応じて柔軟にご利用いただくためのライブラリ、およびツール群で構成されます。  

- sspjLib :SpriteStudioのプロジェクトファイルsspjを解析するためのライブラリです。  
  - ローダー：SpriteStudio 5 形式のファイル(sspj、ssae、ssce）の読み込みモジュール  
  - アニメータ：座標変換、補間計算などを行うアニメーションモジュール  
  - ドローワー：OpenGL を利用した描画モジュール  ※[DirectX 版は現在対応中です](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues/2)  

- Tools：ライブラリを使用して作成されたツールです。  
 - ビューアー：Windows/Mac 用ビューアーサンプル  
 - コンバータ：sspjファイルから汎用バイナリファイルssbpへ変換します。  

- 想定している用途  
本SDKの用途としては、sspjを解析して新たなプラットフォーム用プレイヤーを作成する、必要な形にデータを加工するツールの作成となります。  
ゲームやアプリで使用する場合は、アニメーション制御に特化したプレイヤープログラムを公開しております。[SpriteStudio Players](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki#players)を参照してください。

- 免責事項  
本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、  
何らかの不具合が含まれている可能性があることをご了承いただいた上で、  
ご利用いただきますようお願い致します。  

## 対応するSpriteStudioのバージョンについて  
SpriteStudio5 SDK Ver1.7.xはSpriteStudio5.7に対応しております。 
エフェクトの挙動がSpriteStudio5.7と同等になります。 

## SS5PlayerとSpriteStudioSDKの互換性について  
SpriteStudioSDKに付属されているSs5converterで出力するssbpファイルにはフォーマットバージョンが存在します。  
[フォーマットバージョンの一覧はこちら](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)  
SS5Player(ForCocos2d-x、ssbplib)の対応しているフォーマットバージョンを確認し、対応したSs5converterを使用してください。  
フォーマットバージョンが異なる場合ssbpファイル読み込み時にエラーとなります。  
プロジェクトの都合などでssbpファイルのフォーマットを変更できない場合は動作している組み合わせを継続して使用する事を検討してください。  

## SDKのビルド方法について
[SDKのビルド方法を参照してください。](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/SDK%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%96%B9%E6%B3%95)  

## リファレンス
[こちらを参照してください。](http://spritestudio.github.io/SpriteStudio5-SDK/SDK/index.html)  

## ブランチ について
SpriteStudioSDKにはmasterとdevelopがあり、プレイヤーを含む最新のコードはdevelopにコミットされます。  
安定版と判断した段階で、developからmasterへマージしてバージョンをつけています。  
現在のmasterに存在する不具合の修正はdevelopに反映されますので、不具合か判断が難しい場合はdevelopブランチのログを確認してみてください。  

## Pull Request について  
Pull Request は大歓迎です！  
リクエスト送信前にIssue化しておく必要はありません。  
変更内容はコミット時のコメントに記入していただければ十分です。  

## 使用しているオープンソースライブラリについて  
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

## <a name="players">SpriteStudio 5 Players  
ゲームやアプリでのアニメーション制御に特化したプレイヤープログラムを公開しています。  
目的のプラットフォームがある場合はそちらのプレイヤーの使用を検討してください。    
- [SS5Player for Cocos2d-x](https://github.com/SpriteStudio/SS5PlayerForCocos2d-x/wiki)：Cocos2d-x用プレイヤープログラムです。  
- [SS5Player for Unity](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki)：Unity用プレイヤープログラムです。  
- [SS5Player for Unreal Engine 4](https://github.com/SpriteStudio/SS5PlayerForUnrealEngine4/wiki)：Unreal Engine 4用プレイヤープログラムです。  
- [SS5Player for PlayStationMobile](https://github.com/SpriteStudio/SS5PlayerForPlayStationMobile/wiki)：PlayStationMobileUnity用プレイヤープログラムです。  
- [ssbpLib](https://github.com/SpriteStudio/ssbpLib/wiki)：アニメ再生を行うための汎用C++ライブラリです。
- [ssbpLib for HSP](https://github.com/SpriteStudio/ssbpLib/wiki/ssbpLibForHSP)：HSP用プレイヤープラグインです。

## <a name="tools">SpriteStudio 5 Tools  
プレイヤープログラムで利用するためのコンバータやSpriteStudio 5のプロジェクトを自動的に作成するようなサポートツールを公開しています。
- [SS5ビューア](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%83%93%E3%83%A5%E3%83%BC%E3%82%A2)：sspjを読み込みアニメーションを確認できるビューアです。  
- [Ss5Converter](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)：汎用バイナリフォーマットssbpを作成するコンバータです。  
- [plistConverter](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/plistConverter)：スプライトシート機能で作成したセル情報(plist)をxmlに変換するコンバータです。  
- [ssbpToXML](https://github.com/SpriteStudio/ssbpLib/wiki/ssbpToXML)：ssbpをC#等で使用しやすいxmlに変換するコンバータです。  
- [PSDtoSS](https://github.com/SpriteStudio/PSDtoSS/wiki)：PSDファイルからsspj,ssce,ssaeを自動で作成するコンバータです。  
- [TexturePacker To SS](https://github.com/SpriteStudio/TexturePackerToSS/wiki)：TexturePacker のアトラスを ssce 形式に変換するTexturePacker用のエクスポータです。
- [FlashToSS](https://github.com/SpriteStudio/FlashToSS/wiki)：FlashのデータからSpriteStudio 5のデータを作成するコンバータです。  
- [SsOptionTool](https://github.com/SpriteStudio/SsOptionTool)：SpriteStudioの環境設定ファイルを管理するツールです。
- [SsMergeTool](https://github.com/SpriteStudio/SsMergeTool)：複数のプロジェクトで使用されているssceを1枚に統合するツールです。
- [CellAnimeTool](https://github.com/SpriteStudio/CellAnimeTool)：連番画像ファイルからSpriteStudioのアニメーションデータを作成するツールです。
- [SsRenameTool](https://github.com/SpriteStudio/SsRenameTool):ssaeに含まれる全角のパーツ名を半角英数名にリネームします。
- [SsipTypeCorrectionTool](https://github.com/SpriteStudio/SsipTypeCorrectionTool):補間方法が設定できないアトリビュートへ設定された補間方法をなしに修正します。

## <a name="3rdPartys">SpriteStudio 5 3rdPartys  
ご好意で提供していただいたプログラムを公開しています。  
ご使用の前にこちらをお読みください。[SpriteStudio 5 3rdPartys](http://spritestudio3rdparty.github.io/)  

- [Ss5Converter For Unity2D](https://github.com/SpriteStudio3rdParty/Ss5ConverterForUnity2D)：sspjをUnity2D形式のアニメーションにするコンバータです。  
- [SS5ViewerDirectX](https://github.com/SpriteStudio3rdParty/SS5ViewerDirectX)：sspjを読み込みDirectXで表示するサンプルプログラムです。
- [SpriteStudioPlayerForUGUI](http://codebreak.com/git/cfmart/SpriteStudioPlayerForUGUI/)：sspjをUnityのUGUIアセット形式でアニメーションさせるプレイヤーです。  
- [DxBase2015フレームワーク](https://github.com/WiZFramework/DxBase2015)：3Dゲーム作成が可能なフレームワークです。SpriteStudioのアニメーションを再生する機能も備わっています。  
- [SpriteStudioForUnity](https://github.com/ootake/SpriteStudioForUnity)：SpriteStudioのアニメーションをUnity4以降に搭載されたMecanimを使用して再生するプレイヤーです。  
- [SSPlayerForRPGMV](https://github.com/InabaByakko/SSPlayerForRPGMV)：SpriteStudioのアニメーションを<a href="https://tkool.jp/mv/" target="_blank">RPGツクールMV</a>上で使用するためのプラグインです。  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SpriteStudio5-SDK/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SpriteStudio5-SDK]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。