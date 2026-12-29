# 《拿破仑：全面战争》全量中文汉化包与改兵种工具箱 (v2.3)

[English](README.md) · **简体中文**

[![下载最新版](https://img.shields.io/github/v/release/YW-Ma/Napoleon-Total-War-CN-Mod?label=%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88)](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/latest)
[![许可协议](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[效果预览](#效果预览) · [主要特点](#主要特点) · [三步安装](#三步安装) · [下载与本地入口](#下载与本地入口) · [重编与改兵种](#重编与改兵种) · [常见问题](#常见问题)

面向 Steam 最新版《拿破仑：全面战争》（2023 年 4 月更新后 `local_en_patch.pack` 底表）的全量简体中文汉化包，并附带修改兵种与火炮数值的 Python 工具 `ntw.py`。

## 效果预览

![兵种与舰船字库实测渲染](docs/images/preview_units_and_ships.png)

<details>
<summary>查看更多预览图（界面排版、名言与加载界面实测）</summary>

![界面排版、提示框与名言可读性实测](docs/images/preview_ui_and_quotes.png)

![加载提示、名言、城市、将领与退出弹窗实测](docs/images/preview_fixed_screenshots.png)

</details>

## 主要特点

- **全游戏文本覆盖**：包含 `text\ui.loc`（2,820 行）和 `text\localisation.loc`（33,030 行）。菜单、加载提示、历史名言、过场独白、会战演讲、外交辞令、兵种百科、13,945 条人名与 2,246 条舰名都已覆盖。旧存档同样生效。
- **免改脚本自动挂载（`PFH0 type=4`）**：采用 ASCII 排序索引的 Movie 包格式，引擎初始化前就加载中文表，加载名言、城市名、将领名与退出弹窗全部正常显示。
- **74 套华文中宋点阵字库**：覆盖全部用字、标点、数字和欧文重音字母。引号统一为半角直引号，避免字形错位。
- **全战官方风格与术语定稿**：九档战斗结算对齐《全面战争：战锤3》与《三国》官方中文（`史诗大捷`、`酣畅大胜`、`略处上风`、`血战险胜`、`平局`、`血战惜败`、`略处下风`、`悲惨失败`、`一败涂地`）。保留玩家确认译名（`散兵`、`圣特立达尼号`、`短重炮护卫舰`、`臼炮船`、`蓝衫近卫骑兵`、`轻巡防舰`）。28 组跨表同名冲突已拆分修正（`枪匠作坊`、`博士`、`宗主国`、`8月`、`损失`等）。
- **零数值冲突**：包内只有 `font\` 与 `text\`，不含 `db\` 表，可与改兵种 Mod 同时开启。

## 三步安装

1. Steam 库右键《拿破仑：全面战争》，把语言设为 **English**，并完全退出游戏。
2. 下载并完整解压 [Napoleon_TW_CN_Mod_v2.3.zip](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/download/v2.3/Napoleon_TW_CN_Mod_v2.3.zip)。
3. 双击运行 `安装汉化.bat`（或手动把 `ntw_cn_mod.pack` 放进 `<Steam库>\steamapps\common\Napoleon Total War\data\`）。

卸载只需双击 `卸载汉化.bat`，或直接删除 `data\ntw_cn_mod.pack`。

## 下载与本地入口

| 版本 / 入口 | 字号规格 | 适用场景 | 位置 / 下载 |
| --- | --- | --- | --- |
| **公开标准版（`v2.3`）** | 1.0× | 1080p / 2K / 4K 通用分享 | [Napoleon_TW_CN_Mod_v2.3.zip](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/download/v2.3/Napoleon_TW_CN_Mod_v2.3.zip)（约 53 MB） |
| **自用 4K 大字版（本地）** | 约 +20% | 4K 显示器日常游玩 | 双击 `切换或重装汉化.bat` 选 `[1]` |
| **本地 HTML 主页（本地）** | 可视化入口 | 看图、搜定稿译名、复制命令 | 双击 `打开项目主页.bat`（`index.html`） |

历史版本在 [Releases 页面](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases) 查看。

## 重编与改兵种

本机保留了完整源码。在项目根目录运行即可（加 `-B` 不产生 `__pycache__`）：

```powershell
# 重编汉化包（默认 1.0x，加 --large20 为 +20%，加 --max4k 为极限 4K）
python -B build_cn_pack.py --large20
python -B qa_crash_suite.py
python -B qa_font_layout_suite.py --large20

# 用 ntw.py 查看原版兵种与火炮数值
python -B ntw.py packs "E:\SteamLibrary\steamapps\common\Napoleon Total War\data"
python -B ntw.py units "E:\SteamLibrary\steamapps\common\Napoleon Total War\data" Russian
python -B ntw.py guns  "E:\SteamLibrary\steamapps\common\Napoleon Total War\data" 6_pounder
```

## 常见问题

- **进游戏后鼠标点击没反应**：把 Windows 输入法切到纯英文美式键盘即可。
- **画质被锁在「中」**：打开 `%APPDATA%\The Creative Assembly\Napoleon\scripts\preferences.script.txt`，把 `gfx_video_memory 0;` 改成 `gfx_video_memory 747486422;`。
- **从旧版升级**：安装脚本会自动清理 `user.script.txt` 里旧的 `mod "ntw_cn_mod.pack";` 行，其他 Mod 原样保留。
- **为什么族谱仍显示 `亚历山大 I`**：罗马数字 `I` 到 `X` 由 `Napoleon.exe` 硬编码拼在君主名后面。为了稳妥不闪退，本包不改动主程序。

---

扩展文档：[术语与文风指南](docs/glossary_and_style_guide.md) · [改兵种教程](docs/unit_modding_guide.md) · [修订与审计记录](docs/REVIEW_LOG.md)
