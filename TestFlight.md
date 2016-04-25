# TestFlightによる評価用配布
* 同時に10個までのアプリをテストすることが可能
* iOS8.0以上しか対応していない
* UDIDの収集をせず、テスターにApple ID（メールアドレス）を教えてもらうだけでいい  
  ※ Provisioning Profileを作成する際に１つは必要

## Internal Testers
* 関係者によるテスト
* iTunes ConnectにAdminかTechnicalメンバーとして登録している人に限られ、25人まで登録できる
* １人当たり10台のデバイスまでテストできる
* アップロードしたアプリの有効期限は60日(期限が切れたら再度アップロードが必要)

## External Testers
* ある程度バグがなくなった状態で行う、ベータテスト
* 2000人まで登録できる
* 「App Store Review Guidelines」にそっているかどうかAppleの審査が必要

## 新TestFlightの使用方法
* 証明書を作成 … Mac「キーチェーンアクセス」， Developer - Certificates Identifiers & Profiles 「Certificates」
* App IDを作成 … Developer - Certificates Identifiers & Profiles 「Identifiers」
* テスト用Appの追加　…　iTunes Connect 「マイApp」
* テストユーザの追加　…　iTunes Connect 「ユーザと役割」
* Provisioning Profileを作成 … Developer - Certificates Identifiers & Profiles 「Provisioning Profiles」
* アプリのアップロード　…　Xcode
* Appのプレリリース　…　iTunes Connectの「マイApp」
* TestFlightアプリのインストール　…　実機
* テストアプリのインストール

参考： http://qiita.com/Raugh/items/9e803fbb03391cf1b388

## 証明書の作成
* 「App Store and Ad Hoc」を指定する

参考： https://akira-watson.com/iphone/apply-application.html

## Provisioning Profileの作成
* 「Ad Hoc」を指定する

## アプリのアップロード
* Xcodeでテストするアプリをアーカイブ（Product → Archive）する
* オーガナイザ（Window → Organizer）を開く
* Archivesからアップロードするアプリとバージョンを選び、「Validate」ボタンを選択する  
  成功した後、「Upload App Store」ボタンを選択する
* Development Teamを選択 → Device選択 → アクセス許可 … 完了

注意）
* Archiveメニューがグレーアウトされている場合は、Product → Destination で[Generic iOS Device]を選択する
* アイコンが設定されていないとエラーになり、受け付けられない　（ERROR ITMS-90022）

### ビルドの確認
* iTunes Connect 「マイApp」の[TestFlight]タブから、iOS ビルドに反映されていることを確認する  
  → iTunes Storeから完了のメールが届く

### IPAファイルの出力
* Archivesからアップロードするアプリとバージョンを選び、「Export」ボタンを選択
* 「Save for Ad Hoc Deployment」 → Development Teamを選択 → Device選択 → アクセス許可 … 完了

## Appのプレリリース
* iTunes Connect 「マイApp」の[TestFlight]タブの「内部テスト」を選択
* テストするバージョンを選択する
* 内部テスターを選択し、[テスト開始]ボタンを選択する  
  → テスターに案内メールが送られる

## テスターの追加
* iTunes Connect 「ユーザと役割」からテスターを登録する
* iTunes Connect 「マイApp」の[TestFlight]タブの「内部テスト」を選択
* 内部テスターを選択し、[テスト開始]ボタンを選択する
