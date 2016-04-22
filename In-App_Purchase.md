# In App Purchase （アプリ内課金）
* iPhoneアプリ内でデジタルコンテンツなどを直接販売できる機能のこと。
* コンテンツ以外にも追加機能や月々の利用料を課金することができる。

## 2つの実装方法
* サーバプロダクトモデル  
  プロダクトを外部サーバに置き、決済をAppleのサーバで行い決済後にプロダクトをiPhoneアプリに渡す。

* 組み込みプロダクトモデル  
  プロダクトの配布に必要なすべてをアプリケーション内に組み込み、最初はロックをかけて課金後にロックを外す。

## 課金の種類		
* Consumable(消耗型)  
  1度だけ使え、使うたびに毎回購入する。
* Non-Consumable(非消耗型)  
  プロダクトをユーザが1度だけ購入する。
* Auto-Renewable Subscription(自動更新購読)  
  ユーザは所定の期間に、雑誌の購読など、動的なコンテンツを購入できる。
* Free Subscription(無料購読)  
  ユーザは所定の期間に、雑誌の購読など、動的なコンテンツをダウンロードできる。  
  Free Subscriptionは期限切れになることがない。　Newsstand対応アプリケーションでのみ購読できる。
* Non-Renewing Subscription(非更新購読)  
  期間を限定した項目を販売できる。  
  静的コンテンツに時間 ベースでアクセスできる製品に使用する。

# アプリ内課金テストまでの手順
## iTunes Connect
* 「契約／税金／口座情報」で、contract Info、Bank Info、Tax Info などを登録する。

## iOS Developer Center
* iOS Provisioning Portal → Provisioning Portalの左メニューからApp IDsを選択 → アプリ内課金を行うアプリのIn App Purchasを"Enabled"にする。
* 左メニューのProvisioningで先ほど作成したApp IDでDevelopment Provisioning Profileを作成し、ダウンロードする。

## iTunes Connect	
* 「Manage Your Applications」でアプリを登録する。

* 「Manage Your In App Purchases」で、登録したアプリにアプリ内課金をする商品を登録する。

* 「Manage Users」でアプリ内課金用のテストアカウントを作成する。

## アプリケーションへの実装
* Xcode メニューのプロジェクト → プロジェクト情報を編集 → ビルドタブ → コード署名IDのProvisioning Profileに「iOS Developer Center」でダウンロードした Development Provisioning Profile を設定する。


# 実機テストでの注意点
* 「iTunes & App Stores」にサインインしているアカウントがない状態にする。

* 「iTunes & App Stores」には、テスト用アカウントでサインインしてはいけない  
   購入操作時に、iTunesアカウントのユーザーID、パスワードを聞いてきたときに、作成したテスト用アカウントを入力する。
