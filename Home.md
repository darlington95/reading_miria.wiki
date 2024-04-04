Welcome to the reading_miria wiki!

西暦2024年 MisskeyというSNSに出会いまして、デスクトップでブラウザの横に置けるクライアントを探しまして、[miria](https://github.com/shiosyakeyakini-info/miria)を見つけまして、私のIntel Mac版はストアになくて、ソースコードがありまして、自分でビルド：[[IntelのMacでビルドする]] しまして、 

 [[live‐theater.netには接続できなくて]]、[[デバッガで追いまして]]、取得したmeta：[[live‐theater.netから取得したmeta]] の "repositoryUrl" -> null で例外catchしていまして、改造(もとい)調整とかしたくなりまして、ソースを読んでも忘れっぽくて、メモ置き場(このWikiです)を作りまして、  

"repositoryUrl"とか解釈してるmisskey_dart(misskey api for dart)部分をローカルClone版にpubspec.yamlで指定して、ローカルでビルドしたmiriaが動作することを確認しまして、misskey_dartのorigin/masterが更新された(Date: Sat Mar 30 2024 12:34:38 GMT+0900)のでpullしまして、ビルドしたらエラー：[[2024年03月30日のmisskey_dartでビルドエラー]] が出まして、misskey_dartはローカルにworkブランチ作って使うようにしまして、  
と 言っているうちにmiriaのソースコードが更新されてmisskey_dartも3月30日版にアップしまして、新しいmisskey_dartは、"repositoryUrl" -> null でも大丈夫になっていた!! ので先に進みまして、  

しかし今度はmeta中の "ads"リストの中で "imageUrl"の先頭にタブ文字が入っているものがありまして：[[デバッガで追いまして#adsのimageUrlの先頭にタブ文字がある]]、FormatException例外catchしていまして、  
imageUrlを処理しているmeta_response.g.dartを編集してプルリクエスト：[MetaResponseのadsのimageUrlをtrimして先頭がタブ文字なサーバに対応](https://github.com/shiosyakeyakini-info/misskey_dart/pull/56)したら、.g.dartは自動生成されるから編集せず、class UriConverterの@overrideを編集すると、教えていただきまして、  
動作確認しようにも、実は昨日から急に  

[[Bad_state_No_elementが表示される]]ようになりまして、
