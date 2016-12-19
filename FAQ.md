# FAQ 問答集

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

