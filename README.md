# Peti 安装包

这里只放 Peti 的 Windows 安装包，也是 Peti 自动更新的下载源。源码仓库不公开。

## 安装

到 [Releases](https://github.com/maijijun/peti-releases/releases/latest) 下载最新的 `Peti-Setup-x.y.z.exe`，双击安装（装在当前用户下，覆盖安装会保留设置）。

安装包没有代码签名，Windows SmartScreen 拦下时点「更多信息」→「仍要运行」。

装好后 Peti 会自己检查更新：启动 1 分钟后查一次，之后每 6 小时一次；有新版在后台下载，下完提示「重启以更新」。

## 第三方组件与素材

- **ffmpeg**：安装包里带了 [ffmpeg-static](https://github.com/eugeneware/ffmpeg-static) 提供的 ffmpeg 可执行文件（GPLv3），是独立程序，Peti 只调用它做形象转换。许可证随附在安装目录的 `resources/app.asar.unpacked/node_modules/ffmpeg-static/`；ffmpeg 源码见 <https://ffmpeg.org/download.html>。
- **默认形象「大肥鱼」**：社区二创形象，素材来自 [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet)，协议 CC BY-NC-SA 4.0（不可商用）。素材不在安装包里，首次启动时从该仓库下载。程序图标沿用 dsh-pet 的图标，同样适用该协议。
- **Doro、咕嘎等可导入形象**：不在安装包里，只在用户自己电脑上下载转换，仅供个人使用，版权归原作者。
