# 開源詞典安裝簡易指南

開源詞典軟件有「Mdict」、「GoldenDict」、「深藍詞典」和「歐路詞典」等，**移動端**推薦使用「深藍詞典」或「歐路詞典」，**PC端**推薦推薦使用「GoldenDict」或「歐路詞典」，**PC端圖片版詞庫**推薦使用「Mdict」。

## 深藍詞典

![](http://pic.2265.com/upload/2017-3/201731317396986080.jpeg)

1、在[深藍詞典官網](http://www.ssdlsoft.com/bluedict/download/)下載安裝，目前只支持安卓，成功安裝後在手機中的路徑爲 `/sdcard/BlueDict`。

2、顯示生僻字要使用[外部字體](http://www.ssdlsoft.com/bluedict/help/jiqiao/)，推薦下載[Droid Serif字體](http://www.downcc.com/font/323321.html) （或[這裏](http://yang16.com/4813.html)下載），將其改名爲「bluedict.ttf」，然後放入深藍詞典的外部字體路徑 `/sdcard/BlueDict/Fonts` 中。另外顯示國際音標也需要相應的字體，打開深藍詞典，**詞典管理 -> 在線下載 -> 音標字體**，詞典會自動下載音標字體。

![](http://wx2.sinaimg.cn/large/69144085gy1fxfxxdx6hbj20b40jr74s.jpg)

3、以.mdx結尾的是詞庫文件（必須），以.mdd結尾的是詞庫的發音或圖片文件（有些詞庫有，有些則沒有），以.jpg結尾的是封面文件（非必須），這三種文件必須同名。現在把本項目的這些文件下載下來，放入詞庫路徑 `/sdcard/BlueDict/Dicts` 中（可在裏面建文件夾分類文件）。重啓詞典即可使用，如果無顯示，查看詞典是否已啓用。

![](http://www.ssdlsoft.com/d/file/bluedict/help/first/2013-10-25/71f27d38487ba44fdf29058be44fa07e.jpg)

其他幫助說明：

- [如何在手機上安裝使用深藍詞典](https://jingyan.baidu.com/article/597a0643390120312b52431c.html)

- [官方文檔](http://www.ssdlsoft.com/bluedict/help/first/)

## 歐路詞典（移動端）

![](https://www.eudic.net/v4/images/index/en/index_section1.png)

[歐路詞典](https://www.eudic.net/v4/en/app/eudic)樣式簡單，操作方便，無廣告，但是不能自定義字體，不能顯示生僻字，不能顯示自定義的詞典封面，功能比較少，適合喜歡簡單以及初次使用的人羣。

1、在[歐路詞典官網](https://www.eudic.net/v4/en/app/download)下載安裝，歐路詞典支持多種平臺，下面以安卓版爲例，成功安裝後在手機中的路徑爲 `/sdcard/eudb_en` 。

2、將以.mdx和.mdd結尾的兩種文件放入詞庫路徑 `/sdcard/eudb_en` 中，重啓歐路詞典即可使用。

其他幫助說明：

- [歐路詞典擴充詞庫安裝教程](https://jingyan.baidu.com/article/495ba841b46de438b30ede9e.html)
- [iPhone蘋果ios歐路詞典怎麼導入詞庫](https://jingyan.baidu.com/article/fea4511a256077f7bb9125ea.html)
- [PC歐路詞典添加詞庫方法](https://www.cr173.com/html/73989_1.html)

## GoldenDict（PC端）

![](http://www.xiazaiba.com/uploads/preview_img/2012/0224/2012022409411214472.jpg)

[**GoldenDict下載、安裝、使用入門教程[Windows版]**](https://github.com/Dictionaryphile/GoldenDict_zh_manual/blob/master/%E7%BB%86%E8%8A%82%E6%95%99%E7%A8%8B/GoldenDict%20%E4%B8%8B%E8%BD%BD%E3%80%81%E5%AE%89%E8%A3%85%E3%80%81%E4%BD%BF%E7%94%A8%E5%85%A5%E9%97%A8%E6%95%99%E7%A8%8B%5BWindows%20%E7%89%88%5D.md)

**PS：**顯示生僻字要求裝有相應的[字體](https://ctext.org/font-test-page/zh)，參看[如何顯示七萬多漢字](http://www.zdic.net/appendix/f18.htm)。

筆者 `portable/article-style.css` 的內容是

```css
* {
font-family: Times New Roman, 华文中宋, HanaMinB, HanaMinA, Simsun;
}
```

筆者 `portable/qt-style.css` 的內容是

```css
* {
font-family: Times New Roman, "Microsoft Yahei", HanaMinB, HanaMinA, Simsun;
}
```

### mdict（PC端）

[mdict](http://www.mdict.cn/wp/?lang=zh)簡潔方便，特別適合**圖片版**的詞庫。

[如何使用Mdict及配置詞庫](https://jingyan.baidu.com/article/fd8044fac616db5031137a1e.html)。

