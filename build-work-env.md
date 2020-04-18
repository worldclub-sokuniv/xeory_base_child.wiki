# 開発環境の構築
## 目次
* [開発に必要なソフトウェアをインストールする](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/build-work-env#%E9%96%8B%E7%99%BA%E3%81%AB%E5%BF%85%E8%A6%81%E3%81%AA%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
* [ローカルにコードをクローンする](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/build-work-env#%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%AB%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%B3%E3%81%99%E3%82%8B)
* [プログラムの起動](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/build-work-env#%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E3%81%AE%E8%B5%B7%E5%8B%95)
* [WordPressの初期設定](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/build-work-env#wordpress%E3%81%AE%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A)
* [開発環境を立ち上げる・閉じる](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/build-work-env#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%82%92%E7%AB%8B%E3%81%A1%E4%B8%8A%E3%81%92%E3%82%8B%E9%96%89%E3%81%98%E3%82%8B)

## 開発に必要なソフトウェアをインストールする
### Docker
* 自分のOSにあったDockerをインストールする
  * windows
    * windows pro

      [Install Docker Desktop on Windows](https://docs.docker.com/docker-for-windows/install/)

    * windows home

      [Install Docker Toolbox on Windows](https://docs.docker.com/toolbox/toolbox_install_windows/)

  * mac

    [Install Docker Desktop on Mac](https://docs.docker.com/docker-for-mac/install/)

* パスを通す

  ※windows(Docker Toolbox)向けの説明になります。macユーザの方は都度調べてください。

  * Docker をインストールしたフォルダを開く

    `docker.exe` や `docker-compose.exe`があることを確認する。

    ![docker_path](imgs/docker/path.png)

  * 環境変数にパスを追加する

    [こちら](https://qiita.com/shuhey/items/7ee0d25f14a997c9e285)の記事に従って、環境変数の`Path`に先程調べたDockerがインストールされているフォルダのパスを追加する。

    上の例で言えば、青くハイライトされている部分。
    ```
    C:\Program Files\Docker Toolbox
    ```

  * コマンドプロンプトを開いてパスが通っているか確認

    コマンドプロンプトを開き、以下を入力。

    ※すでにコマンドプロンプトを開いている場合は一度閉じる。

    ```
    docker version
    ```

    こんな文字が出てくればOK。

    ![path_confirm](imgs/docker/path_confirm.png)

### Git
  * github アカウントを作る

    [こちら](https://qiita.com/okumurakengo/items/848f7177765cf25fcde0)を参考に作る。
    ※二段階認証は必要ない

    作ったら[ここ](https://github.com/orgs/worldclub-sokuniv)のチームに追加してもらう。

  * git をインストール

    [こちら](https://eng-entrance.com/git-install)を参考にインストール。

  * コマンドプロンプトを開いてパスが通っているか確認

    コマンドプロンプトを開き、以下を入力。
    
    ※すでにコマンドプロンプトを開いている場合は一度閉じる。

    ```
    git --version
    ```

    こんな文字が出てくればOK。

    ![path_confirm](imgs/git/path_confirm.png)

### エディタ
  好きなものを使ってください。個人的には[vs code](https://code.visualstudio.com/)が使い安いです。

## ローカルにコードをクローンする
  * 開発用のフォルダを作る

    ※今回の例では、ユーザーは直下に新たにgit_repoというフォルダをつくるが、Docker Toolboxを使っていなければどこに作っても大丈夫。
    ※ユーザー名は自分の名前に書き換える。

    コマンドラインを開き以下のコマンドを入力。
    ```
    mkdir C:\Users\ユーザー名\git_repo\xeory_base_child
    cd C:\Users\ユーザー名\git_repo\xeory_base_child
    git clone https://github.com/worldclub-sokuniv/xeory_base_child.git
    git checkout -b dev
    ```

  * エディタでフォルダを開き確認する

## プログラムの起動
  * 上で作った開発用のディレクトリでDockerを起動。

    ※初回は時間がかかる。
    ```
    docker-compose up
    ```

  * 権限を与える

    別のコマンドプロンプトを開いて実行中のコンテナの中に入る

    ``` 
    docker exec -it ssa bash
    ```

    以下のコマンドで権限を与える

    ```
    chown -R www-data:www-data wp-content
    ```

    ctr+Dで終了

## WordPressの初期設定
  * #### 本番環境でアカウントを作ってもらう

    あとで使います。

  * ブラウザで開く
    * Docker Toolbox
    
      http://192.168.99.100:8080

    * Others

      http://localhost:8080/

      or

      http://127.0.0.1:8080/

  * アカウント作成

    こんな感じの画面が表示されるはず。

    ![init](./imgs/wordpress/init.png)

    ここの初期設定は適当でいいですが、ログイン情報だけは覚えておく。こんな感じで入力。
    
    ※メールアドレスも適当に入力する

    ![init_filled](./imgs/wordpress/init_filled.png)

    successの表示があればOK

    ![init_success](./imgs/wordpress/init_success.png)

    適当に作ったアカウントでログインする。こんな感じの画面になればOK

    ![init_admin_disp](./imgs/wordpress/init_admin_disp.png)

  * プラグインの有効化

    plugins → installed pluginsをクリック

    ![init_admin_plugin](./imgs/wordpress/init_admin_plugin.png)

    プラグインを全て選択し、ドロップダウンメニューをactivateにしてapplyをクリックする

    ![plugin_activate](./imgs/wordpress/plugin_activate.png)

    こんな感じになっていればOK

    ![plugin_activated](./imgs/wordpress/plugin_activated.png)


  * 本番環境のデータを取得

    [ここ](https://worldclub-soka.com/wp-admin/admin.php?page=ai1wm_export)からインストール

    オプションを選択

    ![export_option](./imgs/wordpress/export_option.png)

    エクスポート先 → ファイル をクリックしダウンロード

    ![export_file](./imgs/wordpress/export_file.png)


    開発側の管理者画面に戻る(http://192.168.99.100:8080 etc...)

    All-in-One WP Migration → import をクリック

    エクスポートしたファイルをインポートする

    ![upload_migrate](./imgs/wordpress/upload_migrate.png)

    proceedをクリック

    ![proceed_migrate](./imgs/wordpress/proceed_migrate.png)

    ブラウザをリロードし[ここ](https://github.com/worldclub-sokuniv/xeory_base_child/wiki/build-work-env#%E6%9C%AC%E7%95%AA%E7%92%B0%E5%A2%83%E3%81%A7%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%82%92%E4%BD%9C%E3%81%A3%E3%81%A6%E3%82%82%E3%82%89%E3%81%86)で作ったアカウントでログインする

    お疲れ様でした！一通りのセットアップは終了です！

## 開発環境を立ち上げる・閉じる

  * 立ち上げ
    ```
    docker-compose up
    ```
  
  * 立ち上げ
    ```
    docker-compose stop
    ```