Welcome to the PurchaseSample wiki!

```
=====================================================

・MVCでの書き方
　Model、View、Controller

　MVP（Model、View、Presenter）のほうがよさげ。
　他にもMVVMやClean ArchitectureやVIPERなどがあるがMVPがシンプルそう

　Androidでは、MVPが基本となるアーキテクチャが主流？
　Activity、Fragmentの肥大化を防ぐために、
　Presenterに処理を移す

　・Swift
　https://qiita.com/hicka04/items/25be38a90fdde29c97c2

　・Android
　https://dev.classmethod.jp/smartphone/android/android-mvp/



=====================================================

・セキュリティ上の注意点

　内部データや通信データの暗号化、Jeilbreakチェックなど
　RSA、AESなど暗号化を利用するとか
　
　・Swiftでの脱獄チェック処理
　https://qiita.com/nnsnodnb/items/82c168eae3c3df6751f5

　プログラム難読化
　・Android proguard関係
　https://qiita.com/nori3tsu/items/c0512865342368e5d062



=====================================================

・テストコードの捉え方

　関数など、実際にどのように動作するか確認したいときに単体テストを用意して実行確認する。

　「swift ユニットテスト」
　https://qiita.com/hmhmsh/items/a0289263b8ed2e1f808f

　「Android ユニットテスト」
　https://qiita.com/izuki_y/items/d784529c301af2883b85



=====================================================

・単一アプリや複数アプリでの共通化、汎用性の方法

　ライブラリ化。通信処理などよく使うものは社内用のライブラリとして用意しておけば、
　拡張しやすいし使いやすいと思う。

　このへんを参考にする
　「ライブラリ化について」
　・Android
　http://tech.hikware.com/article/20171015e.html

　・Swift
　http://tech.hikware.com/article/20171016a.html



=====================================================

・推奨バージョンの決め方

　バージョンシェア率を参照



=====================================================

・テストの端末や基本的な方法
　端末のシェア率を参照
　「iOS」
　基本的には、iPhone5以降のみで良い
　できれば各画面サイズごとのチェックをする
　iPhone7PlusやiPadなど
　
　「Android」
　端末数が多いため決めきるのは難しい
　主流とされる端末が複数個あれば良いか？



=====================================================

・アプリ内課金サンプルコードの解説、注意点

　「Androidでの注意点」
　・課金ライブラリの追加方法が記事とは違う
　SDK Manager からではなく、build.gradleへの追加になる


課金情報の登録や、テスト方法についてはこちらなどを参考

・Android
https://developer.android.com/google/play/billing/billing_integrate.html?hl=ja

http://daikimochizuki.jp/2017/02/09/iap_android/


・Xcode

https://terakoya.site/ios_dic/ios-dic-in-app-purchese/

https://qiita.com/Iwark/items/5f121974c2b8c4905fa6

https://qiita.com/sora/items/e65ed31493a2d9b8f1dd


```
