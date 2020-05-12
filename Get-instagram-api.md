# Instagrm Graph APIを使い任意のハッシュタグの最新投稿を表示させる
## 目次
* [FacebookとInstagramを接続し、アクセストークンとビジネスアカウントIDを取得する]
* [獲得したJSONデータをローカルのブラウザで表示させる]

## FacebookとInstagramを接続し、アクセストークンとビジネスアカウントIDを取得する
* [このサイト](https://navymobile.co.jp/instagram-graph-api)を参考にし、目次の8番目の「InstagramビジネスアカウントID」までは手順通りに行う

  ただし、このサイトは「自分の投稿を表示させる」ものであり、「ハッシュタグを使い他人の投稿を表示させる」ものではないため、工夫が必要

* そのため、9番目の項目からは、[こちらのサイト](https://qiita.com/1000VICKY/items/684a5702e160d0382d23)を参考に進める

  「自分の投稿を表示させる」やり方と違うところは、アクセス許可の選択時に、
  
  * business_management
  * manage_pages
  * pages_show_list 
  * instagram_basic

  に加えて、

  * instagram_manage_comments
  * instagram_manage_insights
  * read_insights
  * publish_video

  の合計8つを選択する

  <写真>

* 私が一番つまずいたところがここ。手順2のinstagram_business_accountのIDが出てこず混乱した。
  理由は、インスタのアカウントとFBページとの連携がうまくいっていなかったこと。
  憶測だが、連携するのに監査する時間(2.3日)がかかったり、その承認が出ていないと連携できなかったりしていたのだと思う。

* 無事に任意のハッシュタグを獲得できたら成功

## 獲得したJSONデータをローカルのブラウザで表示させる
* 以下のコードを表示したいところに反映させる

  ```
  <?php

  // ↓ハッシュタグIDとインスタbusiness accountとアクセストークンを入力し、APIにアクセス
  $get_url ='https://graph.facebook.com/v6.0/[ハッシュタグID]/top_media?user_id=[インスタbusiness account]&fields=media_url,media_type,comments_count,id,like_count,children%7Bmedia_url,permalink%7D,permalink,caption&access_token=[アクセストークン]';

  //↓よくわかってないですすみません。。
  $curl = curl_init();
  curl_setopt($curl, CURLOPT_URL, $get_url);
  curl_setopt($curl, CURLOPT_CUSTOMREQUEST, 'GET');
  curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);  // curl_execの結果を文字列で返す
  $response = curl_exec($curl);
  curl_close($curl);

  // ↓空だった場合は何も表示させないようにする
  if($response){
    $instagram = json_decode($response);
    if(isset($instagram->error)){
        $instagram = null;
    }
  }

  // ↓バックスラッシュやダブルクォーテーションが入ってしまっていたので除去。そして後ろにembed/をつけることで埋め込みurlにすることができる
  $url1 = str_replace(array("\\",'"'), array("",""), json_encode($instagram->data[0]->permalink));
  $url1 .= "embed/";

  ?>

  // ↓iframeを使い、ブラウザ上に埋め込む。大きさについてはwidth、heightを使って調節
  <iframe src="<?php echo $url1;?>" width="500" height="500" allowtransparency="true"></iframe>
  ```

* ブラウザにインスタの投稿が表示されたら成功。ハッシュタグの最新投稿が出るたびに更新されます

