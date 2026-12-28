# WorkBuddy 每日积分自动签到 — 适配 5.9.3 / 5.13.2

已在 **WorkBuddy Windows 桌面客户端 5.9.3 与 5.13.2** 上验证。标签 `v5.13.2` 对应本发行版；截至 2026-12-28 在 5.13.2 上实测签到、状态查询与凭据桥均正常，更高版本未验证。附件校验值见同页 `workbuddy-daily-checkin-5.13.2.zip.sha256`。

## 下载与安装

1. 下载发行附件 **`workbuddy-daily-checkin-5.13.2.zip`** 并解压。
2. 确保 Windows 10/11 已安装 Python 3.9+，并启动 WorkBuddy **5.9.3 或 5.13.2**、登录自己的账号。
3. 双击 `install.cmd`，或执行 `powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`。
4. 安装器将脚本复制到 `%USERPROFILE%\.workbuddy\wb-checkin`，并注册每天 08:00、08:05、08:20 执行的计划任务。

## 包含功能

- 自动查询并领取每日积分，已领取时跳过。
- 网络失败重试、令牌刷新和失败通知。
- 针对 5.9.3 / 5.13.2 的加密登录态，通过凭据桥从本机运行中的客户端读取令牌；已兼容 5.13.x 起变更的 `WorkBuddy-app` 进程名。
- 纯 Python 标准库，无第三方 Python 包依赖。

ZIP 包含 `checkin.py`、`bridge.py`、`install.cmd`、`install.ps1`、`uninstall.ps1` 和 `README.md`；不包含用户凭据或运行日志。

更高版本客户端升级后可能需要重新适配。首次获取凭据及凭据桥恢复时，需要客户端保持运行并已登录。使用方法与卸载方式见 README。

发布前检查：Python 源码语法、命令行帮助、凭据桥在 5.13.2 上从运行中客户端取令牌、ZIP 完整性与附件 SHA256；签到与计划任务沿用已验证版本，未在本次发布流程中重复安装计划任务。
