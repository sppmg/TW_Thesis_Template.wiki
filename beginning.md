# 初級手冊
想要詳細了解如何使用樣板？

## 檔案列表及功用
<!-- 建立工具： http://www.tablesgenerator.com/markdown_tables# -->
| 檔案                 | 說明           | 細說                                                                                                                                                                                                 |
|----------------------|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| codes/               | 程式檔目錄     | 用來存放程式碼。（cls 已限定 listing 搜尋路徑於此，不可放在根目錄）                                                                                                                                  |
| figures/             | 圖檔目錄       | 用來存放論文中的圖片。亦可直接存在根目錄，但可能顯得凌亂。                                                                                                                                           |
| *_thesis.cls         | 類型檔         | 定義各校風格與載入基本套件。cls 檔可鏈式載入，因此各 cls 檔可能僅僅是作為實際作用的 cls 的連結(如 NCU_thesis.cls )或是在實際作用的 cls 前後做附加設定(如 NTU_thesis.cls )。                          |
| sppmgTools.sty       | sppmg套件      | sppmg 提供的工具，可於各樣板間共用，因此另外獨立於cls。（請置於主檔同目錄或 TeX 之套件搜尋路徑中）                                                                                                   |
| sppmgTools.cwl       | sppmg套件      | sppmg提供工具的指令形式，用於編輯器「指令自動完成」之功能，請自行確認編輯器如何載入。                                                                                                                |
| main.tex             | 主檔案         | 檔案用於定義各子檔（章節）順序。欲生成整份文件請編譯此檔。                                                                                                                                           |
| config.tex           | 個人資訊設定檔 | 論文題目、文件風格等設定。                                                                                                                                                                           |
| macros_preamble.tex  | 共用導言檔     | 將你要放在各個檔案導言區的指令置於此檔。此檔將由.cls檔讀入，子文件中不須再引入。**不過因 hyperref 與 cleveref 兩套件在之後才載入，所以要與此兩套件相關、須要置於其後的設定請放到 main.tex 導言區。** |
| macros_document.tex  | 共用文內設定   | 有些指令必須置於文內（\begin{document}內），如設定字體大小的 \fontsize 指令。這類型指令可置於此檔保持各子檔整潔以及避免漏放指令。（這個檔案會自動載入於\begin{document}之後）                        |
| titlepage*.tex       | 書名頁/封面    | 中央格式一樣，因此電子檔僅使用一張。（英文版有兩種封面，但如非必要建議僅用中文封面）有些學校封面與書名頁設定不同時 titlepage.tex 用於內頁書名頁。                                                    |
| cover.tex            | 封面           | 當學校封面與書名頁設定不同時才會加，此時 cover.tex 為書皮封面。                                                                                                                                      |
| acknowledgements.tex | 誌謝           | 可不加，自行於 main.tex 註解掉。                                                                                                                                                                     |
| abbreviation.tex     | 符號表         | 這裡簡單的以表格列出，亦可透過套件方便的生成，見教學檔。                                                                                                                                             |
| abstract_*.tex       | 各語系摘要     | 格式同章節，限定章標題為「摘要」(zh)與「Abstract」(en)，因為會依此加上文件資訊（依各校規定而不同）。                                                                                                 |
| chapter_*.tex        | 各章節         | 通常一章就一個檔。當然你可以再細分成更小的section子檔。有些人會將chapter放在獨立目錄中，但以我的經驗，在搭配standalone等套件做子檔單獨編譯的情況下容易搞混相對路徑，所以我都放一起。                 |
| appendix_*.tex       | 各附錄         | 格式同章節                                                                                                                                                                                           |
| letter_*.pdf         | 各校須附文件   | 不附加直接刪除即可，可不註解。若這裡沒有請自己去學校下載。                                                                                                                                           |
| *.sh / *.bat         | 可執行指令檔   | 作為自動化工具來處理合併問題，如台大論文(NTU)須合併中央版。須要 BASH(Linux/Mac?) / Busybox(Windows)。                                                                                                |

## 設定 config.tex
config.tex 中允許使用「@」字元，僅設定變數與 bool 值（{true}/{false}）。
下面分別是(語系)變數與是否發佈之 bool：
```
\def\lang{zh} % zh/en/{}
\setboolean{publish}{false} % {true}/{false}
```
請直接修改{}內的文字。後方註解%會註明接受的設定值，**注意有分大小寫**。



### 變數名稱定義 zh/en
凡是結尾有「Zh」表示輸入中文資訊（如： titleZh ）。
凡是結尾有「En」表示輸入英文資訊（如： titleEn ）。

若有如
```
\def\title{\titleZh}
```
表示主設定（標題）使用中文版。

### 編譯設定

| 項目                    | 說明       |
| ----------------------- | ---------- |
| \setboolean{publish}    | true 會隱藏編輯中的標記（其實就隱藏 todonotes 的註解） |
| \lang{zh}               | 設定語系，會影響文件成為中、英文風格。 |
| \setboolean{disableChinese} | 完全停用中文。給無中文字體的使用者用的（英文版預設為 true ，怕無中文字體者編譯出問題）。一般即使是英文論文，封面也會包含中文。（NCU 的英文版的 main.tex 依此設定隱藏中文相關頁面。但其實不隱藏未必出問題，可能只是中文字處為空白而已） |
| \titlepageLang{zh}      | NCU 的英文版獨有。可選擇使用中文封面或是英文封面。不過校方沒規定英文封面，個人建議用中文即可。 |
| \synctex=1 | 啟用SyncTeX ，可由 PDF 跳至 LaTeX 原始碼相應位置。見教學。 |

### 個資設定

設置如系所(\dep)、題目(\title)等資訊。註解已經寫的很清楚了，也有預設值可供參考，這裡不贅述。

共同指導教授目前預設最多兩個(\sprofi , \sprofii)，更多請進 titlepage.tex 手動增加（部份學校摘要也須要列表的話請進 .cls 找尋「摘要」部份修改。）若少於兩個直接留白{} 即可。

### 文件設定

| 項目                    | 說明       |
| ----------------------- | ---------- |
| \OS{linux}              | 設定作業系統，已使用 ifplatform 套件自動判斷，但須於編譯指令加入 -shell-escape 參數，否則只能判斷是否為 Windows。（簡而言之，Windows 使用者可不改，Linux 使用者已預設，Mac 使用者目前不支援 XD）這選項僅影響自動字型選擇。 |
| \mainfont               | 主要(英文)字體，一般使用羅馬體。 |
| \sansfont               | 非襯線(英文)字體 |
| \monofont               | 等寬(英文)字體，用於程式碼 |
| \CJKmainfont            | 主要中日韓字體，建議使用明、宋體。 |
| \CJKsansfont            | 我預設為楷體。 |
| \CJKmonofont            | 預設同 \CJKmainfont |
| \setboolean{pdfLinkBoxDisplay} | 是否於連結處加上色框？此框僅於電子檔顯示，不會印出。（框的資訊是紀錄在 pdf 中，即使不加框，有些 pdf 閱讀器也可以自行加標記。）|
| \fakeBoldFactor{2}      | 假粗體粗度。 有些字型將粗體另外設計成獨立字型檔，LaTeX 可以將粗體指定成那個粗體字檔。不過此樣板預設僅採用一種字型檔，因此粗體是透過軟體加粗線條，稱為假粗體。|


### 風格設定

風格基本上照預設即可，頂多就基礎字體大小 (\baseFontSize) 與行距 (\baseLineStretch) 須要調整。
預設中文字體大小 14pt ，行距 1.5x 。
預設英文字體大小 12pt ，行距 1.3x 。
（台大「建議」中文 12 號，個人認為可以不甩，就說「我看不到啊！」 :D ）

| 文獻列表風格             | 說明       |
| ----------------------- | ---------- |
| \setboolean{bibStyleNameYear} | 是否使用姓名、年份排序文獻列表。預設(false)使用文獻於文章中出現次序排。 |

| 目錄及章節風格           | 說明       |
| ----------------------- | ---------- |
| \secNumDepth{4}           | 章節標題給予數字標號的深度, \paragraph == 4。超出的章節不標號。
| \tocDepth{2}              | 目錄顯示層級，\subsection == 2。超出的章節不顯示於目錄。 |
| \tocStyleAlign{0}         | 目錄對齊風格，見教學示例。 |
| \tocStyleChapter{1}       | 目錄條目風格，見教學示例。 |
| \titleStyle{0}            | 章節標題風格，影響 \subsubsection 以下的章節級，見教學示例。 |
| \indentBlockSSS{0mm}      | \subsubsection 縮排寬度，僅用於儲存數值。見教學說明。 |
| \indentBlockPar{0mm}      | \paragraph 縮排寬度。 |
| \indentBlockSPar{0mm}     | \subparagraph 縮排寬度。 |


| 字體大小風格及行距        | 說明       |
| ----------------------- | ---------- |
| 基礎文字 | 會影響整份文件 |
| \baseFontSize{14pt}       | 字體大小，中文預設14pt，英文12pt。|
| \baseLineStretch{1.5}     | 行距，中文預設1.5，英文1.3。 |
| 文獻列表 |
| \bibFontStyle{\small} | 使用 LaTeX 指令，可設風格樣式，如粗體。|
| \bibLineStretch{1.2} |
| 表格 |
| \floatFontStyle{\small} | 使用 LaTeX 指令，可設風格樣式，如粗體。|
| \tableLineStretch{1.2}
| 圖表說明 |
| \captionFontStyle{\small} | 使用 LaTeX 指令，可設風格樣式，如粗體。|
| \subcaptionFontStyle{\footnotesize} | 用於子圖表的說明文。
| \captionLineStretch{1.2} 
| 頁頂頁足 |
| \pageHeaderStyle{\sffamily\itshape\footnotesize} | 使用 LaTeX 指令，可設風格樣式，如粗體。|
| \pageFooterStyle{\sffamily\footnotesize}| 使用 LaTeX 指令，可設風格樣式，如粗體。|

| 章節標題風格             | 說明       |
| ----------------------- | ---------- |
| \abstractHeaderStyle{\sffamily\Large} | 摘要之文件資訊風格 |
| \chapterTitleNumStyle{\sffamily\LARGE\bfseries} | 僅作用於英文版的 「Chapter 1」 文字。 |
| \chapterTitleStyle{\sffamily\huge\bfseries} | \chapter 標題風格 |
| \sectionTitleStyle{\sffamily\Large\bfseries} | \section 標題風格 |
| \subsectionTitleStyle{\sffamily\large\bfseries} | \subsection 標題風格 |
| \subsubsectionTitleStyle{\sffamily\normalsize\bfseries} | \subsubsection 標題風格 |
| \paragraphTitleStyle{\sffamily\normalsize\bfseries} | \paragraph 標題風格 |
| \subparagraphTitleStyle{\sffamily\normalsize\bfseries} | \subparagraph 標題風格 |

由於我設定 CJK sans font 使用楷體，所以章節 \sffamily 將使用楷體與無襯線英文。若你不喜歡無襯線英文但要保留楷體，可以將 \sffamily 改為
```
\rmfamily\CJKfamily{sf}
```
就可以混合楷體與羅馬體英文


## 加入套件及導言區

如果你要用樣板沒載入的套件，可於下表位置載入

| 位置                     | 指令                   | 時機 |
| ----------------------- | ----------------------- | --- |
| macros_preamble.tex     | \RequirePackage{pkg}    | 多檔共用套件 |
| main.tex 導言區          | \usepackage{pkg}       | 多檔共用套件，但套件須要載入於 hyperref 與 cleveref 兩套件之後。 |
| 各子檔導言區             | \usepackage{pkg}        | 套件僅單檔使用 |

(導言區： \documentclass{} 與 \begin{document} 之間 )

## sppmg 工具解說 (sppmgTool.sty)
我在寫作以及製作樣板過程中弄了幾個簡便的指令，因為他們可以獨立於此樣板運作（以及因須求時常更動），所以我分離出來成為單一套件。這裡說明各指令功能、用法，日後會併入教學。

### 快速插入單圖

完整語法如下
```
\fig[scalefactor][fig:label][!htb]{path}[caption][short caption]
```
各參數中，只有 {path} 是必要的（當然囉！），其餘可略。所以最簡單形式就是：
```
\fig{path}
```
但一串方括號[]僅能由後方開始省略。如下兩種用法：
```
\fig[scalefactor]{path}[caption]
\fig[scalefactor][fig:label]{path}[caption]
```
如果要跳過中間的 labal ，僅設定圖的位置的話，請加上一個空括號。
```
\fig[scalefactor][][!htb]{path}
```
當 labal 省略或是空括號時，將自動設定為fig:filename.ext （就是檔名前加fig:啦）

### 圓圈文字

將文字外面加上圈圈
```
\circhar{c}
```

### 將文字放置本頁任意位置

```
\placetextbox{x(mm)}{y(mm)}{text}
```
原本是拿來做自動填單的。
會在紙張座標 (x,y) 的位置貼上文字，文字塊的中心對準 (x,y) 。座標原點 (0,0) 位於紙的左下角。 x,y 單位是 mm （{}內單純填數字，不可加單位）。 建議在調整位置時，在 \documentclass 選項加上 colorgrid，這樣會顯示一個彩色網格，便於對齊位置。

### 調整文字大小、行距

```
\fs{fontsize}
\fs{fontsize}[baselineskip]
\fs{fontsize}[baselinestretch]
```
其實就是 \fontsize{fontsize}[baselineskip] 的精簡版。 使用後會影響其後的字體大小與行距。不過僅影響同區域的文字，表格、圖表說明或其他檔案均不受影響。

當第二個參數小於第一個參數時，將改為設定行距倍數。因此以下兩者是等效的：
```
\fs{14}[25.2]
\fs{14}[1.5]
```
25.2pt = 14pt * 1.2x * 1.5x （1 倍行高為 1.2倍字體高）

### 顯示當前使用字體

Debug 用。
文章中插入 \showfont 就會插入一個表格顯示當前字體資訊。


## patch 版樣板之 build 工具解說

大多學校的論文差異有限，於是為了維護方便（懶惰），我只附上與中央版有差異的檔案，使用前要覆蓋至中央版 (NCU_zh / NCU_en) 。（只要是 _patch 結尾的如：台大、交大版都是這種處理方式）

不過相信大家跟我一樣懶，最好能夠點一下就完成，所以我又做了個建立工具 build.sh ，只要執行他就可以建立一個完整的樣板。（他除了複製檔案外，也會進行中英文版本的細部設定。）

### Linux / Mac 使用方法
以台大 (NTU) 為例，你會看到 NTU_patch 下有 **build.sh**。

因為 Linux 下已經有 BASH ，所以直接在終端機執行以下指令即可。 Mac 應該也有，所以處理方式一樣。
```
bash build.sh
```
執行後會先問你要中文還是英文。假設你輸入 en 你就會在樣板包的根目錄看到完整的樣板 NTU_en 。

（因為 Linux 使用者「可能」比較少直接點檔案執行，所以我目前在 build.sh 結束時不做暫停。如果你用視窗模式執行可能後續訊息會一閃而過，不過基本上可以不理。）


### Windows 使用方法
同樣以台大 (NTU) 為例，你會看到 NTU_patch 下有 **build.bat**。

因為 Windows (現在還)沒有 BASH ，所以我使用 busybox.exe (位於 /tools 下) 來執行 build.sh 。而你要做的就只是點 build.bat 執行即可。

執行後會先問你要中文還是英文。假設你輸入 en 你就會在樣板包的根目錄看到完整的樣板 NTU_en 。
