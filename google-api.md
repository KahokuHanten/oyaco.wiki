・google customer searchの使い方

１．検索

``results = GoogleCustomSearchApi.search("検索文字")``

２．データ取得

`results.items.each do |item|`

  `puts item["title"]`


  `puts item["link"]`

`end`


`#表示時に3件などする場合はeachのように書けば、おそらく上手くいくと思います。`

`# results.items.first(3).each do |item|`


`#上記でダメな場合は、count変数を作成して3回eachを実行し、3回終了したときにbreakして下さい。`

・リンク

[google 本家サイト](https://developers.google.com/custom-search/json-api/v1/reference/cse/list#response)

[仕様gemについて](https://github.com/wiseleyb/google_custom_search_api)