# Slate Flow DIT

Slate Flow DIT 是一个 Windows 上使用的影视拷卡 / DIT Offload 工具，目前处于早期测试版。它的目标是让现场素材从 SD 卡、U 盘、移动硬盘等可挂载外部存储，复制到本地目标目录时更清晰、更可检查、更少出错。

> 当前版本：V0.2 Beta  
> 平台：Windows 10 / Windows 11  
> 状态：公开测试，暂未开源

## 下载

请到本仓库右侧或上方的 **Releases** 页面下载最新版：

- `Slate-Flow-DIT-V0.2-Windows-Portable.zip`

下载后解压，打开文件夹里的：

```text
Slate Flow DIT Portable/Slate Flow DIT.exe
```

这是便携版，不需要安装。第一次运行时 Windows SmartScreen 可能会提示未知发布者，这是因为当前测试版还没有代码签名证书。

## 当前能做什么

- 检测 Windows 已挂载的外部盘符，例如 U 盘、SD 卡、移动硬盘。
- 展开外部存储的文件夹层级，并选择具体源文件夹。
- 选择主目标目录，也可以选择镜像备份目录。
- 按队列执行拷卡任务。
- 复制素材到本地目录。
- 对复制结果做校验。
- 根据素材类型分类，例如 Originals、Proxies、Audio、Stills、Docs、Other。
- 支持拷卡模板，按项目、日期、卡号、摄影机、操作员、备注等模块生成目录结构。
- 支持自定义摄影机、操作员，并在下次启动时保留。
- 支持暗色 / 浅色界面切换。
- 生成基础报告，方便检查拷卡结果。

## 使用建议

1. 先用测试素材或已经有备份的素材试用。
2. 不要把当前测试版当作唯一备份工具。
3. 拷卡完成后，请自己再抽查目标目录和报告。
4. 如果是正式片场素材，建议至少使用主目标 + 镜像备份两份目标盘。

## 已知限制

- 当前只支持 Windows 可挂载盘符。
- 暂不直接支持相机 / 无人机的 MTP、PTP 直连设备。
- 当前是早期测试版，仍可能存在界面、队列、校验、报告方面的问题。
- 应用尚未代码签名，Windows 可能会显示安全提醒。
- 本仓库目前只发布测试版程序和说明文档，暂不发布源代码。

## 反馈问题

欢迎在 GitHub 的 **Issues** 页面提交反馈。为了方便定位问题，请尽量写清楚：

- Windows 版本。
- 使用的存储设备类型，例如 SD 卡、U 盘、移动硬盘。
- 源文件夹大概有多少文件、总大小多少。
- 是否使用镜像备份。
- 使用的校验方式。
- 问题发生在哪一步：选择源、添加队列、复制、校验、报告、重新打开软件等。
- 如果方便，请附截图。

## License / 授权说明

This repository currently provides binary beta releases and documentation only. The source code is not published yet. All rights reserved unless stated otherwise.

本仓库目前只提供测试版程序和说明文档，暂未开源。你可以免费下载、试用、转发给朋友测试，但请不要声称这是开源项目，也不要把程序重新打包后用于商业分发。