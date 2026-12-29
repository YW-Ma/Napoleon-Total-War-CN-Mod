# Napoleon: Total War — Simplified Chinese Localization & Unit Modding Toolkit (v2.3)

**English** · [简体中文](README.zh-CN.md)

[![Release](https://img.shields.io/github/v/release/YW-Ma/Napoleon-Total-War-CN-Mod?label=download)](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Preview](#preview) · [Highlights](#highlights) · [How to Install](#how-to-install) · [Download & Local Tools](#download--local-tools) · [Rebuild & Unit Modding](#rebuild--unit-modding) · [FAQ](#faq)

A complete Simplified Chinese localization pack for the Steam edition of *Napoleon: Total War* (post-April 2023 update, built on `local_en_patch.pack`), bundled with a lightweight Python toolkit for editing land unit and artillery tables.

## Preview

![Units and Warships Preview](docs/images/preview_units_and_ships.png)

<details>
<summary>More previews (UI, quotes, and loading screens)</summary>

![UI and Quotes Preview](docs/images/preview_ui_and_quotes.png)

![Loading Screens, Cities, Generals and Dialogs](docs/images/preview_fixed_screenshots.png)

</details>

## Highlights

- **Full-game text coverage**: Translates `text\ui.loc` (2,820 rows) and `text\localisation.loc` (33,030 rows), covering menus, loading tips, quotes, campaign events, diplomacy, battle speeches, encyclopedias, 13,945 character names, and 2,246 warship names (works on existing saves).
- **Zero `user.script.txt` edits (`PFH0 type=4`)**: Packaged as an ASCII-sorted Movie pack so strings load before `DB_INIT`, covering loading-screen quotes, city names, generals, and quit dialogs.
- **74 baked STZhongsong bitmap fonts**: Full glyph coverage for Chinese characters, punctuation, numbers, and European diacritics. Half-width quotes keep alignment crisp inside bitmap fonts.
- **Official *Total War* phrasing**: Battle results match official Simplified Chinese *Total War* releases (`史诗大捷`, `酣畅大胜`, `略处上风`, `血战险胜`, `平局`, `血战惜败`, `略处下风`, `悲惨失败`, `一败涂地`), paired with reviewed unit and ship names (`散兵`, `圣特立达尼号`, `短重炮护卫舰`, `臼炮船`, `蓝衫近卫骑兵`, `轻巡防舰`) and disambiguated cross-table labels (`枪匠作坊`, `博士`, `宗主国`, `8月`, `损失`).
- **Safe alongside gameplay mods**: Contains only `font\` and `text\` files (zero `db\` tables).

## How to Install

1. Set *Napoleon: Total War* language to **English** in Steam, then exit the game completely.
2. Download and extract `Napoleon_TW_CN_Mod_v2.3.zip` from the [latest release](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/latest).
3. Run `安装汉化.bat` (or copy `ntw_cn_mod.pack` into `<SteamLibrary>\steamapps\common\Napoleon Total War\data\`).

Run `卸载汉化.bat` or delete `data\ntw_cn_mod.pack` to uninstall.

## Download & Local Tools

| Edition / Entry | Font Size | Recommended For | Access |
| --- | --- | --- | --- |
| **Standard Edition (`v2.3`)** | 1.0× | 1080p / 2K / 4K (sharing) | [Napoleon_TW_CN_Mod_v2.3.zip](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/download/v2.3/Napoleon_TW_CN_Mod_v2.3.zip) |
| **Personal 4K Edition (local)** | ~+20% (`--large20`) | 4K displays | `切换或重装汉化.bat` or `dist\ntw_cn_mod_v2.3_personal_large20.pack` |
| **Local Project Hub (local)** | Interactive portal | Previews, glossary search, copyable commands | `打开项目主页.bat` (`index.html`) |

## Rebuild & Unit Modding

Run commands from the project root with Python 3 (`-B` avoids `__pycache__`):

```powershell
# Rebuild localization pack (default 1.0x, or add --large20 / --max4k)
python -B build_cn_pack.py --large20
python -B qa_crash_suite.py
python -B qa_font_layout_suite.py --large20

# Inspect vanilla unit & artillery tables with ntw.py
python -B ntw.py packs "E:\SteamLibrary\steamapps\common\Napoleon Total War\data"
python -B ntw.py units "E:\SteamLibrary\steamapps\common\Napoleon Total War\data" Russian
python -B ntw.py guns  "E:\SteamLibrary\steamapps\common\Napoleon Total War\data" 6_pounder
```

## FAQ

- **Mouse clicks stop working in-game**: Switch Windows IME to pure English (US). This is a known issue in older *Total War* titles.
- **Graphics locked to Medium**: Open `%APPDATA%\The Creative Assembly\Napoleon\scripts\preferences.script.txt` and change `gfx_video_memory 0;` to `gfx_video_memory 747486422;`.
- **Upgrading from an older pack**: The installer removes any old `mod "ntw_cn_mod.pack";` line from `user.script.txt` and keeps other mods intact.
- **Why does `亚历山大 I` keep a Roman numeral?** `Napoleon.exe` appends `I`–`X` onto bare monarch names in the royal family panel. Keeping the mod limited to `font\` and `text\` avoids executable patches and keeps the game stable.

---

More details: [Glossary & Style Guide](docs/glossary_and_style_guide.md) · [Unit Modding Guide](docs/unit_modding_guide.md) · [Review Log](docs/REVIEW_LOG.md)
