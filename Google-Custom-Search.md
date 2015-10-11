## Google Customer Searchの使い方

１．検索

``results = GoogleCustomSearchApi.search("検索文字")``

２．データ取得

    results.items.each do |item|
        puts item["title"]
        puts item["link"]
    end

3件のみ表示する場合

`results.items.first(3).each do |item|`

上記でダメな場合は、count変数を作成して3回eachを実行し、
3回目が終了したときにbreakして下さい。

## 参考

- [google 本家サイト](https://developers.google.com/custom-search/json-api/v1/reference/cse/list#response)
- [使用gemについて](https://github.com/wiseleyb/google_custom_search_api)
- http://ryutamaki.hatenablog.com/entry/2014/01/18/171640
