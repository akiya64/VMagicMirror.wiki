## Outline of page search

1. Let jekyll to generate JSON for each languages as a part of GitHub pages.
1. This JSON has url, title, and content strip html tag of all page.
1. `search.js` search in JSON by keyword from input, and show hitted pages list.  
1. In English page, search result has only english page by keep the JSON separate for each language. 

Refference this page https://dev-yakuza.posstree.com/jekyll/search-bar/

## Reorganize web site

- To generate for each language json, use jekyll [Collection](http://jekyllrb-ja.github.io/docs/collections/).
  - Add Collection property in `_config.yml`.
  - Moved md files from pages to langs dir.
- For switching language
  - Set `ja` as default in html lang property by `_config.yml`
  - Set `lang: en` in english md files front matter, so English page locale is en.
    - All page was `<html lang="en">`
  - `search.js` fetch English JSON file from English page.

Probably, current theme presupposes multi language plugin `jekyll-multiple-languages-plugin`.  
It seems best to respond `jekyll-multiple-languages-plugin` in the future.

Ref. [Setting up a Proper Multilingual Site with GitHub Pages and Jekyll – KlaasNotFound – Ramblings about software, design and music.](https://www.klaasnotfound.com/2017/02/16/proper-multilingual-site-with-github-pages-and-jekyll/)

## Style: form and result list 
Using component from [Materialize](https://materializecss.com/) that based current theme.  
And add some custom SCSS files.

Substitute content editable property for input tag for search form, because can not cancel Materialize effect for focus input tag.  

## Like API
URL is `/api/en/search-source.json`, but load static json not REST API.  

search-source.json 
```
[
  { 
    url: "/en/changelog",
    title: "Change Log",
    content: "Change Log  v2.0 ... Publish on BOOTH  "
  },
  { 
    url: "/en/contact"
    title: "Contact"
    content: "ContactWelcome f ... edback for VMagicMirror"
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

### Wontfix
1. JSON content under `/tips` is md file raw text, not covert html and strip html tags.  
1. At local, links written in `_japanese/docs.md` is converted `VMagicMirror/docs/docs/window` however correct link is `VMagicMirror/docs/window`.

I can't solve these problem, I have no idea what the cause is.  

## Local Eviroment
Add makeshift `docker-compose.yml`.

1. Setup [Docker Desktop](https://www.docker.com/).
1. Running Docker.
1. Move dir to `/VMagicMirror/docs`.
1. `docker-compose up -d`.
1. Access `http://localhost:4000/VMagicMirror`.
1. Stop docker containers, exec `docker-compose stop`.

On Windows, file change detection and auto rebuild does not work.  
Need to exec `docker compose stop` and `docker compose up -d`, change source file each time.  
It seems jekyll core or jekyll docker image bug.  