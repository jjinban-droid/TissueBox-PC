[한국어](../README.md) · [English](README.en.md) · [日本語](README.ja.md) · **简体中文**

[简体中文截图](screenshots-zh.md) · [观看 33 秒演示](https://github.com/jjinban-droid/TissueBox-PC/releases/download/v1.100/TissueBox-PC-Demo-zh.mp4)

# TissueBox PC

**电脑和 NAS 里收藏的视频，打开就能翻看。**

TissueBox 是一款 Windows 视频管理工具。想找点东西看，可以先翻封面；想回看某个片段，可以通过分镜图快速定位，再把喜欢的场景存成书签。

**[免费下载 Windows 版](https://github.com/jjinban-droid/TissueBox-PC/releases/latest)** · **[在 Gumroad 购买 PRO 许可证](https://jinbanter.gumroad.com/l/jilyzo)** · [提交问题或功能建议](https://github.com/jjinban-droid/TissueBox-PC/issues)

**[免费下载 Android APK](https://github.com/jjinban-droid/TissueBox-Mobile/releases/latest/download/Tissue-Box-Mobile.apk)** · [安装与连接指南](https://github.com/jjinban-droid/TissueBox-Mobile/blob/main/docs/zh.md)  
在 Android 上浏览已同步至群晖 NAS 的影片列表。手机版免费，无需购买 PRO，不单独限制影片数量。应用界面为韩语。

Windows x64 · 免费版最多可添加 100 个视频

![以封面网格展示八个示例视频的媒体库界面](../assets/library.webp)

按封面浏览收藏，也可以按分组或标签筛选。把鼠标移到封面上，就能快速预览。

## 快速找到想看的片段

![快速找到想看的片段](../assets/storyboard.webp)

在分镜图中浏览视频各个时间点的画面，把想反复观看的片段存成场景书签。

_截图使用示例媒体库拍摄。_

## 主要功能

| 功能 | 使用方式 |
| --- | --- |
| 整理媒体库 | 将视频拖入媒体库即可添加，并可按标题、编号、分组、演员、标签和评分管理。 |
| 封面与动态预览 | 在缩略图列表中浏览封面。已生成预览的条目，鼠标悬停时即可播放。 |
| 分镜图与场景书签 | 通过一组画面查看视频不同时间点的内容，也可以保存播放位置，下次直接跳到对应片段。 |
| 搜索与筛选 | 按标题或编号搜索，再按分组、演员或标签缩小范围。 |
| 分享推荐包 | 将选中的条目打包分享。收到的推荐包可以导入为独立分组。 |
| 同步到移动端 | 将电脑端的媒体列表和已生成的预览导出到 NAS，在已连接的 TissueBox 移动端应用中浏览。 |
| 备份媒体库 | 将数据库和应用保存的封面、预览等资料备份为 `.tmb` 文件，需要时可以恢复。 |

## 安装并添加第一个视频

1. 打开[最新发布页](https://github.com/jjinban-droid/TissueBox-PC/releases/latest)，在 **Assets（附件）** 中下载文件名以 `-64bit-Setup.exe` 结尾的 Windows x64 安装包。
2. 安装完成后打开 TissueBox，将视频文件从资源管理器拖入媒体库列表。添加 NAS 上的视频时，请使用电脑能够访问的路径。
3. 选中条目后，按 **F2** 编辑标题、分组、演员或标签等信息，按 **F1** 查看详情。如果视频和封面图片位于同一个文件夹，且除扩展名外文件名一致，添加视频时即可自动匹配封面。

全新安装后，媒体库初始为空。安装包未附带示例媒体库或视频。

## 推荐包、移动端同步与备份

![推荐包界面中已选中的三个条目](../assets/recommendations.webp)

挑几部喜欢的视频，整理成一个推荐包。图中展示的是从示例媒体库中选中三个条目的效果。

- **推荐包**可以包含条目信息，以及已保存的封面、动态预览和分镜图。原始视频、备注和场景书签不会随包分享。收到 `.tmpack` 文件后，可将它拖入媒体库列表，也可在推荐包界面导入，然后添加为一个分组。
- **移动端同步**通过 NAS 导出供移动端浏览的媒体列表。先在电脑端执行同步，再到移动端应用里刷新列表。
- **媒体库备份**保存的是媒体列表和应用相关数据。原始视频文件需要另行备份。

## 免费版与 Pro 版

免费版最多可向媒体库添加 **100 个视频**。激活 Pro 后即可解除数量限制。如果已有授权码，请在应用的 **激活许可证** 界面输入。**[在 Gumroad 购买 TissueBox PC PRO](https://jinbanter.gumroad.com/l/jilyzo)** · 一次购买，最多可在两台 Windows 电脑上使用。购买码可在 Gumroad 收据中查看。

## 支持与许可

- 欢迎在 [GitHub Issues](https://github.com/jjinban-droid/TissueBox-PC/issues) 反馈问题或提出建议。报告问题时，请附上应用版本、Windows 版本和复现步骤。上传截图前，请遮住个人文件路径和授权码。
- 应用使用 FFmpeg 生成预览和分镜图。随安装包分发的 FFmpeg 版本，其许可证和对应源代码均可在[发布页](https://github.com/jjinban-droid/TissueBox-PC/releases/latest)免费下载。
