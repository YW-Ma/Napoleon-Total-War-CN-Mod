# Napoleon: Total War — Simplified Chinese Localization (v2.3)

**English** · [简体中文](README.zh-CN.md)

[![Release](https://img.shields.io/github/v/release/YW-Ma/Napoleon-Total-War-CN-Mod?label=download)](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Preview](#preview) · [Highlights](#highlights) · [How to Install](#how-to-install) · [Download](#download) · [FAQ](#faq)

A complete Simplified Chinese localization pack for the Steam version of *Napoleon: Total War* (post-April 2023 update, built on `local_en_patch.pack`). Includes 74 custom **STZhongsong (华文中宋)** bitmap fonts, full UI and campaign text, historical unit and warship names, and zero database (`db/`) changes so it works smoothly alongside stat/unit mods.

## Preview

![Units and Warships Preview](docs/images/preview_units_and_ships.png)

<details>
<summary>More previews (UI, tooltips, quotes, and loading screens)</summary>

![UI and Quotes Preview](docs/images/preview_ui_and_quotes.png)

![Loading Screens, Cities, Generals and Dialogs](docs/images/preview_fixed_screenshots.png)

</details>

## Highlights

- **Full-game coverage**: Translates `text\ui.loc` (2,820 rows) and `text\localisation.loc` (33,030 rows) — menus, loading tips, historical quotes, campaign events, diplomacy, mission briefings, subtitles, battle scripts, unit/building/tech encyclopedias, 13,945 character names, and 2,246 warship names (including existing saved games).
- **Early-boot Movie pack (`PFH0 type=4`)**: Loads before the game initializes its string table, so loading-screen quotes, city names, generals, and quit dialogs all appear in Chinese without editing `user.script.txt`.
- **74 baked STZhongsong bitmap fonts**: Full glyph coverage for all Chinese text, punctuation, numbers, and European diacritics.
- **Official *Total War* phrasing & precision polish**: Uses classic 4-character battle outcome banners aligned with official Simplified Chinese *Total War* releases (`史诗大捷`, `酣畅大胜`, `略处上风`, `血战险胜`, `血战惜败`, `略处下风`, `悲惨失败`, `一败涂地`), alongside community-reviewed unit/ship names (`散兵`, `圣特立达尼号`, `短重炮护卫舰`, `臼炮船`, `蓝衫近卫骑兵`, `轻巡防舰`) and fixed cross-table labels (`枪匠作坊`, `博士`, `宗主国`, `8月`, `损失`).
- **Compatible with gameplay mods**: Contains only `font\` and `text\` files (zero `db\` tables).

## How to Install

1. **Keep Steam language set to English**: Right-click *Napoleon: Total War* in Steam → *Properties* → *General / Language* → **English**. Close the game completely.
2. **Download and extract** `Napoleon_TW_CN_Mod_v2.3.zip` from the [latest release](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/latest).
3. **Run `安装汉化.bat`** (or manually copy `ntw_cn_mod.pack` into `<SteamLibrary>\steamapps\common\Napoleon Total War\data\`). Launch the game!

To uninstall, run `卸载汉化.bat` or delete `data\ntw_cn_mod.pack`.

## Download

| Package | Font Size | Recommended For | Download |
|---|---|---|---|
| **Standard Edition (`v2.3`)** | Standard (1.0×) | 1080p / 2K / 4K (all screens) | [Napoleon_TW_CN_Mod_v2.3.zip](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases/download/v2.3/Napoleon_TW_CN_Mod_v2.3.zip) |

## FAQ

- **Mouse clicks stop responding in-game**: Switch your Windows keyboard input method to pure English (US). This is a known issue on older *Total War* titles.
- **Graphics options locked to Medium**: Open `%APPDATA%\The Creative Assembly\Napoleon\scripts\preferences.script.txt` and change `gfx_video_memory 0;` to `gfx_video_memory 747486422;` (or `-2000;`).
- **Upgrading from an older mod version**: The installer automatically cleans any duplicate `mod "ntw_cn_mod.pack";` line from `user.script.txt` while leaving your other mods intact.
- **Why does `亚历山大 I` still show a Roman numeral?** The game engine (`Napoleon.exe`) appends hardcoded Roman numerals `I`–`X` onto bare monarch names in the royal family panel. Keeping the pack pure (`font\` + `text\` only) preserves crash-free stability across updates.

## Build / Pack Notes

*Napoleon: Total War* does not have Steam Workshop support. Release packages are distributed directly via [GitHub Releases](https://github.com/YW-Ma/Napoleon-Total-War-CN-Mod/releases).
