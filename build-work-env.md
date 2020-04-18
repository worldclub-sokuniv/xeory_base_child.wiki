# 開発環境の構築
## 目次
* 開発に必要なソフトウェアをインストールする
* WordPressの初期設定
* コンテナを再起動しても変更が反映されているか確認する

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

### git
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