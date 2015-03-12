# SS5Player for PlayStationMobile

## 概要

OPTPiX SpriteStudio 5 で制作したアニメーションデータを PlayStationMobile 上で再生するためのプログラムです。

## 対応する PlayStationMobile のバージョン

PlayStation(R)Mobile SDK 2.00 での動作検証をしています。

## 使用手順

- sspjから再生するXMLファイルを作成します。

 [コンバータの使い方](https://github.com/SpriteStudio/SpriteStudio5-SDK/wiki/ssbpToXML)

 ※XMLファイルをPSMのプロジェクトに追加した後、右クリックでビルドアクションをcontentに設定してください。

 ※コンバーターが更新されていると正しく再生されない可能性があります。最新のコンバーターを使用してください。

##サンプルプログラム

  Players\PlayStationMobile\ssbxforPSM フォルダにPSM用のソリューションファイルが含まれています。

  プレイヤーとアニメを再生するサンプルプログラムが含まれていますので参考にしてください。

## 制限される機能

  X座標、Y座標、Z軸回転、Xスケール、Yスケール、不透明度、Xサイズ、Yサイズ、当たり半径を出力しています。

  上記以外のアトリビュートを出力する場合はコンバータを改造してご使用ください。

  4MB程度のXMLを読み込みとPSMが落ちる場合があります。その場合はSpriteStudioのプロジェクトを分けてxmlファイルを出力してください。

  PSVitaではXMLの読み込みに時間がかかります。ロードに時間がかかりすぎる場合は、必要なアニメのみを含めたり、プロジェクトをわけで分割でロードするなどの工夫を行ってください。

## [既知の不具合](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=bug%2CCocos2d-x&page=1&state=open)

## [未対応の課題](https://github.com/SpriteStudio/SpriteStudio5-SDK/issues?labels=Cocos2d-x&page=1&state=open)
