# CSS
  ## 構造

  * スペースではなくインデントを使う
  * セクション間は2行あける
  * セレクター1つにつき1行
  * ブロックは改行する
  * 中括弧はセレクターからスペースをあけて始める
  * 中括弧は左寄せで閉じる
  * 例

    * いい例
      ```
      #selector-1,
      #selector-2,
      #selector-3 {
          background: #fff;
          color: #000;
      }
      ```
    * 悪い例
      ```
      #selector-1, #selector-2, #selector-3 {
          background: #fff;
          color: #000;
          }
      
      #selector-1 { background: #fff; color: #000; }
      ```

  ## セレクター

  * ケバブケースで小文字
  * 理解しやすい命名
  * 属性セレクターにはダブルクォーテーションを使う
  * 必要以上に細かくセレクターを指定指定しない（`div.container` -> `.container`）
  * 例

    * いい例
      ```
      #comment-form {
          margin: 1em 0;
      }
      
      input[type="text"] {
          line-height: 1.1;
      }
      ```
    * 悪い例
      ```
      #commentForm { /* Avoid camelcase. */
          margin: 0;
      }
      
      #comment_form { /* Avoid underscores. */
          margin: 0;
      }
      
      div#comment_form { /* Avoid over-qualification. */
          margin: 0;
      }
      
      #c1-xr { /* What is a c1-xr?! Use a better name. */
          margin: 0;
      }
      
      input[type=text] { /* Should be [type="text"] */
          line-height: 110% /* Also doubly incorrect */
      }
      ```

# 参考文献
  * [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/#language-specific-standards)