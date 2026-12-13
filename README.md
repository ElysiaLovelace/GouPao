# 狗刨 · GouPao

在 Microsoft Edge 侧栏按画面找到视频，预览后保存。需要压缩、转换格式或提取音频时，可以交给本机处理。

**[下载 Edge 扩展 1.0.0](https://github.com/ElysiaLovelace/GouPao/releases/download/v1.0.0/GouPao-1.0.0.zip)**　·　[所有版本](https://github.com/ElysiaLovelace/GouPao/releases)　·　[完整源码](GouPao-Source-1.0.0.zip)　·　[反馈问题](https://github.com/ElysiaLovelace/GouPao/issues)

> 狗刨的灵感来自 [猫抓 Cat Catch](https://github.com/xifangczy/cat-catch)。感谢猫抓带来的启发。狗刨独立设计并实现了页面视频匹配、侧栏交互和本地转码流程，没有照搬猫抓的代码或整套功能。两个项目各自独立维护。

## 安装到 Edge

1. 从 [Releases](https://github.com/ElysiaLovelace/GouPao/releases) 的 **Assets** 下载 **GouPao-1.0.0.zip**。GitHub 自动生成的 Source code 是仓库快照。
2. 把 ZIP 解压到准备长期保留的文件夹。打开 Edge，在地址栏输入 `edge://extensions`。
3. 开启「开发人员模式」，点击「加载解压缩的扩展」，选择直接包含 `manifest.json` 的文件夹。安装后保留这个文件夹。
4. 刷新视频页面，播放视频并打开狗刨。可用本站原创短片 [日落时分](sunset.mp4)、[浮光海岸](ocean.mp4) 或 [山间月色](moon.mp4) 试用。

普通直链原文件可由浏览器直接保存。分片合并、边播边存和转码需要 [Windows 辅助程序](https://github.com/ElysiaLovelace/GouPao/raw/refs/heads/main/GouPao-Helper-1.0.0.zip)。请先看 [安装说明](INSTALL.md) 并核对 [SHA-256](SHA256SUMS.txt)。辅助包不含 Node.js、FFmpeg 或 FFprobe。

## 从预览到保存

### 1 · 按画面选视频

同一页有多个视频时，先看缩略图和时长。点「预览」确认内容，再点「下载这个」。

![页面视频列表，显示缩略图、时长和每条视频的下载按钮](panel.png)

### 2 · 选择下载内容

在「保存视频」里确认文件名、视频源、封装格式和保存位置。只想保留原画质时，优先保留原始音视频轨道。

![保存视频窗口，选择视频源、封装格式及保存位置](download.png)

### 3 · 选择编码与压缩方式

连接辅助程序后展开「高级设置 · 编码与压缩」。想兼顾兼容性和体积，可以从 MP4 与 H.264 开始。要减小文件，可调整质量值或分辨率。可用的硬件加速选项取决于本机环境。

![展开的编码设置，展示 H.264、音频编码、质量、分辨率、帧率与硬件加速](encoding.png)

## 源码与许可

**完整源码公开，禁止商用。** 个人可免费学习、使用、修改并非商业再发布。请保留署名、版权声明和[许可全文](LICENSE)，沿用相同许可并免费提供对应版本的完整源码。修改版须标明修改者、日期和改动，不得冒充官方版本。第三方组件遵循各自许可。

[源码包](GouPao-Source-1.0.0.zip) 包含扩展和辅助程序。解压后可直接加载 `extension/`，无需编译。辅助程序安装方法见 `helper/README.md`。

## 使用声明与版权反馈

请只保存自己拥有权利或明确获准下载的内容，并遵守网站条款和适用法律。能在页面中识别到媒体，不代表已取得下载或传播授权。请勿使用本工具绕过访问限制或侵犯他人权益。软件按现状提供，网站变化可能影响识别和下载。

权利人或网站运营者如有异议，请通过邮件说明相关域名、公开页面示例和诉求。请勿在公开反馈里附上 Cookie、账号凭据、带签名的媒体链接或未脱敏的日志。

**denia**　·　[隐私政策](privacy.html)　·　[zranran1204@gmail.com](mailto:zranran1204@gmail.com)
