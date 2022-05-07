## /docs の開発について

### ローカル実行環境

#### Docker
2022年5月1日現在  
Docker `jekyll/jekyll` イメージは ver 4.2.0 を使うといけるかも。

v4.2.2 以降、Ruby 3.x 系のイメージがベースとなり、Ruby本体（開発キット？）に Webrick が同梱されなくなった仕様変更に追随できていない。

#### ネイティブの Ruby 環境を使う

Webrick Gem を足せば、`bundle exec jekyll serve` で動く。

### 構成

* ジェネレータ : [Jekyll](http://jekyllrb-ja.github.io/)
  * テンプレート言語 : [Liquid template language](https://shopify.github.io/liquid/)
* CSS FW： [Materialize](https://materializecss.com/)