<p align="center">
    <em>Zotero本地劃詞翻譯插件</em><br>
</p>

<p align="center">
    <sub>
        <a href="README.md">簡體中文</a> &middot;
        <b href="README.zh-traditional.md">繁體中文</b> 
    </sub>
</p>

<p align="center">
    <a href="https://github.com/HocfaiSun/Local-Translation-For-Zotero/releases"><img src="https://img.shields.io/badge/下載%20Zotero%20插件-111111?style=for-the-badge" alt="下載Zotero插件 (64-bit)" height="36"></a>
</p>

`Zotero本地劃詞翻譯`插件是基於本地部署開源模型而開發的插件，可實現Zotero閱讀器的劃詞本地翻譯功能，無需聯網，翻譯品質高，完全免費。在安裝該插件之前，可先了解以下內容。 

## 更新日誌

【2027.01.01】Local Translation現已全新升級為Local Translation Pro (1.2.10)並已適配 Zotero 11.0.1。主要新增以下內容：

- 重新設計了插件圖標，看起來更美觀。
<p align="center">
  <img src="docs/icon3.png" width="160" alt=""><br>
  <sub>Local Translation Pro 圖標</sub>
</p>

* 新增音標功能，當選取單個詞彙時會顯示音標。
<p align="center">
  <img src="docs/word_translate.png" width="660" alt=""><br>
  <sub>新增單個詞彙顯示音標功能</sub>
</p>

<p align="center">
  <img src="docs/sentence_translate.png" width="660" alt=""><br>
  <sub>整句/整段翻譯</sub>
</p>

- 新增模型庫，如果已安裝PaperDuet，在初次安裝插件時會自動識別PaperDuet已部署的翻譯模型，無需設定，可直接使用；如果未安裝PaperDuet，則可以在模型庫按需下載模型，便可使用模型進行翻譯。此外，可以自由在PaperDuet模型和模型庫已下載模型間切換。

<p align="center">
  <img src="docs/model_setting.png" width="660" alt=""><br>
  <sub>模型庫/模型切換功能</sub>
</p>

## PaperDuet是什麼？

**PaperDuet**是一款由[**KalenHwei**](https://github.com/KalenHwei)開發的能保留格式的輕量級論文鏡像AI翻譯器，集成了6款開源AI翻譯模型，可以按需下載並在本地進行部署，文獻的翻譯過程都在本地進行，無須擔心隱私洩露等問題。同時，該軟件也提供了在線API接入功能，用戶可按需選擇。該翻譯器無需註冊，安裝即用。PaperDuet的作者不斷增加新功能中，強烈建議大家安裝。

訪問PaperDuet官網以獲取更多信息：[paperduet.com](https://paperduet.com)

<p align="center">
    <img src="docs/icon.png" width="160" alt="PaperDuet圖標">
</p>

## PaperDuet Bridge是什麼？

PaperDuet Bridge是專門為PaperDuet開發的Zotero插件，通過這款插件，可以方便地將Zotero文獻庫與PaperDuet進行連接，翻譯後的文獻可以直接保存到Zotero文獻庫或其他位置，該插件可將任何位置的譯文進行連結，並在Zotero端顯示，方便後續的文獻閱讀與引用。

PaperDuet Bridge項目地址：[PaperDuet Bridge](https://github.com/HocfaiSun/PaperDuet-Bridge-For-Zotero)

<p align="center">
    <img src="docs/icon2.png" width="160" alt="PaperDuet Bridge圖標">
</p>

## 本地劃詞翻譯是什麼？

本地劃詞翻譯是基於本地部署的開源模型而開發的Zotero插件，通過這款插件，可以在閱讀文獻過程中實時翻譯選取的內容，適合有閱讀原文習慣的用戶。文本翻譯都基於本地部署的開源模型，無需聯網，不用擔心敏感信息洩露。如果已安裝PaperDuet，該插件可以直接調用PaperDuet部署的本地模型，無需重複下載。也可以自行下載GGUF模型文件，然後在Zotero`設置`界面進行設置。當然，還是強烈推薦下載PaperDuet！

<p align="center">
    <img src="docs/icon3.png" width="160" alt="本地劃詞翻譯圖標">
</p>

## 開始使用

該插件已在Mac以及Windows操作系統下Zotero10進行測試均可正常運行，理論上支持Zotero7及以上版本。

**下載**

從[Release](https://github.com/HocfaiSun/Local-Translation-For-Zotero/releases)下載最新的Zotero插件`local-translation-1.1.0.xpi`。

**安裝**

打開`Zotero`，在菜單欄依次點擊`工具`-`插件`-`齒輪`-`Install Plugin from File`，選擇已下載的插件，即可安裝。安裝後，在`Manage Your Plugins`頁面會看到`Zotero本地劃詞翻譯`已經顯示。

<p align="center">
  <img src="docs/install1.png" width="660" alt=""><br>
  <sub>點擊【工具】</sub>
</p>

<p align="center">
  <img src="docs/install2.png" width="660" alt=""><br>
  <sub>點擊【插件】</sub>
</p>

<p align="center">
  <img src="docs/install3.png" width="660" alt=""><br>
  <sub>點擊【齒輪圖標】並選擇【Install Plugin from File】</sub>
</p>

<p align="center">
  <img src="docs/install4.png" width="660" alt=""><br>
  <sub>插件已安裝成功並顯示</sub>
</p>

**使用**

在`Zotero`中打開任一文獻，選中想翻譯的內容後，會自動彈出對話框，點擊`本地翻譯`後，即可翻譯選中內容。需要注意的是，初次翻譯需要等待本地模型啟動（需等待幾秒），之後便會實時翻譯。如需更改模型、目標語言等，可在Zotero`設置`界面進行更改。

<p align="center">
  <img src="docs/translate.png" width="660" alt=""><br>
  <sub>本地翻譯</sub>
</p>

## 說明

以上圖片示例來自Mac OS，Windows系統下操作步驟一致，只是軟件佈局有差異。

## 致謝

感謝[**KalenHwei**](https://github.com/KalenHwei)開發了PaperDuet這款翻譯器，本地劃詞翻譯以及PaperDuet Bridge插件都是在PaperDuet的基礎以及啟發下開發的，希望能夠為大家帶來便利。

圖片演示論文來自**Hugh McColl**等人2026年11月04日發表在*Nature*期刊上的文章：[Tracing the spread of Celtic languages using ancient genomics](https://www.nature.com/articles/s41586-026-11198-9)。

## 版權
Zotero本地劃詞翻譯插件為免費插件，禁止用於商業用途！
