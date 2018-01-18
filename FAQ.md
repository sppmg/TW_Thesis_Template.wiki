<!-- # FAQ 問答集 -->

這裡為頻繁更新的 FAQ ，日後再整合進教學文件。

## 修改 \cref 的附加文字成 Fig ，並且均大寫
將下面這行放到 **main.tex 的導言區**。
```
\crefname{figure}{Fig}{Figs} 
\Crefname{figure}{Fig}{Figs} 
```
其參數分別是 {類型}{單數}{複數} ，\crefname 設定文內（小寫）文字，\Crefname 設定行首（大寫）文字。
文內律使用 \cref{labal} 附加 \crefname，\Cref{labal} 附加 \Crefname 。

## 書脊(book spine)呢？怎麼沒有做？
主要是這方面各校周圍的影印店應該都可以幫你弄好。:D 而且書脊是否好看還牽涉到書本厚度。所以這方面除非學校硬性規定（如台大），不然我是不做的。我沒做而你又想自製書脊的話請參考台大版 (NTU_patch) 的 bookspine.tex 。


## 如何做到點一下圖片就開啟 Origin 檔？
首先在 Origin 中，將所選圖片按另存(Save as)成 Graph(.ogg) 格式。這裡假設匯出成 OriginGraph.ogg

接著按匯出圖檔(Export graph)。這裡假設匯出成 OriginGraph.eps

請導言區增加 attachfile2 套件（也有其它方法，但多不可用於 XeLaTeX ，Debian user 可由apt安裝 texlive-generic-extra ）
```
\usepackage{attachfile2}
```
於內文放置處使用
```
\textattachfile{OriginGraph.ogg}{\includegraphics{OriginGraph.eps}}
```

這樣就可以了。於 pdf viewer 中可能要點兩下，視軟體而定。也有部份軟體是無法開啟或是開啟錯誤。

測試成功：

- PDF-XChangeViewerPortable_2.5.318.1 on Win XP

測試可開但會有錯：

- EvincePortable_2.32.0-145_Rev_2 on Win XP

詢問是否下載檔案：Firefox

參考資料：

[介紹附檔、外連檔等方法](https://ubuntuforums.org/showthread.php?t=1531595)

[js 法，須PDFLaTeX](http://tex.stackexchange.com/questions/230581/how-do-i-make-an-attached-non-pdf-file-display-like-a-link)

[須PDFLaTeX](http://tex.stackexchange.com/questions/17926/how-do-i-make-an-attached-file-display-like-a-link?rq=1)

[使用 navigator，但僅能開啟內嵌PDF檔](http://tex.stackexchange.com/questions/19025/embed-link-to-an-embedded-file?rq=1)

## 如何印成單面？

Class 選項添加 oneside 即可。如下所示：
```
\documentclass[oneside]{NCU_thesis}
```
會將所有頁面當右頁。左頁頁眉的章題直接省去不印。

*注意！僅須修改當前編譯檔案即可，不須每個檔都改。*


## 如何去除文獻的網址連結？
自動抓取文獻資訊可能會包含網址資訊。若要簡單去除可以在導言區加上
```
\ExecuteBibliographyOptions{url=false}
```
(The url field of @online entries is always printed.)

或是用顯示格式強制去除
```
\DeclareFieldFormat{url}{}
```
類似的選項如 ISBN 切換，請見 biblatex 手冊 3.1.2.2 Style-specific

其餘資料可參考 http://tex.stackexchange.com/q/26318/111676 (含BiBTeX處理方法)
