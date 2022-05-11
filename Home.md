## /docs の開発について

### ローカル実行環境

#### Docker
2022年5月10日現在  
Docker `jekyll/jekyll` イメージは ver 4.2.0 なら、一応うごく。ファイル監視＆自動ビルドは効かない。

v4.2.2 以降、Ruby 3.x 系のイメージがベースとなり、Ruby本体（開発キット？）に Webrick が同梱されなくなった。  
Issue が立っているが未解決のままみたい。 https://github.com/envygeeks/jekyll-docker/issues

#### ネイティブの Ruby 環境を使う

Webrick Gem を足せば、`bundle exec jekyll serve` で動く。

### 構成

* ジェネレータ : [Jekyll](http://jekyllrb-ja.github.io/)
  * テンプレート言語 : [Liquid template language](https://shopify.github.io/liquid/)
* CSS FW： [Materialize](https://materializecss.com/)