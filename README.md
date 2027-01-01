<p align="center">
    <em>Zotero本地划词翻译插件</em><br>
</p>

<p align="center">
    <sub>
        <b href="README.md">简体中文</b> &middot;
        <a href="README.zh-traditional.md">繁体中文</a> 
    </sub>
</p>

<p align="center">
    <a href="https://github.com/HocfaiSun/Local-Translation-For-Zotero/releases"><img src="https://img.shields.io/badge/下载%20Zotero%20插件-111111?style=for-the-badge" alt="下载Zotero插件 (64-bit)" height="36"></a>
</p>

`Zotero本地划词翻译`插件是基于本地部署开源模型而开发的插件，可实现Zotero阅读器的划词本地翻译功能，无需联网，翻译质量高，完全免费。在安装该插件之前，可先了解以下内容。 

## 更新日志

【2027.01.01】Local Translation现已全新升级为Local Translation Pro (1.2.10)并已适配 Zotero 11.0.1。主要新增以下内容：

- 重新设计了插件图标，看起来更美观。
<p align="center">
  <img src="docs/icon3.png" width="160" alt=""><br>
  <sub>Local Translation Pro 图标</sub>
</p>

* 新增音标功能，当选取单个词汇时会显示音标。
<p align="center">
  <img src="docs/word_translate.png" width="660" alt=""><br>
  <sub>新增单个词汇显示音标功能</sub>
</p>

<p align="center">
  <img src="docs/sentence_translate.png" width="660" alt=""><br>
  <sub>整句/整段翻译</sub>
</p>

- 新增模型库，如果已安装PaperDuet，在初次安装插件时会自动识别PaperDuet已部署的翻译模型，无需设置，可直接使用；如果未安装PaperDuet，则可以在模型库按需下载模型，便可使用模型进行翻译。此外，可以自由在PaperDuet模型和模型库已下载模型间切换。

<p align="center">
  <img src="docs/model_setting.png" width="660" alt=""><br>
  <sub>模型库/模型切换功能</sub>
</p>

## PaperDuet是什么？

**PaperDuet**是一款由[**KalenHwei**](https://github.com/KalenHwei)开发的能保留格式的轻量级论文镜像AI翻译器，集成了6款开源AI翻译模型，可以按需下载并在本地进行部署，文献的翻译过程都在本地进行，无须担心隐私泄露等问题。同时，该软件也提供了在线API接入功能，用户可按需选择。该翻译器无需注册，安装即用。PaperDuet的作者不断增加新功能中，强烈建议大家安装。

访问PaperDuet官网以获取更多信息：[paperduet.com](https://paperduet.com)

<p align="center">
    <img src="docs/icon.png" width="160" alt="PaperDuet图标">
</p>

## PaperDuet Bridge是什么？

PaperDuet Bridge是专门为PaperDuet开发的Zotero插件，通过这款插件，可以方便地将Zotero文献库与PaperDuet进行连接，翻译后的文献可以直接保存到Zotero文献库或其他位置，该插件可将任何位置的译文进行链接，并在Zotero端显示，方便后续的文献阅读与引用。

PaperDuet Bridge项目地址：[PaperDuet Bridge](https://github.com/HocfaiSun/PaperDuet-Bridge-For-Zotero)

<p align="center">
    <img src="docs/icon2.png" width="160" alt="PaperDuet Bridge图标">
</p>

## 本地划词翻译是什么？

本地划词翻译是基于本地部署的开源模型而开发的Zotero插件，通过这款插件，可以在阅读文献过程中实时翻译选取的内容，适合有阅读原文习惯的用户。文本翻译都基于本地部署的开源模型，无需联网，不用担心敏感信息泄露。如果已安装PaperDuet，该插件可以直接调用PaperDuet部署的本地模型，无需重复下载。也可以自行下载GGUF模型文件，然后在Zotero`设置`界面进行设置。当然，还是强烈推荐下载PaperDuet！

<p align="center">
    <img src="docs/icon3.png" width="160" alt="本地划词翻译图标">
</p>

## 开始使用

该插件已在Mac以及Windows操作系统下Zotero10进行测试均可正常运行，理论上支持Zotero7及以上版本。

**下载**

从[Release](https://github.com/HocfaiSun/Local-Translation-For-Zotero/releases)下载最新的Zotero插件`local-translation-1.1.0.xpi`。

**安装**

打开`Zotero`，在菜单栏依次点击`工具`-`插件`-`齿轮`-`Install Plugin from File`，选择已下载的插件，即可安装。安装后，在`Manage Your Plugins`页面会看到`Zotero本地划词翻译`已经显示。

<p align="center">
  <img src="docs/install1.png" width="660" alt=""><br>
  <sub>点击【工具】</sub>
</p>

<p align="center">
  <img src="docs/install2.png" width="660" alt=""><br>
  <sub>点击【插件】</sub>
</p>

<p align="center">
  <img src="docs/install3.png" width="660" alt=""><br>
  <sub>点击【齿轮图标】并选择【Install Plugin from File】</sub>
</p>

<p align="center">
  <img src="docs/install4.png" width="660" alt=""><br>
  <sub>插件已安装成功并显示</sub>
</p>

**使用**

在`Zotero`中打开任一文献，选中想翻译的内容后，会自动弹出对话框，点击`本地翻译`后，即可翻译选中内容。需要注意的是，初次翻译需要等待本地模型启动（需等待几秒），之后便会实时翻译。如需更改模型、目标语言等，可在Zotero`设置`界面进行更改。

<p align="center">
  <img src="docs/translate.png" width="660" alt=""><br>
  <sub>本地翻译</sub>
</p>

## 说明

以上图片示例来自Mac OS，Windows系统下操作步骤一致，只是软件布局有差异。

## 致谢

感谢[**KalenHwei**](https://github.com/KalenHwei)开发了PaperDuet这款翻译器，本地划词翻译以及PaperDuet Bridge插件都是在PaperDuet的基础以及启发下开发的，希望能够为大家带来便利。

图片演示论文来自**Hugh McColl**等人2026年11月04日发表在*Nature*期刊上的文章：[Tracing the spread of Celtic languages using ancient genomics](https://www.nature.com/articles/s41586-026-11198-9)。

## 版权
Zotero本地划词翻译插件为免费插件，禁止用于商业用途！
