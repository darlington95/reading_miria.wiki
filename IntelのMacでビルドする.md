まず、[Miriaのぺーじ](https://shiosyakeyakini.info/miria_web/index.html)  
[開発者向け](https://github.com/shiosyakeyakini-info/miria/wiki/%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91#linux)のWikiを読む。
Mac版をMacでビルドするには、  
1. [MacOS](https://github.com/shiosyakeyakini-info/miria/wiki/%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91#macos)のところに書いてある、[macOSにおけるFlutter SDKのインストール方法](https://docs.flutter.dev/get-started/install/macos/desktop?tab=download)に従いSDKをインストールする。  
* 手順は飛ばさず真面目にやる。  
* インストール先ディレクトリは、おすすめに従い ~/development とした。  
* 私は、既に XcodeもVS Codeもインストール済みでしたがxcode-selectが古いことに気づくのに時間がかかった。(OS上げたら入れ直しみたい)  
* SDKは、Intel Processor版とApple Silicon版があるようだが、(例えインストールのためだけでも)Use VS Code to Installでやると間違えない。  

SDKの後は、開発者向けの[Windows](https://github.com/shiosyakeyakini-info/miria/wiki/%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91#windows)のところの手順を引用する。

2. GitHubの[Miriaのリポジトリ](https://github.com/shiosyakeyakini-info/miria.git)をローカルにクローンする。  
* SDKのインストールに使ったディレクトリでクローンして ~/development/miria ができた。  
3. プラグイン等を更新する  
```
cd miria
flutter pub get
```
4. ビルドする。  
```
flutter build macos
```
しかしこのままでは失敗する。何故なら私はMiriaの作者ではないから!!  
5. 結局のところ自分のアプリとして設定し直さないとビルドが成功しないっぽい  
* Xcodeのログイン設定を確認する。  
私は図のような設定としました。(Apple Developper Programに課金していない個人です)  
Manage Certificates...の中で + を押してApple Developmentを追加しました。  
![スクリーンショット 2024-03-28 23 31 10](https://github.com/darlington95/reading_miria/assets/8266969/6289425a-0406-4041-9793-92fa2a3d727c)
* Xcodeでサイン設定を変更  
赤色で塗りつぶした部分は自分の情報に変更しました。
![スクリーンショット 2024-03-29 0 17 15](https://github.com/darlington95/reading_miria/assets/8266969/8763c6dd-e69e-46e2-9f8f-41c44bd9d86a)
   
この他にも触ったような、触らなかったような気も...  
あぁこれだ!  
* [This application cannot tree shake icons fonts](https://stackoverflow.com/questions/72891323/why-the-xcode-build-parameter-no-tree-shake-icons-did-not-work)  
追加した手順を覚えていないのです。+ をクリックして追加したのか、あるいは既にyesで存在したのをnoに変えたのか。
![スクリーンショット 2024-03-29 6 44 00](https://github.com/darlington95/reading_miria/assets/8266969/ca95947e-6b92-4e20-b71e-6938be70782d)

と、ここまで書いて なんですが、デバッグビルドでは普通に使えてるんです。しかしリリースビルドではサーバに接続できないんです。  
issues: [release buildだと通信できない #1](../issues/1)  
ま、私が外にリリースする予定はないので(Apple Developper Programに課金していないから)、そのままデバッグビルドで使い続ければ良い のかな。  

### Misskeyで情報をいただきまして、通信できるようになりました。

XcodeでApp Sandbox (Release)のNetworkが無効になっていたのが原因でした。  
miriaはクライアント機能だけなのでOutgoing  Connectionsにチェックを入れてリリースビルドしたところ、めでたく通信できました!!   
4steriskさんありがとうございます。  
![スクリーンショット 2024-03-30 0 25 51](https://github.com/darlington95/reading_miria/assets/8266969/b348efdd-0ab8-4a19-b479-ffc7ac8f2ab8)

修正後は、こうです。  
![スクリーンショット 2024-03-30 0 57 12](https://github.com/darlington95/reading_miria/assets/8266969/97888f23-27c8-48ba-b995-dffe17d4e5ee)

公式情報は、[Configuring the macOS App Sandbox](https://developer.apple.com/documentation/xcode/configuring-the-macos-app-sandbox)


### MacOSをアップデートしたらxcode-select

ある日突然 ビルド時に警告が出るようになり  
warning: reexported library with install name .... couldn't be matched with any parent library and will be linked directly  
とか  
warning: 'objc_ownership' only applies to Objective-C object or block pointer types; type here is 'CVPixelBufferRef _Nullable' (aka 'struct __CVBuffer *')  
とか  
実はこれ、MacOSのマイナーなアップデートの後でした。上記にもありますが、対策は、  

```
sudo sh -c 'xcode-select -s /Applications/Xcode.app/Contents/Developer && xcodebuild -runFirstLaunch'
```