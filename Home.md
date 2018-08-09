# 詞典安裝簡易指南

## 移動端

目前可以在移動端使用開源詞典的軟件有「mdict」、「GoldenDict」、「深藍詞典」和「歐路詞典」等，從使用便利的角度推薦使用「深藍詞典」和「歐路詞典」。

### 深藍詞典

![](https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1533838146881&di=e312f0fe724f16a27d0e89229b6bc114&imgtype=jpg&src=http%3A%2F%2Fpic.2265.com%2Fupload%2F2017-3%2F201731317396118200.jpeg) ![](http://pcj4g4ziw.bkt.clouddn.com/image/appendix5.1/%E6%B7%B1%E8%93%9D%E8%AF%8D%E5%85%B8.jpg)

[深藍詞典官方網站](http://www.ssdlsoft.com/bluedict/)，深藍詞典可以安裝外掛字體以顯示生僻字，也可以自行設置字體樣式，可以顯示自定義的詞典圖片，功能多樣，但有廣告，操作稍微複雜，適合喜歡各種自定義的人羣。

1、在[這裏](http://www.ssdlsoft.com/bluedict/download/)下載深藍詞典最新的安裝包，目前只支持安卓機，成功安裝後在手機中的路徑爲「/sdcard/BlueDict」。

2、爲了能夠顯示生僻字要使用[外掛字體](http://www.ssdlsoft.com/bluedict/help/jiqiao/)，在官方給的[網盤](https://pan.baidu.com/s/1slIAxAX)中，推薦下載「不明體支持EXT-B......」，將其改名爲「bluedict.ttf」，然後放入該詞典的外部字體路徑「/sdcard/BlueDict/Fonts」中。另外要注意的是，對於外文詞典以及本項目的詞典，國際音標顯示也需要相應的字體，打開深藍詞典，詞典管理 -> 在線下載 -> 音標字體，詞典會自動下載相應的字體。

![](http://pcj4g4ziw.bkt.clouddn.com/image/wiki/NaamBaakDict/深蓝词典路径.jpg)

3、詞庫文件一般包含兩種類型：以.mdx結尾的文件是詞庫的數據文件（必須），以.mdd結尾的文件是詞庫的發音文件（有些詞庫有，有些則沒有），而對於深藍詞典，它還能識別以.jpg結尾的圖片文件（非必須），以此作爲詞庫封面，這三種文件必須同名。現在把本項目的文件下載下來，把.mdx .mdd .jpg三種文件放入該詞典的詞庫路徑「/sdcard/BlueDict/Dicts」中（可在裏面建文件夾分類詞庫文件）。

重新打開深藍詞典即可使用，如果沒有顯示，查看詞典是否已經啓用。

![](http://www.ssdlsoft.com/d/file/bluedict/help/first/2013-10-25/71f27d38487ba44fdf29058be44fa07e.jpg)

如果安裝擴充詞庫的過程還是不清楚也可以參看[這裏](https://jingyan.baidu.com/article/597a0643390120312b52431c.html)。更多操作說明請看[官方文檔](http://www.ssdlsoft.com/bluedict/help/first/)。

### 移動端歐路詞典

![](https://www.eudic.net/v4/images/index/en/index_section1.png)

[歐路詞典官方網站](https://www.eudic.net/v4/en/app/eudic)，歐路詞典樣式簡單，操作方便，無廣告，但是不能自定義字體文件，不能顯示生僻字，不能顯示自定義的詞典圖片，功能比較少，適合喜歡簡單以及初次使用的人羣。

1、在[這裏](https://www.eudic.net/v4/en/app/download)下載歐路詞典最新的安裝包，歐路詞典支持多種平臺，下面以安卓版爲例，成功安裝後在手機中的路徑爲「/sdcard/eudb_en」。

2、將.mdx .mdd兩種文件放入該詞典的詞庫路徑「/sdcard/eudb_en」中，重啓歐路詞典即可使用。

![](http://oyh64ik7j.bkt.clouddn.com/文件.png) ![](http://pcj4g4ziw.bkt.clouddn.com/image/appendix5.1/%E6%AC%A7%E8%B7%AF%E8%AF%8D%E5%85%B8.jpg)

如果安裝擴充詞庫的過程還是不清楚也可以參看[這裏](https://jingyan.baidu.com/article/495ba841b46de438b30ede9e.html)，IOS端的使用方法類似，參看[這裏](https://jingyan.baidu.com/article/fea4511a256077f7bb9125ea.html)。

## PC端

### GoldenDict

![](http://www.xiazaiba.com/uploads/preview_img/2012/0224/2012022409411214472.jpg)

GoldenDict下載和使用方法見[這裏](https://github.com/Dictionaryphile/GoldenDict_zh_manual/blob/master/%E7%BB%86%E8%8A%82%E6%95%99%E7%A8%8B/GoldenDict%20%E4%B8%8B%E8%BD%BD%E3%80%81%E5%AE%89%E8%A3%85%E3%80%81%E4%BD%BF%E7%94%A8%E5%85%A5%E9%97%A8%E6%95%99%E7%A8%8B%5BWindows%20%E7%89%88%5D.md)。

PS：生僻字的顯示要求電腦安裝有相應的字體，例如[日本花園明朝體](http://fonts.mobanwang.com/201105/9880.html)與[宋體-方正超大字符集](http://www.sozi.cn/ziti/201009062259.html)，參看[如何顯示七萬多漢字](http://www.zdic.net/appendix/f18.htm)。

我「portable/article-style.css」的內容是

```css
* {
font-family: Times New Roman, 华文中宋, HanaMinB, HanaMinA, Simsun;
}
```

我「portable/qt-style.css」的內容是

```css
* {
font-family: Times New Roman, "Microsoft Yahei", HanaMinB, HanaMinA, Simsun;
}
```

### PC端歐路詞典

![](https://www.eudic.net/v4/images/index/en/en_top_image2.png)

PC端歐路詞典安裝擴充詞庫的過程參看[這裏](https://www.cr173.com/html/73989_1.html)

### mdict

[mdict官方網站](http://www.mdict.cn/wp/?lang=zh)，mdict簡潔方便，特別適合圖片版的詞庫。

mdict安裝擴充詞庫的過程參看[這裏](https://jingyan.baidu.com/article/fd8044fac616db5031137a1e.html)。

附贈廣州話正音字典圖片版下載：[廣州話正音字典](https://www.pdawiki.com/forum/forum.php?mod=viewthread&tid=24908&extra=)

