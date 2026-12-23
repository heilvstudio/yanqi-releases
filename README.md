# 言栖（Yanqi）发布页

言栖（`app.yanqi.bot`）是安卓上的多渠道官方机器人后台：QQ 机器人在手机上本地运行，AI 对话、识图、联网搜索和表情库都不经过开发者服务器。

## 最新版本

| 版本 | 版本号 | 安装包 |
|---|---|---|
| 0.1.15 | 16 | [Yanqi-0.1.15.apk](https://github.com/heilvstudio/yanqi-releases/releases/download/v0.1.15/Yanqi-0.1.15.apk) |

- 更新清单（应用内自动更新的数据源）：<https://github.com/heilvstudio/yanqi-releases/releases/latest/download/latest.json>
- 应用内路径：「设置 → 关于与更新 → 检查更新」，下载后自动校验 SHA-256，再交给系统安装器。
- 签名与之前版本一致（Release 签名，`CN=Yanqi`），可直接覆盖安装。

## 0.1.15 变化

- 群聊智能接话：群消息默认交给 AI 判断要不要接话，不必每条都 @；可在机器人设置改回「仅 @ 时回复」
- 修复 QQ 群 @ 机器人无响应：订阅 `GROUP_MESSAGE_CREATE`
- 群里未 @ 的表情/图片也会静默自动收藏到表情库
- 修复 lint 4 个 NewApi 错误
- 接入应用内更新（GitHub Releases）与一键发版脚本

## 0.1.14（旧）

QQ、飞书、企业微信、个人微信 ClawBot 四个官方渠道；表情库、应用锁、运行诊断等。

## 说明

- 安装未知应用时系统会要求手动确认一次。
- 应用没有开发者服务器；消息正文与密钥只保存在手机本地。
- 本项目只提供此发布页，应用源码不在本仓库公开。
