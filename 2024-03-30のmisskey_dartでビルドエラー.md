misskey_dartのorigin/masterが更新された(Date: Sat Mar 30 2024 12:34:38 GMT+0900)のでpullしてから、miriaをビルドしたらエラーが出ました。

misskey_dartのコミットグラフで時系列を確認すると、  
![misskey_dartのコミットグラフ](wiki/assets/2024-03-30のmisskey_dartでビルドエラー/gitmap_tmp01.png)  
workブランチはビルドOKだけどtmp01ブランチだとエラーです。  
エラーメッセージは...

```
lib/state_notifier/common/misskey_notes/misskey_note_notifier.dart:47:64: Error: The argument type 'int' can't be assigned to the parameter type 'DateTime?'.
 - 'DateTime' is from 'dart:core'.
              untilDate: note.createdAt.millisecondsSinceEpoch + 1,
                                                               ^
lib/view/user_page/user_notes.dart:161:32: Error: The argument type 'int?' can't be assigned to the parameter type 'DateTime?'.
 - 'DateTime' is from 'dart:core'.
                    untilDate: untilDate?.millisecondsSinceEpoch,
                               ^
lib/view/user_page/user_notes.dart:191:32: Error: The argument type 'int?' can't be assigned to the parameter type 'DateTime?'.
 - 'DateTime' is from 'dart:core'.
                    untilDate: untilDate?.millisecondsSinceEpoch,
                               ^
Target kernel_snapshot failed: Exception

Command PhaseScriptExecution failed with a nonzero exit code
/Users/shinji/development/miria/macos/Pods/Pods.xcodeproj: warning: The macOS deployment target 'MACOSX_DEPLOYMENT_TARGET' is set to 10.11, but the range of supported deployment target versions is 10.13 to 14.4.99. (in target 'FMDB' from project 'Pods')
** BUILD FAILED **
```
tmp01のポイントでの変更[sinceDateとuntilDateの型を修正](https://github.com/shiosyakeyakini-info/misskey_dart/commit/c67d0f775b9519e5a0223005357ede26f5322579)が、現状のmiriaソースコードと適合しない のかな。このmisskey_dart変更は後日のmiriaで対応される と推測します。

どうやら、私がコミュニティの開発に慣れていないから勝手がわかっていないだけ みたいですね。
使えるところで、使っていくスタイルようにします。