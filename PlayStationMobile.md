# SS5Player for PlayStationMobile



# plistConverter
## 概要

plistConverter は OPTPiX SpriteStudio 5 のスプライトシート機能で出力されたセル情報(plist)をPlayStationMobile SDK で使用しやすいxml形式に変換するコンバータです。

ソースファイルを公開していますので自由にカスタマイズすることが可能です。  
コンバータはVisual Studio Express 2013 for Windows Desktopでビルドする事ができます。

- plistConverter.zip：plistをXMLで変換するコンバータです。
- plistConverter_src.zip：コンバータのソースコードです。
- textuerpack.zip：コンバートしたXMLを使用して画像を表示するPSM用のサンプルプログラムです。

## 取得方法
- SpriteStudio5-SDK\Tools\PlayStationMobileに格納されています。  
・Windowsで使用する事ができます。 

## 使用手順

  - Sprite Studio 5でスプライトシートの作成

  メニュー＞OPTPiX Labs＞スプライトシートを生成を選択します。
  Trim Transparentをチェックします。
  Output FormatをCocos2d-xにします。
  TextureSize等を設定し、Exportボタンを押します。
  plistとpngが出力されます。

  - plistのコンバート

  コマンドプロンプトを起動し、plistConverter.exe を実行します。
  第一引数に plist のパスを設定します。
  同じフォルダにxmlファイルが作成されます。

  - ゲームへの組み込み

  作成したxmlファイルとpngファイルをプロジェクトへ追加します。
  サンプルプログラムに付属している UnifiedTexture.cs を参考にxmlファイルを解析し表示を行ってください。

## ビルド方法
Visual Studio Express 2013 for Windows DesktopでplistConverter_src.zipないのplistConverter.slnを開きビルドしてください。

## ご注意

本ソフトウェアは**評価版**であり、動作検証、評価を目的として配布しているため、
何らかの不具合が含まれている可能性があることをご了承いただいた上で、
ご利用いただきますようお願い致します。

## [既知の不具合](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Converter%2Cbug&page=1&state=open)

## [未対応の課題](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Converter&page=1&state=open)