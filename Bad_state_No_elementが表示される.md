なぜか、ビルドしたmiriaを起動すると   
![Bad state: No element](assets/Bad_state_No_element.png)  
が表示されるようになりまして、(ウィンドウのサイズは変えています)  

調べたところ、タイムラインを構成するためにtabSettingを基にaccountProviderを見に行って、ないよ! となっていました。  
![alt text](assets/time_line_page__accountProvider.png)  
![alt text](assets/accountProvider__No_element.png)  

TabSettingの読み込み側で確認すると、  
![alt text](assets/TabSettingsRepository_load.png)  
適宜ファイル保存して"host"を抽出
```
% jq '.[].acct.host' tab_settings.json
"misskey.io"
"misskey.io"
"misskey.io"
"misskey.io"
"live-theater.net"
"live-theater.net"
"live-theater.net"
```
Account読み込み側で確認すると、  
![alt text](assets/AccountRepository_load.png)  
適宜ファイル保存して"host"を抽出
```
% jq '.[].host' accounts.json 
"misskey.io"
```

5〜7個目のタブで使うhost情報がアカウントにありません。  
この原因は、たぶん、misskey_dartに変な変更を加えた状態でデバッガ実行していたのが理由のように思います。  
とは言っても、このままでは起動しないので、処置が必要ですね。  
* 設定を全消しするか (MacOS上なので)
* この設定状態のための、何らかのバイパス処理を追加するか

その後、try catchでアカウントに関係するものをバイパスする処置を加え、他ところ、起動するようになった。  

起動したところで、アカウントの無くなったタブを削除し、改めて2番目のサーバを追加して、そのタイムラインが表示できることを確認したが、  
アプリを再起動すると、やはり、accountProviderにない状態になる。  
* セキュアなストリングに保存できていないのか?