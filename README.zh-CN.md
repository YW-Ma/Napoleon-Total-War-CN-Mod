# 《拿破仑：全面战争》全量中文汉化包 (v2.3)

[English](README.md) · **简体中文**

[![下载最新版](https://img.shields.io/github/v/release/YW-Ma/Napoleon-Total-War-CN-Mod?label=%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88)](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/latest)
[![许可协议](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[效果预览](#效果预览) · [主要特点](#主要特点) · [三步安装](#三步安装) · [下载链接](#下载链接) · [常见问题](#常见问题)

面向 Steam 最新版《拿破仑：全面战争》（2023 年 4 月更新后 `local_en_patch.pack` 底表）的全量简体中文汉化包。内置 74 套 **华文中宋** 抗锯齿点阵字库，覆盖游戏界面、兵种、舰船、加载名言、历史会战演讲、外交辞令、百科长文与旧存档人名，不含任何 `db\` 数值表，可与各类兵种数值 Mod 共存。

## 效果预览

![兵种与舰船字库实测渲染](docs/images/preview_units_and_ships.png)

<details>
<summary>查看更多预览图（界面排版、名言与加载界面实测）</summary>

![界面排版、提示框与名言可读性实测](docs/images/preview_ui_and_quotes.png)

![加载提示、名言、城市、将领与退出弹窗实测](docs/images/preview_fixed_screenshots.png)

</details>

## 主要特点

- **全游戏文本覆盖**：覆盖 `text\ui.loc`（2,820 行）与 `text\localisation.loc`（33,030 行），包含菜单、按钮、加载界面提示与历史名言、过场独白、历史会战演讲、外交辞令、任务简报、兵种/建筑/科技百科、13,945 条按国籍源语转写的人名以及 2,246 条舰名（旧存档可直接显示中文将领名）。
- **免改脚本自动挂载（`PFH0 type=4`）**：采用 Movie 自动挂载格式与严格 ASCII 排序索引，在引擎初始化字符串表前即完成加载，确保加载界面名言、战前横幅、城市名与退出弹窗全部生效，无需修改 `user.script.txt`。
- **全套 74 个华文中宋字库**：完整覆盖全部汉字、标点、数字及欧文重音字母，引号统一采用半角直引号以保证对齐。
- **全战官方风格对齐与错配精修**：战斗结算评级对齐《全面战争：战锤3》/《三国》官方中文四字评价（`史诗大捷`、`酣畅大胜`、`略处上风`、`血战险胜`、`血战惜败`、`略处下风`、`悲惨失败`、`一败涂地`）；全面修正跨表耦合导致的建筑/头衔/外交/月份/界面错配（`枪匠作坊`、`博士`、`宗主国`、`8月`、`损失`、`海军部长`、`宰相`/`大法官`等）；保留玩家确认译名（`散兵`、`圣特立达尼号`、`短重炮护卫舰`、`臼炮船`、`蓝衫近卫骑兵`、`轻巡防舰`）与全量 2,246 条舰名「号」后缀。
- **纯净兼容**：包内仅含 `font\` 与 `text\`（零 `db\` 数值改动），不影响其他兵种平衡 Mod。

## 三步安装

1. **保持 Steam 语言为 English**：在 Steam 库右键《拿破仑：全面战争》→ 属性 → 语言选择 **English**，并完全退出游戏。
2. **下载并完整解压** 最新压缩包：[Napoleon_TW_CN_Mod_v2.3.zip](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/download/v2.3/Napoleon_TW_CN_Mod_v2.3.zip)。
3. **双击运行 `安装汉化.bat`**（或手动将 `ntw_cn_mod.pack` 放入 `<Steam库>\steamapps\common\Napoleon Total War\data\`），启动游戏即可！

如需卸载，双击 `卸载汉化.bat` 或直接删除 `data\ntw_cn_mod.pack`。

## 下载链接

| 版本 | 字号规格 | 适用屏幕 | 下载 |
|---|---|---|---|
| **标准字号版（`v2.3`）** | 标准 1.0× | 1080p / 2K / 4K 通用 | [Napoleon_TW_CN_Mod_v2.3.zip](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/download/v2.3/Napoleon_TW_CN_Mod_v2.3.zip)（约 53 MB） |

历史版本请前往 [Releases 页面](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases) 查看。

## 常见问题

- **进入游戏后鼠标点击失灵**：将 Windows 当前输入法切换为纯英文美式键盘即可（老全战通病）。
- **画质选项被锁在「中」**：打开 `%APPDATA%\The Creative Assembly\Napoleon\scripts\preferences.script.txt`，把 `gfx_video_memory 0;` 改为 `gfx_video_memory 747486422;`（或 `-2000;`）。
- **从旧版汉化升级**：一键安装脚本会自动清理 `user.script.txt` 中可能残留的旧版 `mod "ntw_cn_mod.pack";` 条目，同时原样保留你的其他 Mod。
- **为什么族谱界面仍显示「亚历山大 I」？**：`I`–`X` 罗马数字由游戏主程序 `Napoleon.exe` 内部硬编码拼接在君主裸名之后。为保证稳定不闪退，本包不修改主程序或定制脚本字节码。
