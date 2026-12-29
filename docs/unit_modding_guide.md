# 《拿破仑：全面战争》兵种与火炮数值修改指南

本指南用于配合根目录的 [ntw.py](../ntw.py) 工具修改 Steam 最新版（2023 年 4 月更新后）的兵种、火炮与炮弹数值。`ntw.py` 仅依赖 Python 3 标准库，无需额外安装依赖。

与本汉化包共存说明：`ntw_cn_mod.pack` 仅包含 `font\` 与 `text\`（零 `db\` 数值表），采用 `PFH0 type=4` 自动挂载。因此你生成的改兵种 Mod（如 `russia_buff.pack`、`my_unit_mod.pack`）可放心与汉化包同时启用，互不覆盖。

## 关键文件位置

1. **游戏 `data` 目录**：`<Steam库>\steamapps\common\Napoleon Total War\data`（本机为 `E:\SteamLibrary\steamapps\common\Napoleon Total War\data`）。原版数值表都在 `data.pack` 中，自制 Mod 的 `.pack` 也放在此处。
2. **Mod 启用文件**：`C:\Users\<用户名>\AppData\Roaming\The Creative Assembly\Napoleon\scripts\user.script.txt`
   - 编码必须为 **UTF-16 LE 带 BOM**（文件头两字节 `FF FE`），写成 UTF-8 游戏不会读取。
   - 一行一个 Mod：`mod "xxx.pack";`
   - `ntw_cn_mod.pack` 无需写进此文件；自制改兵种 `type=3` Mod 才需要写入。
3. **偏好设置文件**：同目录 `preferences.script.txt`
   - `limitless_ammo true` 表示开启了无限弹药，此时改弹药数没有实际效果。
   - `campaign_unit_multiplier` 控制战役部队人数倍率。

## 三张核心数据表

| 数据表 | `data.pack` 内路径 | 作用 |
| --- | --- | --- |
| `unit_stats_land_tables` (v5) | `db\unit_stats_land_tables\unit_stats_land` | 每个陆军兵种一行：人数、弹药、精准、装填、近战攻防、冲锋、士气、炮种 |
| `projectiles_tables` (v1) | `db\projectiles_tables\projectiles` | 每种炮弹/子弹一行：射程、弹丸数、伤害、散布、装填时间 |
| `gun_type_to_projectiles_tables` (v0) | `db\gun_type_to_projectiles_tables\gun_type_to_projectiles` | 炮种与炮弹的对应关系 |

常用字段：
- **兵种表**：`core_marksmanship`（精准）、`core_loading_skill`（装填）、`melee_attack`（近战攻击）、`charge_bonus`（冲锋加成）、`melee_defense`（近战防御）、`morale`（士气）、`ammo`（弹药）、`men`（人数）、`guns`（炮数）、`gun_type`（炮种）。
- **炮弹表**：`effective_range`（射程）、`minimum_range`（最小射程）、`projectile_number`（一发弹丸数，霰弹专用）、`damage`（伤害）、`spread`（散布）、`base_reload_time`（装填时间，越小越快）、`shot_type`（`canister` 霰弹、`round_shot` 实心弹、`explosive_shell` 榴弹）。

兵种 `key` 规律为 `类型_国家_名称`（如 `Inf_Gren_Russian_Pavlovsk_Grenadiers`、`Cav_Heavy_French_Cuirassiers`、`Art_Horse_Russian_6_lber`）。前缀 `Inf` 为步兵，`Cav` 为骑兵，`Art_Foot` 为步炮，`Art_Horse` 为骑炮，`Mounted_Inf` 为骑马步兵。

## 常用查询命令

```powershell
# 查看 data 目录下的所有 pack 及改动的 db 表
python -B ntw.py packs "E:\SteamLibrary\steamapps\common\Napoleon Total War\data"

# 按关键字查询陆军兵种主要数值
python -B ntw.py units "E:\SteamLibrary\steamapps\common\Napoleon Total War\data" Russian

# 按关键字查询炮种与对应炮弹参数
python -B ntw.py guns "E:\SteamLibrary\steamapps\common\Napoleon Total War\data" 6_pounder
```

## 打包脚本示例

每次都从原版 `data.pack` 读取并在内存修改，重新写出一个新 pack。不要去手改上一次的产物。

```python
from ntw import load, col, row, write_db, save_pack

D = r"E:\SteamLibrary\steamapps\common\Napoleon Total War\data"
u = load(D, "unit_stats_land_tables")
p = load(D, "projectiles_tables")
g = load(D, "gun_type_to_projectiles_tables")

def add(t, key, field, delta, cap=None):
    r = row(t, key)
    idx = col(t, field)
    val = r[idx] + delta
    if cap is not None:
        val = min(val, cap)
    r[idx] = val

# 示例 1：加强俄罗斯全部步兵
for r in u["rows"]:
    if "Russian" in r[0] and r[0].startswith("Inf_"):
        add(u, r[0], "melee_attack", 4)
        add(u, r[0], "charge_bonus", 6)
        add(u, r[0], "core_marksmanship", 25, cap=100)
        add(u, r[0], "core_loading_skill", 25, cap=100)

# 示例 2：只改俄罗斯 6 磅霰弹（复制新炮弹行，避免波及他国）
old = row(p, "cannon_6_pounder_cannister")
new = list(old)
new[0] = "cannon_6_pounder_cannister_rus"
new[col(p, "effective_range")] = 200
new[col(p, "base_reload_time")] = 10
p["rows"].append(new)
for r in g["rows"]:
    if r[0] == "cannon_6_pounder_Russia" and r[1] == "cannon_6_pounder_cannister":
        r[1] = "cannon_6_pounder_cannister_rus"

save_pack(D + r"\my_unit_mod.pack", {
    r"db\unit_stats_land_tables\my_stats_land": write_db(u),
    r"db\projectiles_tables\my_projectiles": write_db(p),
    r"db\gun_type_to_projectiles_tables\my_gun_type_to_projectiles": write_db(g),
})
```

## 常见注意事项

- **整表覆盖**：Mod pack 里放的是整张表的完整拷贝。两个 `type=3` Mod 若包含同一张 `db` 表，只有其中一个会生效。
- **炮弹共用**：`cannon_6_pounder_cannister` 等基础炮弹由多国共用。只想调整单个国家时，必须先复制新炮弹行再改对应炮种指向。
- **文件锁定**：游戏运行时无法覆盖 `data\` 中的 `.pack`，请先完全退出游戏再打包或安装。
- **数值上限**：`core_marksmanship` 与 `core_loading_skill` 建议封顶 `100`。
- **面板加成差异**：兵种卡显示数值会受将军、科技、建筑与经验影响。核对改动时优先对比精准、装填、近战攻击与冲锋加成。
- **往返校验**：`ntw.load()` 会自动执行读写往返字节校验。若游戏更新导致报错，说明表结构变化，请停止硬打包。
- **已知可疑项**：原版 6 磅霰弹 `cannon_6_pounder_cannister` 的 `in_flight_transition` 字段为 `n`（12 磅为空），若有骑炮重新部署后仅播动画不出弹的情况，可在复制的新炮弹行中改为 `None` 测试。
