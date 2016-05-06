# iOSアプリケーション配布

## 評価用配布（Ad-Hoc）
* App Storeを介さずに、最大100台のデバイスまでアプリ配布可能
* デバイス追加の都度、UDID登録、プロビジョニングファイル更新、リビルド等の作業が必要

## 一般公開（AppStore）
* Appleのレビュー審査が必要
* レビュー審査にかかる日数 : http://appreviewtimes.com/  
  　例） レビュー待ちからレビュー中になるまで　⇒　4〜7日

## 通常のAd-Hoc配布
* デバイス１台ずつに作業が必要
* 同じロケーションでの作業になる
* テストに使うデバイスのUDIDが設定に必要

![Ad-Hoc](https://github.com/afsdev-icloud/try/wiki/images/AdHoc_normal.png)

## TestFlightを利用したAd-Hoc配布
* Apple純正の場所を使ってプレリリースアプリを配布できる
* Web経由で複数デバイスに対して一斉にAd-Hoc配布を行うことができる
* ユーザの環境でのアップデート検証を行うことができる

![Ad-Hoc](https://github.com/afsdev-icloud/try/wiki/images/AdHoc_TestFlight.png)
