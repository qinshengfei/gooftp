# GooFTP

[官网](https://gooftp.cn/) · [English](https://gooftp.cn/en/) · [使用指南](https://gooftp.cn/guide/) · [更新日志](https://gooftp.cn/releases/) · [隐私说明](https://gooftp.cn/privacy/)

为 Apple 芯片 Mac 打造的双栏 FTP / FTPS / SFTP 客户端。左边浏览本机，右边打开服务器目录，上传前可以核对站点、目标路径和同名文件。

**GooFTP 0.10.0 预览版现已开放试用。** 仅支持 Apple 芯片和 macOS 14 及以上版本。应用使用本地临时签名，未使用 Developer ID 签名，未经 Apple 公证，macOS 可能阻止打开。请先核对 SHA-256，并使用测试站点和文件副本试用。

[下载预览版 DMG（4.86 MiB）](https://github.com/qinshengfei/gooftp/releases/download/v0.10.0/GooFTP-0.10.0-arm64.dmg) · [校验值、安装说明和已知限制](https://github.com/qinshengfei/gooftp/releases/tag/v0.10.0)

本仓库用于产品说明和版本分发。GitHub 自动生成的 Source code 压缩包仅包含公开项目说明。

[![GooFTP 双栏工作区与传输队列](https://gooftp.cn/assets/workspace.webp)](https://gooftp.cn/)

## 主要功能

- **中英文界面**　在设置中即时切换语言，保留标签和连接。
- **浏览与查找**　按空格预览文件，按 ⇧⌘F 搜索远程子目录。可收藏常用目录、同步浏览和对比当前层差异。
- **编辑和拖放**　双击 SFTP 文本文件进行编辑，按 ⌘S 保存并回传。可在 Finder 和远程面板之间拖放文件。
- **迁移站点**　导入 FileZilla 导出的 XML，预览分组、选择站点并处理重复项。
- **切换站点**　在多个标签间切换，点击路径中的文件夹名返回对应目录，分别拖动两侧目录树调整宽度。
- **管理登录信息**　在本机保存、查看和修改 FTP、FTPS 与 SFTP 密码。已解锁 Mac 的使用者也能查看。详见[隐私说明](https://gooftp.cn/privacy/)。
- **双栏传输**　在同一窗口选择本机文件与远程目录，上传前检查同名项，默认跳过。
- **SFTP 文件夹传输**　上传或下载整个文件夹，包含隐藏文件和空目录。同名目录合并，同名文件跳过。
- **保护生产站点**　标记为生产环境后，每次写入都需确认。也可单独开启「远程只读」，保留浏览和下载。
- **并发队列**　多个连接最多同时传输 4 项，同一连接按顺序处理，支持单独取消任务。
- **核对结果**　在传输队列查看进度、完成状态和异常。遇到「待核实」时，先检查目标目录再重试。

## 系统与协议

需要搭载 Apple 芯片的 Mac，运行 macOS 14 或更高版本。建议优先使用 SFTP。新建或编辑站点时，在「FTP → 加密」中选择显式或隐式 FTPS。更改加密方式并保存后需要重新输入密码。FTP 和 FTPS 支持被动模式浏览及普通文件上传、下载，暂不支持主动模式、断点续传或覆盖已有文件。

## 反馈问题

可在 [Issues](https://github.com/qinshengfei/gooftp/issues) 中提供 macOS 版本、所用协议、复现步骤和脱敏后的错误信息。请勿公开服务器地址、账号、密码、私钥或站点配置文件。

GooFTP · by Goofun
