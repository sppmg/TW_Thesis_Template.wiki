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