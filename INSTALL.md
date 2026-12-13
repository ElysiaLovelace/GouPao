# 狗刨 1.0.0 可选辅助程序

适用于 Windows。需要 Node.js 18 或更高版本，建议使用仍在维护的 LTS 版本。只预览和保存普通直链原文件时可以不安装。这个包不包含 FFmpeg、FFprobe 或 Node.js。

1. 将 helper 目录解压到长期保留、当前用户可写的英文路径。安装后请勿移动，保留已有版本用于回退。
2. 安装前在 Edge 扩展详情页核对扩展 ID。下列示例默认使用开发版 ID，商店版若不同，请在所选命令末尾添加 -ExtensionId 和实际 ID。
3. 检查 install.ps1 后在该目录打开 PowerShell。下列安装命令三选一。已有本地工具时安装器会保留它们。切换版本时请使用全新的 helper 目录。

| 选择 | 命令 | 适用场景 |
| --- | --- | --- |
| 复用现有工具 | .\install.ps1 | 在用户 PATH 的同一个目录提供可运行的 ffmpeg.exe 和 ffprobe.exe，或将两者和配套 DLL 放在 helper/bin。更改 PATH 后需重启 Edge |
| 共享库版 | .\install.ps1 -DownloadShared | Windows x64。下载 GPL shared 构建，两个程序共用一组 DLL。本次测试 NTFS 压缩后约 72.5 MiB，启动时间可能略长 |
| 静态版 | .\install.ps1 -DownloadFfmpeg | Windows x64。下载 GPL static 构建，独立可执行文件。当前开发环境的工具压缩后约 122 MiB |

下载选项直接请求 [FFmpeg-Builds 发布页](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/latest) 的最新构建与 checksums.sha256，核对压缩包的 SHA-256 后提取运行文件。下载大小、组件版本和实际磁盘占用可能变化。校验值和文件来自同一发布方。要锁定版本，请自行准备已核验的工具，选择第一行。

附加 -PrepareToolsOnly 只准备工具，不写启动器、注册表或主机清单。已有本地工具时可加 -CompactTools，对本地媒体程序和配套 DLL 尝试使用 NTFS LZX 压缩。新下载的工具自动尝试压缩。不会压缩 PATH 中的第三方工具，也不会修改 PATH。

仅在 bin 目录只含本程序的媒体组件时，可在没有媒体任务运行的情况下，从 helper 目录撤销压缩。

~~~powershell
compact.exe /U /EXE "bin\ffmpeg.exe" "bin\ffprobe.exe" "bin\*.dll"
~~~

单个辅助进程最多同时处理两个任务，合并和转码逐个执行。其他下载可排队并取消。边播边存需要空闲位置，避免延迟录制。辅助程序不接收浏览器的 Cookie 或 Authorization 请求头。需要这些凭据的媒体可能无法直接保存。

安装脚本会改写当前用户 Edge、Chromium 和 Chrome 的 com.edgecatch.helper 注册项，重新安装将替换旧版授权。默认只授权一个扩展 ID。

安装后在扩展设置中重新检测。分片合并、边播边存和转码需要两种媒体工具都能运行。大文件使用临时目录及指定下载目录的空间。移除注册项可在原目录运行 .\install.ps1 -Uninstall，已保存的媒体及工具文件不会自动删除。

第三方项目及许可信息见 [Node.js](https://nodejs.org/)、[FFmpeg](https://ffmpeg.org/legal.html) 和 [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds)。请只处理你有权保存的媒体。
