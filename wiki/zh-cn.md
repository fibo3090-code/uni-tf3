[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · **简体中文** · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni：帮助与故障排除

**[报告问题](https://github.com/fibo3090-code/uni-tf3/issues/new?template=zh-cn.yml)**

Uni 尚未发布：本指南介绍的是第一个版本。*斜体* 名称是英文版游戏中的名称。

## 游戏崩溃或卡死

1. 重新启动游戏，载入问题出现**之前**的存档。自动存档：打开 *Load Game*，再点击你的游戏卡片上的设置图标。
2. 如果在同一时刻再次发生，请[找出有问题的模组](#fault)。
3. 无论哪种情况，都请[发送报告](#report)并附上[崩溃文件](#files)。崩溃之后，Uni 会在自己的按钮上显示一个圆点，并提供帮助。

## 游戏无法启动

1. **检查游戏文件。** Steam：右键点击游戏，选择 *Properties*，再选择验证文件的选项。Epic：点击游戏旁的三个点，选择 *Verify*。GOG Galaxy：*Manage Installation*，再选 *Verify / Repair*。
2. **更新显卡驱动程序。**
3. **关闭游戏后，删除 `shader_cache` 文件夹。** 它在 [`crash_dump`](#files) 旁边，游戏会重新生成。不要删除那里的其他内容：你的存档也在同一位置。

## 存档无法载入

- ***Load Game* 按钮是灰色的：** 很可能缺少某个模组。点击该游戏卡片上的设置图标，查看模组列表，然后重新订阅缺少的模组。
- **载入时崩溃：** 这次载入时关闭所有模组，在 *Mod Hub* 中退出登录，然后重新启动游戏。这只是测试：**不要覆盖你的存档**，缺少模组时存档可能会损坏。

## Uni 没有出现

- **只订阅还不够：** 每个游戏都要单独启用模组。新游戏：*Add Mods* 选项卡，然后 *Activate*。已有游戏：点击其卡片上的设置图标，再打开模组列表。
- **也要启用 Uni: Core。** 其他所有 Uni 模组都需要它。
- **下载失败（错误 20997）：** 在 *Mod Hub* 中点击你的名字，退出登录，然后重新登录。

<a name="fault"></a>

## 找出有问题的模组

1. 只用 Uni 模组开始一个**新游戏**。如果问题仍然出现，就是 Uni 的问题：请发送报告。
2. 如果没有出现，就每次重新启用一半的其他模组，直到问题再次出现。有问题的模组就在最后那一半里：再把它分成两半。
3. 即使不是 Uni，也请在报告中写出该模组的名称：两个模组可能互相干扰。游戏很慢时也可以用这个方法。

<a name="files"></a>

## 找到崩溃文件

在 Uni 的报告窗口中点击**打开崩溃文件夹**。没有 Uni 时：在游戏的 *Settings* 中选择 *Advanced*，点击 *Open User Data Folder*，再打开 `crash_dump` 文件夹。如果游戏打不开，请在这里查找：

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

取最新的 `.json` 文件和同一时间的 `.txt` 文件。如果需要 `stdout.txt`，请在重新启动游戏之前取出：它在每次启动时都会被重写。

**这些文件可能含有你的 Windows 账户名。** 报告是公开的，发送前请找到并删除。

## 从游戏中移除 Uni

1. 打开 **Uni 设置**，进入**移除 Uni** 选项卡，点击**准备移除**。让游戏继续运行，直到 Uni 提示一切就绪。
2. 保存并退出，然后为该游戏关闭 Uni 模组。游戏会提示缺少模组：这是正常的。

<a name="report"></a>

## 报告问题

1. 在游戏中打开 **Uni 设置**，然后点击底部的**报告问题**。这个按钮将随第一个版本推出。
2. 说明出了什么问题。游戏随后会给你一个网址：复制它。
3. 在浏览器中打开它。中文表单会自动填好：点击 **Create**。

**表单是空的？** 在游戏中点击**保存完整报告**，用记事本打开 `uni_report.lua`，把内容粘贴到第一个框中。

**主机玩家，或游戏打不开时：** 请直接[打开表单](https://github.com/fibo3090-code/uni-tf3/issues/new?template=zh-cn.yml)。上传报告卡片的照片，或在第一个框中写“无”。

**本页面是公开的。** 所有人都能看到你发送的内容。

### 报告包含什么

游戏版本、语言、Uni 模组及其版本、发现的其他模组、线路和车辆数量、游戏时间、你更改过的设置，以及 Uni 捕获的错误。复制之前，游戏会向你显示全部内容。其中不含姓名、公司或存档。

---

不用任何模组也会出现问题？那就是游戏本身的问题：[Urban Games 支持](https://www.transportfever3.com/support/)。
