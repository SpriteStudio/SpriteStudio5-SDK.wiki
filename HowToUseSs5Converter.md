# コンバータの使い方

## はじめに

Ss5Conveter は OPTPiX SpriteStudio 5 で製作したアニメーションデータをバイナリ形式に変換するコンバータです。  
このコンバータが出力するデータは汎用目的であり、特定のプレイヤー専用のデータを出力するものではありません。
現在のところ、Windows 版のみ提供しています。

## ご注意

本ソフトウェアは評価版であり、動作検証、評価を目的として配布しているため、
何らかの不具合が含まれている可能性があることをご了承いただいた上で、
ご利用いただきますようお願い致します。

## 取得方法
- リポジトリの Tools フォルダの下の Ss5Conveter.zip が実行ファイルのアーカイブです。  
 以下からダウンロードして下さい。  
 [master 版](https://github.com/SpriteStudio/SpriteStudio5-SDK/blob/master/Tools/Ss5Converter.zip?raw=true)  
 [develop 版](https://github.com/SpriteStudio/SpriteStudio5-SDK/blob/develop/Tools/Ss5Converter.zip?raw=true)  

## 使用手順

コマンドプロンプトで以下の様に入力します。
※コンバータの実行フォルダと .sspj ファイルの場所は同じである必要があります。

  Ss5Converter test.sspjファイル [Enter]

変換に成功すると test.ssbp というバイナリファイルが出力されます。  
※バイナリファイルのフォーマットについては[こちら](https://github.com/SpriteStudio/SpriteStudio5-SDK/)

このファイルには、test.sspj に登録された全ての *.ssce *.ssae ファイルが変換され含まれています。

## [既知の不具合](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Converter%2Cbug&page=1&state=open)

## [対応予定の課題](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Converter&page=1&state=open)
