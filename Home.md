Welcome to the reading_miria wiki!

西暦2024年 MisskeyというSNSに出会いまして、デスクトップでブラウザの横に置けるクライアントを探しまして、[miria](https://github.com/shiosyakeyakini-info/miria)を見つけまして、私のIntel Mac版はストアになくて、ソースコードがありまして、自分でビルド：[[IntelのMacでビルドする]] しまして、[[live‐theater.netには接続できなくて]]、[[デバッガで追いまして]]、取得したmeta：[[live‐theater.netから取得したmeta]] の "repositoryUrl" -> null で例外catchしていまして、改造(もとい)調整とかしたくなりまして、ソースを読んでも忘れっぽくて、メモ置き場(このWikiです)を作りまして、  
"repositoryUrl"とか解釈してるmisskey_dart(misskey api for dart)部分をローカルClone版にpubspec.yamlで指定して、ローカルでビルドしたmiriaが動作することを確認しまして、misskey_dartのorigin/masterが更新された(Date: Sat Mar 30 2024 12:34:38 GMT+0900)のでpullしまして、ビルドしたらエラー：[[2024年03月30日のmisskey_dartでビルドエラー]] が出まして、misskey_dartはローカルにworkブランチ作って使うようにしまして、  
と 言っているうちにmiriaのソースコードが更新されてmisskey_dartも3月30日版にアップしまして、