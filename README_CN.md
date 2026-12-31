# 隐秘空间（PrivacySpace）

[![Stars](https://img.shields.io/github/stars/GeekTR/PrivacySpace?label=Stars)](https://github.com/GeekTR/PrivacySpace)
[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/cn.geektang.privacyspace?label=Release)](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/releases/latest)
[![Download](https://img.shields.io/github/downloads/Xposed-Modules-Repo/cn.geektang.privacyspace/total)](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/releases/latest)
[![Channel](https://img.shields.io/badge/Follow-Telegram-blue.svg?logo=telegram)](https://t.me/PrivacySpaceReleases)
[![GitHub license](https://img.shields.io/github/license/Xposed-Modules-Repo/cn.geektang.privacyspace)](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/blob/main/LICENSE)

[源码](https://github.com/GeekTR/PrivacySpace) | [详细功能介绍与常见问题](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/blob/main/INTRODUCTION_CN.md) | [English](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/blob/main/README.md)

这是一个 **Xposed / LSPosed** 模块，可以将 App 全局“藏”起来或进行名称与图标伪装，达到类似 MIUI“手机分身”的效果，支持 Android 8.0-17（含三星 Android 15+ One UI 与 MIUI/澎湃 OS 适配）。

## 它可以做到哪些很酷的事？

1. **隐藏 Xposed / Root 模块**：部分游戏或对运行环境检测较严的 App 除检测 Root 外还会检测 Xposed 模块，将其藏起来即可通过检测，同时保持模块与宿主正常工作；
2. **阻止应用商店自动更新**：某个 App 的旧版本特别好用，不希望被应用商店检测到并自动更新；
3. **拦截跨应用广告拉起与列表扫描**：防止流氓 App 扫描已安装应用列表，或看广告时检测并直接拉起其他 App；
4. **应用易容伪装**：既想把敏感应用留在桌面方便打开，又不想被旁人一眼认出，可以改名换图标伪装成计算器、便签等普通工具；
5. **隐藏「隐秘空间」自身**：可将本应用用随机包名重打包并伪装成计算器、便签等普通工具，甚至隐藏自身图标，亮屏下顺序按 `音量+` → `音量-` → `电源键` 隐蔽呼出，别人拿到手机也察觉不到；
6. **保护隐私**：把不方便被别人或软件厂商看到的 App 妥善藏进独立空间。

## 核心功能

### 一表看懂核心规则

| 功能 | 效果 | 典型场景 |
| :--- | :--- | :--- |
| **隐藏（Hide Apps）** | 别人看不到它 | 藏起私密应用或 Xposed 模块，防止被检测或被应用商店更新 |
| **致盲（Blind Apps）** | 它看不到别人 | 限制应用读取已安装列表，阻止跨应用广告拉起 |
| **关联（Linked Apps）** | 两者互相可见 | 精准放行应用间分享、跳转、协作工具或模块与宿主应用 |
| **易容（Disguise）** | 改名换图标 | 将应用伪装为计算器、便签或自定义名称与图标 |
| **白名单（Whitelist）** | 可见所有隐藏应用 | 放行开启随机包名的 Magisk 等受信任管理工具 |

### 特性亮点

- **隐藏应用与 Xposed 模块智能识别**：全局对其他应用和系统桌面隐藏指定 App；支持传统与 Modern Xposed 模块识别，隐藏模块时自动将其推荐作用域应用加入「关联应用」。
- **应用「易容」**：支持全局自定义任意应用的显示名称与图标，提供预设图标、克隆已安装应用图标、相册选图以及直角/轻圆角/标准/圆形圆角弧度调节（名称伪装无需 Root，全局图标伪装需 Root 发布图标资源包）。
- **多页自由网格首页**：隐秘空间首页升级为多页自由网格 Launcher，支持自定义每行图标数量、按住拖动排序与跨页拖拽。
- **随机包名（隐藏本应用）**：支持以随机包名、自定义应用名与预设伪装图标重打包本应用（需 Root），内置 LSPosed 模块与作用域自动迁移、无缝热切换及服务端签名持久化，后续可直接同签名原地更新，也支持一键下载官方原版恢复原包名。
- **备份与恢复**：完整备份与恢复隐藏、白名单、致盲、关联、易容规则（含易容图标）、桌面布局及随机包名签名数据，支持可选 **AES-256-GCM 密码加密**、**覆盖/合并**双模式，以及保留或清理换机/刷机后的未安装应用待生效规则。
- **应用内自动更新**：支持在应用内检查 GitHub Releases 新版本、断点续传与官方签名证书校验；随机包名版本可自动使用服务端保存的签名与伪装配置重打包并原地覆盖升级。
- **使用指南、快速启动与诊断反馈**：内置交互式「使用指南」与功能页轻提示；支持亮屏下顺序按 `音量+` → `音量-` → `电源键` 快速启动（实验性）；支持一键清空 `/data/system/` 配置目录，以及本地崩溃日志捕获与可选 ZIP 邮件反馈。
- **多语言支持**：完整支持简体中文、繁体中文与英文。

> 想了解各项功能的详细用法与常见问题排查，请查看 **[详细功能介绍与常见问题](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/blob/main/INTRODUCTION_CN.md)**。

## 作用域

1. **系统框架 / Android 系统**（**必选**）
2. **其他指定应用**（可选，仅在勾选系统框架后隐藏功能仍未对某应用生效时按需勾选，如 MIUI/澎湃系统的手机管家）

## 注意事项

1. **Magisk 随机包名**：如果 Magisk 开启了随机包名功能，请务必将其加入**白名单**，否则移入隐秘空间的应用将无法正常获取 Root 权限；
2. **升级后重启手机**：从旧版本更新隐秘空间后请务必重启一次手机，否则系统框架中的 Hook 变更可能无法生效；
3. **启动与刷新缓存**：移入隐秘空间的应用可在首页直接点击启动；若修改隐藏或易容规则后桌面图标未及时刷新，请在首页右上角菜单点击「重启桌面」（MIUI/澎湃系统可按需点击「重启手机管家」）；
4. **Root 权限说明**：核心隐藏、致盲、白名单、关联应用与名称易容均**无需 Root**；仅全局图标易容、随机包名、静默覆盖更新及读取 LSPosed 日志等进阶功能需要 Root 权限；
5. **谨慎操作系统应用**：请勿随意隐藏系统核心应用，否则可能导致系统异常或重启后无法开机；
6. **救砖方式**：若误操作导致系统无法开机，可在开启 USB 调试的前提下连接电脑，在开机加载界面执行 `adb uninstall cn.geektang.privacyspace`（如开启了随机包名则替换为当前随机包名）后重启，或使用“自动神仙救砖”等模块。

## 待办事项

- [x] 应用列表页面新增搜索功能
- [x] 适配 Android 8–10（现已支持 Android 8.0-17）
- [x] 移除核心功能对 Root 权限的依赖
- [x] 配置备份与恢复（含加密、易容图标与签名数据）
- [ ] 安装 Xposed 模块自动隐藏（用户可选）
