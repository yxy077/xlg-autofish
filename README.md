# 🎣 AutoFish XLG

<p align="center">
  <b>面向 Minecraft 星露谷式钓鱼插件场景的 Fabric 客户端自动钓鱼模组</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-1.20.2-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Fabric-Client%20Mod-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Java-17+-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Version-v2.3-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-CC0--1.0-lightgrey?style=for-the-badge" />
</p>

---

## ✨ 项目简介

**AutoFish XLG** 是一个专为 Minecraft 服务器中“星露谷式钓鱼插件”场景设计的 Fabric 客户端自动钓鱼模组。

它不是简单地监听原版鱼漂，而是针对自定义钓鱼小游戏中的 **HUD 字体信号、绿色判定窗口、箭头移动位置** 等信息进行解析与预测，从而在钓鱼条复杂、帧率波动、后台挂机等场景下，尽可能稳定地完成自动收竿与重新抛竿。

本模组适合用于个人服务器、测试服或明确允许客户端辅助模组的环境。

---

## 🚀 核心特性

### 🎯 星露谷钓鱼条识别

针对服务器插件中的自定义钓鱼 HUD 进行识别，自动解析钓鱼条、箭头位置和绿色判定区域。

### 🧠 动态箭头预测

通过箭头移动速度和历史信号进行位置预测，不只判断“当前是否命中”，而是提前估计箭头即将到达的位置，提高收竿稳定性。

### 🟩 绿色窗口捕捉

自动寻找绿色判定窗口，并根据偏移量、提前量、视觉反推坐标等参数决定最佳点击时机。

### 👁️ 轻量视觉识别兜底

在文字信号不稳定或解析异常时，可结合 HUD 画面像素采样进行绿色区域识别，提高复杂场景下的兼容性。

### ⚙️ 可调节参数

支持在游戏内通过指令快速调整：

* 自动重新抛竿间隔
* 绿色窗口偏移量
* 提前点击时间
* 自动补偿开关
* 调试日志开关

### 📝 调试日志记录

内置信号调试日志，方便分析服务器 HUD 信号、视觉识别结果和自动钓鱼判断过程。

---

## 📦 环境要求

| 项目         | 要求                        |
| ---------- | ------------------------- |
| Minecraft  | `1.20.2`                  |
| Mod Loader | `Fabric Loader >= 0.17.3` |
| Java       | `17+`                     |
| Fabric API | 需要                        |
| 运行环境       | 客户端 Client Only           |

---

## 📥 安装方法

1. 安装 Minecraft `1.20.2`
2. 安装对应版本的 Fabric Loader
3. 安装 Fabric API
4. 将本模组 `.jar` 文件放入：

```text
.minecraft/mods/
```

5. 启动游戏，在客户端中使用指令进行配置。

---

## 🎮 游戏内指令

### 基础开关

| 指令                   | 说明             |
| -------------------- | -------------- |
| `/autofish true`     | 开启普通自动钓鱼模式     |
| `/autofish false`    | 关闭普通自动钓鱼模式     |
| `/autofishxlg true`  | 开启 XLG 星露谷钓鱼模式 |
| `/autofishxlg false` | 关闭 XLG 星露谷钓鱼模式 |
| `/autofish info`     | 查看当前状态         |
| `/autofishhelp`      | 查看帮助信息         |

### 调试与补偿

| 指令                             | 说明          |
| ------------------------------ | ----------- |
| `/autofish log`                | 开启或关闭信号调试日志 |
| `/autofish compensation true`  | 开启自动补偿      |
| `/autofish compensation false` | 关闭自动补偿      |

### 参数调节

| 指令                             |          范围 | 说明         |
| ------------------------------ | ----------: | ---------- |
| `/autofish set interval <ms>`  | `0 ~ 60000` | 设置重新抛竿间隔   |
| `/autofish set offset <value>` |  `-80 ~ 80` | 设置绿色判定窗口偏移 |
| `/autofish set lead <ms>`      |   `0 ~ 300` | 设置提前点击时间   |
| `/autofish set reset`          |           - | 重置调参参数     |

示例：

```mcfunction
/autofishxlg true
/autofish set interval 1100
/autofish set offset 0
/autofish set lead 60
/autofish compensation true
```

---

## 🛠️ 配置文件

配置文件会自动生成在：

```text
.minecraft/config/autofish-xlg/settings.properties
```

默认配置大致如下：

```properties
vanillaEnabled=false
xlgEnabled=true
logEnabled=true
compensationEnabled=false
recastIntervalMs=1100
greenOffset=0
leadMs=60
```

调试日志文件位置：

```text
.minecraft/config/autofish-xlg/debug-signals.log
```

---

## 🧩 工作原理

AutoFish XLG 的核心逻辑可以概括为：

```text
读取服务器钓鱼 HUD 信号
        ↓
解析钓鱼条与箭头位置
        ↓
识别绿色判定窗口
        ↓
结合速度进行位置预测
        ↓
计算安全收竿点
        ↓
自动点击 / 收竿 / 重新抛竿
```

在部分场景下，模组还会结合视觉采样结果，对 HUD 中的绿色区域进行辅助识别，从而提升复杂钓鱼条下的稳定性。

---

## 📌 适用场景

* Minecraft 服务器中的星露谷式钓鱼插件
* 自定义 HUD 钓鱼小游戏
* 需要长时间挂机钓鱼的个人服务器
* 需要调试自定义钓鱼判定窗口的测试环境

---

## ⚠️ 使用声明

本项目仅用于学习、研究、个人服务器或已获得允许的服务器环境。

在公共服务器中使用前，请确认服务器规则是否允许客户端自动化辅助模组。因违反服务器规则导致的封禁、踢出或数据损失，项目作者不承担责任。

---

## 👤 作者信息

* Author: `XuanNan`
* Tester: `amao666`
* Mod ID: `autofish_xlg`
* Version: `v2.3`

---

## 📄 License

本项目使用 `CC0-1.0` 协议。

你可以自由复制、修改、分发和使用本项目代码，但仍建议在二次发布时保留原始项目信息。
