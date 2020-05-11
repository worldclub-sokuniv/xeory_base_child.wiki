# macでMAMPを起動し、WPのローカル環境を構築
## 目次
* [MAMPをインストールする](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/MAMP#mamp%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
* [MAMPの初期設定を行う](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/MAMP#mamp%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A%E3%82%92%E8%A1%8C%E3%81%86)
* [データベースの作成](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/MAMP#%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90)
* [WordPressの初期設定](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/MAMP#wordpress%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)
* [ローカルにコードをクローンする](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/MAMP#%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%AB%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%B3%E3%81%99%E3%82%8B)

  （MAMPに関しては[こちら](https://bazubu.com/how-to-insall-wp-in-mamp-23798.html)を参考に設定する）

## MAMPをインストールする
* まずMAMPの[公式サイト](https://www.mamp.info/en/mac/)にアクセスしMAMP（Proは有料）をダウンロードする

* 手順に従いPCにインストールする

## MAMPの初期設定を行う
* MAMPを起動する

* 画面上部のツールバーより設定画面を開く

  * Generalの上部二つにチェックを入れる
  ![mamp_general](./imgs/mamp/mamp_general.png)

  * Web Serverのデータの保存場所を確認する
  ![mamp_web_server](./imgs/mamp/mamp_web_server.png)

    ここでは「Applications > MAMP > htdocs」にデータが入っている

## データベースの作成
* MAMPを起動し、「スタートページを開く」をクリック

* MySQL内の「phpMyAdmin」をクリック
![phpMyAdmin](./imgs/mamp/phpMyAdmin.png)

* データベースの管理画面が表示されるので、画面左上部の「Databases」をクリック

* 写真のように入力し、「Create」をクリック
![database](./imgs/mamp/database.png)

  これでデータベースが作成される。

## WordPressの初期設定
* [WordPressの公式サイト](https://ja.wordpress.org/)にアクセス

* ダウンロードしファイルを解凍する

* 解凍したWordPressの全てのデータを「MAMPの初期設定を行う」で確認したフォルダに移動する

  「Applications > MAMP > htdocs」

* データの移動が完了したら、Chromeブラウザに次のアドレスを入力

  http://localhost:8888/

  * 「設定ファイルを作成する」→「さあ、始めましょう！」をクリック

  * データベースにアクセスするための情報を入力
    ![wp_name](./imgs/mamp/wp_name.png)
    MySQL情報については、MAMPのスタートページから閲覧できる
    ![mamp_sql_name](./imgs/mamp/mamp_sql_name.png)
  
  * 「インストール実行」をクリック

  * 「ようこそ」画面に移る。初期設定は適当でもよい。ログイン情報だけは覚えておく

  * 「WordPressをインストール」をクリックし、「成功しました！」の画面にうつったらインストール成功

  * ユーザー名とパスワードを入れ、ログインをする

* ここからはxeory_base_childのWikiの[開発環境の構築](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/build-work-env)を参考にしながら、本番環境のデータを取得しローカル環境にインポートする
  唯一違う点として、「オプションを選択」時に「テーマ」と「プラグイン」も同時にエクスポートする必要がある

## ローカルにコードをクローンする
* 開発用のフォルダを作り、クローンする

  ※WikiではUsers配下にクローンしているが、MAMPを使う場合はMAMP内にコードをクローンする必要がある

  ターミナルを開き以下のコマンドを入力

  ```
   cd /Applications/MAMP/htdocs/wp-content/themes
   git clone https://github.com/worldclub-sokuniv/xeory_base_child.git
  ```

  ※/Applicationsとすることで、User配下ではないアプリケーションに移動できる

* 無事にローカルホストでWordPressを開くことができれば成功