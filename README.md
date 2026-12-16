# GooFTP

[官网](https://gooftp.qinshengfei.workers.dev/) · [使用指南](https://gooftp.qinshengfei.workers.dev/guide/) · [更新日志](https://gooftp.qinshengfei.workers.dev/releases/) · [隐私说明](https://gooftp.qinshengfei.workers.dev/privacy/)

为 Apple 芯片 Mac 打造的双栏 FTP / SFTP 客户端。左边浏览本机，右边打开服务器目录，上传前可以核对站点、目标路径和同名文件。

**尚未开放下载。** 安装包通过 Apple 公证并完成安装验证后，将在 [GitHub Releases](https://github.com/qinshengfei/gooftp/releases) 发布 DMG、SHA-256 校验值和版本说明。本仓库用于产品说明和版本分发。

[![GooFTP 双栏工作区与传输队列](https://gooftp.qinshengfei.workers.dev/assets/workspace.webp)](https://gooftp.qinshengfei.workers.dev/)

## 主要功能

- **迁移站点**　导入 FileZilla 导出的 XML，预览分组、选择站点并处理重复项。
- **双栏传输**　在同一窗口选择本机文件与远程目录，上传前检查同名项，默认跳过。
- **核对结果**　在传输队列查看进度、完成状态和异常。遇到「待核实」时，先检查目标目录再重试。

## 系统与协议

需要搭载 Apple 芯片的 Mac，运行 macOS 14 或更高版本。建议优先使用 SFTP。当前开发版的 FTP 支持被动模式浏览及普通文件上传、下载，暂不支持主动模式、断点续传或覆盖已有文件。

## 反馈问题

可在 [Issues](https://github.com/qinshengfei/gooftp/issues) 中提供 macOS 版本、所用协议、复现步骤和脱敏后的错误信息。请勿公开服务器地址、账号、密码、私钥或站点配置文件。

GooFTP · by Goofun
