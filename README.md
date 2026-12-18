<div align="center">

# flexunlock-next

**三星 Galaxy Z Flip 系列外屏完整体验增强模块（LSPosed）**

[![Version](https://img.shields.io/badge/version-v1.8.43-blue.svg)](https://github.com/chenyi86336-commit/flexunlock-next/releases)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20One%20UI-brightgreen.svg)](https://github.com/chenyi86336-commit/flexunlock-next)
[![Framework](https://img.shields.io/badge/framework-LSPosed-orange.svg)](https://github.com/LSPosed/LSPosed)
[![Forked From](https://img.shields.io/badge/forked%20from-AndyNull%2Fflexunlock-lightgrey.svg)](https://github.com/AndyNull/flexunlock)

*基于 [AndyNull/flexunlock](https://github.com/AndyNull/flexunlock) 深度迭代与持续优化的增强分支*

</div>

---

## ✨ 项目简介

`flexunlock-next` 是一款面向三星 Galaxy Z Flip 折叠屏手机的 LSPosed 模块，致力于突破原厂外屏限制，提供接近原生且高度流畅的**外屏完整模式（Full Mode）**体验。

本分支在原项目基础上，重点针对 **锁屏 Now Bar 音乐展开卡片、外屏桌面网格稳定性、系统级流畅度与低延迟加载** 进行了底层重构与专项修复。

---

## 🚀 核心特性

### 1. 外屏完整模式与原生交互
- **完整控制中心与状态栏（Full QS）**：外屏直接支持完整下拉通知栏、快捷开关、状态栏图标与胶囊布局适配。
- **外屏应用无限制运行**：解除外屏应用白名单限制，点击通知或卡片可直接跳转对应应用。
- **外屏专项适配**：涵盖外屏输入法（IME）、智能截屏（Smart Capture）、密码锁屏（Bouncer）、边缘面板/弹窗及手势导航优化。

### 2. 锁屏 Now Bar 媒体卡片升级（v1.8.43）
- **外屏原生 1:1 展开播放器**：接管同进程存活的外屏原生 `ViewPager2` 展开容器，与主锁屏媒体数据源实时同步，彻底告别竖屏播放器在外屏挤爆的问题。
- **折叠态与展开态无损衔接**：保留外屏折叠态胶囊原样显示，展开态按方屏比例精准适配尺寸，同时防止副屏熄屏或刷新时异常回收视图。
- **直达音乐应用**：在完整模式下放行外屏白名单拦截，点击音乐卡片本体可直接打开对应音乐 App。

### 3. 外屏桌面与网格稳定守护
- **杜绝冷启动网格翻转**：修复软重启或刚解锁时因分辨率同步时间窗导致外屏 4×6 偶发翻成 6×4 的问题。
- **精准作用域隔离**：严格校验显示屏上下文，仅对主屏幕（Workspace / Home）生效，避免误伤文件夹（Folder）与底部托盘（Hotseat）。
- **无损动效与裁剪**：优化 `WorkspaceCellLayout` 裁剪策略，确保桌面编辑缩放、图标角标及跨页拖拽流畅自然。

### 4. 底层性能与流畅度优化
- **消除 `system_server` 锁竞争**：`Dimmer` 逐帧 Hook 改读内存快照，彻底移除 `WindowManagerService` 全局锁内的跨服务 IPC 调用，大幅减少过场掉帧。
- **零延迟应用启动**：`ActivityStarter` 链路改用同进程内存状态判断，解决应用打开与跳转偶发加载不及时的卡顿。
- **高频热路径缓存**：为桌面逐图标布局、手势分发、模糊渲染及状态栏资源查表全面引入内存 TTL 缓存与资源 ID 缓存。

---

## 📋 环境要求

- **设备**：Samsung Galaxy Z Flip 系列（支持外屏的 One UI 系统）
- **Root 环境**：Magisk / KernelSU / APatch
- **Hook 框架**：LSPosed（推荐 Zygisk 版本）

---

## 📦 安装与使用

1. 前往 [Releases](https://github.com/chenyi86336-commit/flexunlock-next/releases) 页面下载最新版本的 APK（或通过仓库 GitHub Actions 自动构建产物获取）。
2. 安装 APK 并在 **LSPosed 管理器** 中启用 `flexunlock-next` 模块。
3. 勾选模块推荐的作用域（包含但不限于）：
   - `系统框架`（System Framework）
   - `系统界面`（System UI）
   - `One UI 主屏幕`（One UI Home）
   - `息屏提醒`（Always On Display / AODService）
4. **重启设备**（或执行软重启）使全部 Hook 生效。
5. 打开模块主界面，按需开启外屏完整模式及各项增强开关。

---

## 🛠️ 从源码构建

本项目支持通过 GitHub Actions 云端自动构建，也可以在本地使用 Gradle 编译：

```bash
git clone https://github.com/chenyi86336-commit/flexunlock-next.git
cd flexunlock-next
./gradlew assembleRelease
```

如需运行单元测试：

```bash
./gradlew testDebugUnitTest
```

---

## 🙏 致谢

- 感谢原作者 [AndyNull](https://github.com/AndyNull) 开源的 [flexunlock](https://github.com/AndyNull/flexunlock) 项目。
- 感谢 [LSPosed](https://github.com/LSPosed/LSPosed) 社区提供的强大框架支持。

---

## ⚠️ 免责声明

本模块涉及对系统框架（`system_server`）、系统界面及桌面的运行时 Hook。使用前请做好重要数据备份，如在特定系统版本或固件下出现异常，请先在 LSPosed 中停用模块并重启设备。欢迎在 [Issues](https://github.com/chenyi86336-commit/flexunlock-next/issues) 中附带日志反馈问题。