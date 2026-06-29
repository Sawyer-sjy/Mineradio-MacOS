<div align="center">

# 🎵 Mineradio for macOS

**沉浸式音乐播放器 · macOS 优化版本**

基于 [XxHuberrr/Mineradio](https://github.com/XxHuberrr/Mineradio) 移植 · 降低运行内存 · 原生 macOS 体验

[![Release](https://img.shields.io/github/v/release/Sawyer-sjy/Mineradio-MacOS?color=blueviolet&label=最新版本)](https://github.com/Sawyer-sjy/Mineradio-MacOS/releases/latest)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS-lightgrey?logo=apple)](https://github.com/Sawyer-sjy/Mineradio-MacOS/releases/latest)
[![Arch](https://img.shields.io/badge/arch-Apple%20Silicon%20%7C%20Intel-orange)](https://github.com/Sawyer-sjy/Mineradio-MacOS/releases/latest)

</div>

---

## ✨ 这是什么

Mineradio for macOS 是原版 Mineradio 的 macOS 移植优化版本。在保留所有核心功能的基础上，针对 macOS 平台进行了内存优化，大幅降低运行时内存占用，让音乐播放更轻盈流畅。

> 天气电台 · 歌词舞台 · 粒子视觉 · 3D 歌单架 · 网易云 & QQ 音乐

---

## 📥 下载安装

前往 [Releases 页面](https://github.com/Sawyer-sjy/Mineradio-MacOS/releases/latest) 下载最新版本：

| 芯片 | 下载文件 |
|------|---------|
| Apple Silicon（M1/M2/M3/M4） | `Mineradio-x.x.x-mac-arm64.dmg` |
| Intel | `Mineradio-x.x.x-mac-x64.dmg` |

**安装步骤：**
1. 下载对应架构的 `.dmg` 文件
2. 打开 DMG，将 `Mineradio.app` 拖入 `应用程序` 文件夹
3. 首次打开时，如遇"无法验证开发者"提示，前往 `系统偏好设置 → 安全性与隐私 → 仍要打开`

---

## 🎯 核心特性

### 沉浸式视觉
- **粒子舞台** — 基于节奏驱动的粒子视觉，随音乐律动
- **电影镜头系统** — 仿电影运镜，让每首歌都有画面感
- **歌词舞台** — 大字歌词 + 自定义位置 + 视觉特效同步
- **银河背景** — 未播放时保持星河氛围，静静等待

### 智能电台
- **天气电台** — 接入 Open-Meteo，根据你所在城市的实时天气生成播放队列
- **每日推荐 & 私人电台** — 网易云个性化推荐直接接入
- **继续听 & 听歌画像** — 保持收听连续性

### 音乐平台
- **网易云音乐** — 账号登录、搜索、歌单、播客全接入
- **QQ 音乐** — 搜索与音源补充
- **3D 歌单架** — 右键唤起，歌单队列可视化浏览

### DJ & 播客
- **DJ 分析器** — 长曲目专属视觉模式，自动识别段落
- **自定义封面** — 上传并裁剪任意专辑封面
- **自定义歌词** — 为无歌词内容手动添加歌词文件

---

## 🛠 本地开发

```bash
# 安装依赖
npm install

# 开发模式启动
npm start

# 打包 DMG（Apple Silicon + Intel）
npm run build:mac

# 仅构建目录（不打包）
npm run build:mac:dir
```

构建产物位于 `dist/` 目录。

---

## 🔄 自动更新

应用内置更新检测，启动时自动请求 GitHub Releases 最新版本。有新版本时会提示并引导下载，无需手动关注。

---

## ⚠️ 第三方平台声明

本项目**不是**网易云音乐、QQ 音乐的官方客户端，也不隶属于任何音乐平台。

第三方平台功能仅用于个人学习与用户自有账号的播放辅助，不提供绕过付费、破解音质或重新分发音乐内容的能力。使用时请遵守对应平台的用户协议。

---

## 🔒 隐私说明

所有数据（登录 Cookie、搜索历史、自定义封面、歌词缓存）**仅保存在本机**，不上传任何服务器。

详见 [PRIVACY.md](./PRIVACY.md)

---

## 🙏 致谢

- 原作者 [XxHuberrr](https://github.com/XxHuberrr) — 感谢设计与开源分享
- 早期测试：emily、小天才e宝、应春日、锋将军、軌跡、林中、骊、风痕、花椰菜🥦

---

## 📄 许可证

本项目基于 [GPL-3.0](./LICENSE) 授权开源。  
第三方依赖和服务遵循各自的授权与服务条款。
