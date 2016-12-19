# 無腦手冊

我知道很多人拿來就直接用，所以這是給他們看的最簡易說明。

## 建議的 LaTeX 編輯器

擇一選用。

打字用，只要是純文字編輯器即可。但建議用 LaTeX 專用編輯器較方便，可以省去記指令的功夫。以下是推薦列表。
1. [Kile](http://kile.sourceforge.net/) , KDE 環境下的軟體，Linux 使用者推薦使用，Windows 安裝較麻煩。
2. [TeXstudio](http://www.texstudio.org/) , 持續更新，但比 kile 少去即時文字補完，Linux / Mac / Windows 均有。
(若須選擇文字編碼，請使用UTF-8，通常 LaTeX 專用編輯器已經預設使用了。請勿用微軟產品，有 BOM 問題。)

## 建議的 TeX 發行版 - 包山包海 TeX 大補帖

擇一選用。
- [TeX Live](https://www.tug.org/texlive/) , Linux / Mac / Windows 均有。
- [MiKTeX](https://miktex.org/) , 僅 Windows 可用。能編譯時自動下載所須 TeX 套件。（會跳出視窗詢問是否安裝，請直接勾左下角方塊讓他不再詢問，否則你會很煩。）


## 所須 LaTeX 編譯程式

通常發行版已內附。

| 程式名   | 說明            |
| -------- | --------------- |
| xelatex  | 必要，不可替換。|
| biber    | 預設使用的文獻資料庫(.bib)編排程式，可改用傳統BibTeX，但須修改 main.tex |
| latexmk  | 非必要，自動處理編譯次數（LaTeX 編譯須多次執行才能完檔）|


## 產生 PDF 檔 - 編譯流程

樣版中的各檔案(.tex)為樹狀結構，最上層為 main.tex ，其下是各章子檔。

樣板中只要是 \documentclass 起始的檔案都可以直接編譯（大部分的 *.tex 都是）。
**要產生完整的 PDF 文件請編譯 main.tex 。**
僅產生單一檔案可編譯單一章節子檔(eg, chapter_introduction.tex)。僅編譯子檔可縮短編譯時間，用於檢視修改結果。

## 其他

建議至少花15分鐘快速瀏覽過教學。不懂沒關係，至少知道 LaTeX 有哪些功能、要到哪裡找。瀏覽一遍只要15分鐘，不知道好用功能可以浪費你好幾天還會出錯。
**（學弟妹們！不要再手打圖表編號了啊!!）**
