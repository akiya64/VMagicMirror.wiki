## Outline of page search

1. Let jekyll to generate JSON for each languages as a part of GitHub pages.
1. This JSON has url, title, and content strip html tag for each pages.
1. `search.js` search JSON by keyword from input, and show hitted pages list.  
1. In English page, search result has only english page by keep the JSON separate for each language. 

Refference this page https://dev-yakuza.posstree.com/jekyll/search-bar/

## Reorganize web site

- To generate for each language json, use jekyll [Collection](http://jekyllrb-ja.github.io/docs/collections/).
  - Add Collection property in `_config.yml`.
  - Moved md files from pages to langs dir.
- For switching language
  - Set `ja` as default in html lang property by `_config.yml`
  - Set `lang: en` in english md file front matter, so English page locale is en.
    - All page was `<html lang="en">`
  - `search.js` can fetch English JSON file from English page.

Probably, current theme presupposes multi language plugin `jekyll-multiple-languages-plugin`.  
It seems best to respond `jekyll-multiple-languages-plugin` in the future.

Ref. [Setting up a Proper Multilingual Site with GitHub Pages and Jekyll – KlaasNotFound – Ramblings about software, design and music.](https://www.klaasnotfound.com/2017/02/16/proper-multilingual-site-with-github-pages-and-jekyll/)

## Style: form and result list 
Using component from [Materialize](https://materializecss.com/) that based current theme.  
And add some custom SCSS files.

## Like API
URL is `/api/en/search-source.json`, but load static json.  

search-source.json 
```
[
  { 
    url: "http://localhost:4000/en/changelog",
    title: "Change Log",
    content: "JapaneseChange Log  v2.0 ... Publish on BOOTH  "
  },
  { 
    url: "http://localhost:4000/en/contact"
    title: "Contact"
    content: "JapaneseContactWelcome f ... edback for VMagicMirror"
  }
 ...
]
```

## Other improvement
- Gathering one css file.
- Title tag.
- Add favicon.
- Fix twitter card meta tag position.
- Fix logo image and booth banner overflow at mobile view.

## Local Eviroment
Add makeshift `docker-compose.yml`, only build and show web site on local.  

1. Setup [Docker](https://www.docker.com/).
3. Move dir to `/VMagicMirror/docs`.
2. `docker-compose up -d`.
3. Access `http://localhost/`
4. Rebuild page is `docker exec local_jekyll jekyll build`
5. Reload `http://localhost/`, it is not autoreload.
6. Stop docker containers, exec `docker-compose down` or `docker-compose stop`.

jekyll/jekyll:pages image can not exec `jekyll serve` by webrick error.

## If you want to remove search form
