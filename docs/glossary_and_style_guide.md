# 《拿破仑：全面战争》历史考据汉化术语表与文风指南

本指南用于指导所有翻译批次及两轮三角色审核（军事专家、全战军迷、英文教授），力求还原经典「黄龙骑士团 & 蒹葭汉化」的十九世纪欧洲军事史书质感与地道《全面战争》中文玩家习惯，绝不生硬机翻。

## 一、核心原则（硬性约束）

1. **禁止使用“腾跃兵”/“藤月兵”**：
   - 法军 *Voltigeurs*（含游戏原文拼写错误 `Voltiguers`）一律译为 **「散兵」**（或视具体番号区分，如 `法国散兵` / `散兵`），**严禁出现“腾跃兵”“藤月兵”字样**。
2. **历史场景与玩家直觉并重**：
   - 优先采用中国军事史界与资深《全面战争》玩家通行、顺口、有画面感的译名，避免生僻音译或直译闹笑话。
   - **反例（严禁）**：`Black Watch` → ~~黑表~~（正确：**黑卫士**）；`Foot` → ~~脚~~（正确：**步兵**）；`Razee` → ~~剃平船~~（正确：**削甲重型护卫舰**）；`Horse Artillery` → ~~马炮~~（正确：**骑兵炮**）。
3. **格式标记零差错**：
   - 原文中的 `%d`、`%n`、`%+n`、`%S`、`%%` **原样保留**，绝不能把半角 `%` 改成全角 `％`，也不要改变占位符数量与大小写。
   - 原文中的 `||`（提示框标题与正文的分隔符）数量必须与译文完全一致；单独的 `|` 同理。
   - 原文中的 `\n` 换行尽量保持对应结构。
4. **UI 简洁克制**：
   - 按钮、标签、兵种卡、属性栏务必精炼干脆（例如“解散部队”“自动战斗”“进入战阵”“方阵”“散兵阵形”），避免撑破窄按钮或兵种卡边框。
5. **与兵种属性工具（`ntw.py`）术语统一**：
   - `core_marksmanship`：射击精度 / 精准
   - `core_loading_skill`：装填技术 / 装填速度
   - `melee_attack`：近战攻击
   - `charge_bonus`：冲锋加成
   - `melee_defense`：近战防御
   - `morale`：士气
   - `ammo`：弹药
   - `round_shot`：实心弹
   - `canister`：霰弹
   - `explosive_shell` / `shell`：榴弹 / 爆破弹
   - `carcass`：燃烧弹
   - `chain_shot`：链弹
   - `grape_shot`：葡萄弹
6. **按所属国家译名原则（硬性约束）**：
   - 兵种、战舰、将领（`Gen_*`）、历史人物、王室成员、要塞（`names_forts_*`）与阵营特色建筑必须先核对**所属国家/势力**，采用该国语种与中文军事史通行译名（如西班牙旗舰 *Santísima Trinidad* 译「圣特立达尼号」，俄国元帅 *Prince de Tolly* 译「巴克莱·德·托利亲王」，瑞典将领 *Fredrik* 译「弗雷德里克」而非德式「腓特烈」）。

---

## 二、陆军兵种标准译名（按类别与国家）

### 通用兵种体系
- `Line Infantry`：线列步兵
- `Fusiliers`（线列步兵，法/西/奥）：线列步兵 / 火枪步兵（*注：普鲁士 `Prussian Fusiliers` 在游戏设定中为精锐轻步兵，译作「轻步兵」或「普鲁士火枪轻步兵」以示区别*）
- `Musketeers`（俄/普/通用线列）：火枪步兵 / 线列步兵（结合上下文统一，俄/普常用「火枪步兵」或「线列步兵」）
- `Foot`（英军线列 `Inf_Line_British_Foot`）：英国步兵（或「步兵」，与 `Highland Foot`「高地步兵」、`Light Foot`「轻步兵」对应）
- `Light Infantry` / `Light Foot`：轻步兵
- `Skirmishers` / `Voltiguers` / `Tirailleurs` / `Tiradores`：散兵 / 游击散兵
- `Sharpshooters`：神射手
- `Jägers` / `Jager`：猎兵（奥地利/普鲁士/俄国/拿骚德语传统猎兵）
- `Rifles`：步枪兵（装备线膛枪的精锐轻步兵）
- `Grenadiers`：掷弹兵（法军 `Grenadiers of the Line` 译为「线列掷弹兵」）
- `Militia` / `Militiamen`：民兵
- `Landwehr`：国民防卫军（或「国民防卫军」）
- `Landesschutzen`：乡土射手民兵
- `Opelchenie`（俄国 `Opolcheniye`）：民兵 / 俄国义勇民兵
- `Armed Citizenry` / `Armed Populace`：武装市民 / 武装民众
- `Peasant Levy`：征召农兵
- `Cuirassiers`：胸甲骑兵
- `Carabiniers`：卡宾枪骑兵
- `Dragoons`：龙骑兵
- `Light Dragoons`：轻龙骑兵
- `Dragoon Guards`：近卫龙骑兵
- `Hussars` / `Husares`：骠骑兵 / 轻骑兵（统一使用「骠骑兵」以区分轻龙骑兵）
- `Chasseurs à Cheval`：猎骑兵
- `Chevauxlégers` / `Chevau-Légers`：轻骑兵（或「轻骑兵」/「舍沃轻骑兵」）
- `Lancers` / `Lanceros`：枪骑兵
- `Ulans` / `Uhlans`：乌兰枪骑兵
- `Mounted Rifles` / `Mounted Jägers` / `Mounted Cazadores`：骑马步枪兵 / 骑马猎兵 / 骑马轻步兵（可下马作战的骑马步兵）
- `Foot Artillery`：步兵炮（或「徒步炮兵」，`6-lber Foot Artillery` → `6磅步兵炮`）
- `Horse Artillery`：骑兵炮（`6-lber Horse Artillery` → `6磅骑兵炮`）
- `Howitzer`：榴弹炮（`7-lber Howitzer` → `7磅榴弹炮`，`6-In Howitzer` → `6英寸榴弹炮`）
- `Unicorn`（俄国特色 *Licorne*）：独角兽炮（`10-lber Unicorn` → `10磅独角兽炮`，`20-lber Unicorn` → `20磅独角兽炮`）
- `Rocket Troop`：火箭炮兵（英/奥/普/俄/法康格里夫火箭部队）
- `Bombardment Mortars`：攻城臼炮
- `Grand Battery of the Convention`：国民公会大炮兵连

### 特色兵种与精锐番号考据
- **法国（France）**
  - `Old Guard`：老近卫军
  - `Young Guard`：青年近卫军
  - `Dutch Grenadiers`：荷兰近卫掷弹兵
  - `Guard Seamen`：近卫水兵
  - `Guard Chasseurs à Cheval`：近卫猎骑兵
  - `Grenadiers à Cheval`：近卫骑马掷弹兵
  - `Empress Dragoons`：皇后龙骑兵
  - `Polish Guard Lancers`：波兰近卫枪骑兵
  - `Dutch Guard Lancers`：荷兰近卫枪骑兵
  - `Vistula Uhlans`：维斯瓦乌兰枪骑兵
  - `Chasseurs`：法军轻步兵（或「猎步兵」）
  - `Artillerie à Pied`：近卫步兵炮（或「步兵炮兵」）
  - `Artillerie à Cheval`：近卫骑兵炮（或「骑兵炮兵」）
  - `18th Regiment d’Infanterie de Ligne “The Brave”`：第18线列步兵团“勇敢者”
  - `6th Regiment d’Infanterie Légère`：第6轻步兵团
  - `Contra-Guerillas`：反游击散兵
  - `Dromedary Cavalry`：单峰骆驼骑兵
  - `National Guard`：国民自卫军
- **英国（Great Britain）**
  - `Foot Guards`：近卫步兵团
  - `Coldstream Guards`：冷溪近卫团
  - `Grenadier Guards`：掷弹兵近卫团
  - `42nd Foot (The Black Watch)`：第42步兵团“黑卫士”
  - `88th Foot "Connaught Rangers"`：第88步兵团"康诺特游击兵"
  - `95th Foot`：第95步枪团（游戏键名 `Inf_Skirm_British_95th`）
  - `Life Guards`：皇家近卫骑兵（重骑）
  - `Horse Guards`：蓝衫近卫骑兵
  - `Royal Scots Greys`：皇家苏格兰灰马龙骑兵
  - `Kings German Legion ...`：国王德意志军团……
  - `Fencibles`：地方守备民兵
- **俄罗斯（Russia）**
  - `Pavlovsk Grenadiers`：巴甫洛夫斯克掷弹兵
  - `Lifeguard Foot`：近卫步兵团
  - `Semenovski Lifeguard`：谢苗诺夫斯基近卫团
  - `Lifeguard Horse`：近卫骑兵团
  - `Chevaliers Garde`：骑士近卫团
  - `Lifeguard Cossacks`：近卫哥萨克
  - `Cossack Cavalry`：哥萨克骑兵
  - `Pavlograd Hussars`：巴甫洛格勒骠骑兵
  - `Moscow Musketeers`：莫斯科火枪步兵
  - `17th Jäger Regiment`：第17猎兵团
- **普鲁士（Prussia）**
  - `1st East Prussian Grenadier Battalion`：东普鲁士第1掷弹兵营
  - `8th Life Regiment`：第8禁卫步兵团
  - `Silesian Schuetzen`：西里西亚射手
  - `Brandenburg Uhlans`：勃兰登堡乌兰枪骑兵
  - `Towarczys`：托瓦奇斯枪骑兵（普军收编的波兰传统枪骑兵）
  - `Luetzow's Freikorps`：吕佐自由军团
- **奥地利（Austria）**
  - `1st Regiment Emperor's Own`：皇帝亲卫第1团
  - `Archduke Charles' Legion`：查理大公军团
  - `Archduke Ferdinand Cuirassiers`：斐迪南大公胸甲骑兵
  - `Grenzers`：边防轻步兵（奥地利边境军团）
  - `Windbüchse Jägers`：气枪猎兵（装备吉拉尔多尼连发气枪）
  - `German Grenadiers` / `Hungarian Grenadiers`：德意志掷弹兵 / 匈牙利掷弹兵
  - `47th (Czech) Regiment`：第47（波希米亚）步兵团
- **奥斯曼帝国与埃及（Ottomans / Egypt）**
  - `Nizam-I Cedit ...`：新军……（塞利姆三世欧式改革军队，如「新军步兵」「新军轻步兵」「新军步枪兵」「地方新军」）
  - `Cemaat Janissaries`：苏丹亲兵（或「杰马特苏丹亲兵」，传统近战新军营）
  - `Beylik Janissary Musketeers` / `Grenadiers`：贝伊利克苏丹亲兵火枪手 / 掷弹兵
  - `Silahtar Guard`：西拉塔尔近卫骑兵
  - `Siphai Cavalry`：西帕希骑兵
  - `Deli Horsemen`：德利轻骑兵（“疯子”轻骑兵）
  - `Bashi Bazouks`：巴希巴祖克非正规兵
  - `Azzars`：阿扎尔散兵
  - `Shaturnal Camel Gunners`：沙图尔纳尔骆驼炮骑兵
  - `Mamelukes`：马穆鲁克骑兵
- **西班牙 / 葡萄牙 / 意大利 / 荷兰 / 北欧**
  - `Cazadores`：西/葡轻步兵（或「猎步兵」）
  - `Walloon Guards`：瓦隆近卫步兵
  - `Guardias de Infanteria`：西班牙皇家近卫步兵
  - `Guardias da Corp` / `Garde du Corp`：王室近卫骑兵
  - `Coraceros Espanoles`：西班牙胸甲骑兵
  - `Vélite Grenadiers`：意大利轻装近卫掷弹兵
  - `Guards of Honour`：意大利荣誉近卫骑兵
  - `Dutch Flanquers`：荷兰侧翼轻步兵
  - `Ordenza`：葡萄牙乡勇（*Ordenança*）
  - `Norwegian Ski Troops`：挪威滑雪猎兵

---

## 三、海军舰船标准译名

- `First Rate` / `Second Rate` / `Third Rate` / `Fourth Rate` / `Fifth Rate` / `Sixth Rate`：
  - 一级舰 / 二级舰 / 三级舰 / 四级舰 / 五级舰 / 六级舰（如 `122-gun Heavy First Rate` → `122门炮重型一级舰`，`74-gun Third Rate` → `74门炮三级舰`）
- `Ship-of-the-Line`：风帆战列舰（如 `74-gun Ship-of-the-Line` → `74门炮风帆战列舰`）
- `Frigate`：护卫舰（如 `38-gun Frigate` → `38门炮护卫舰`）
- `Carronade Frigate`：短重炮护卫舰（装备卡隆短重炮 `Carronade`；相关火炮/科技统一译「短重炮」）
- `Razee`：削甲重型护卫舰（由老旧战列舰锯去上层甲板改装而来）
- `Steam Paddle Frigate`：明轮蒸汽护卫舰
- `Steam Ship`：蒸汽战舰（如 `80-gun Steam Ship` → `80门炮蒸汽战舰`）
- `Ironclad`：铁甲舰
- `Corvette`：轻巡防舰（或「轻巡防舰」）
- `Brig`：双桅横帆船
- `Sloop`：单桅纵帆船（或「史卢普战舰」）
- `Galley`：桨帆船
- `Bomb Ketch`：臼炮船
- `Rocket Ship`：火箭舰
- `Indiaman (Trade Ship)`：东印度商船（贸易船）
- `Merchantmen (Trade Ship)`：商船（贸易船）
- `Dhow (Trade Ship)`：三角帆船（贸易船）
- `Santissima Trinidad`：圣特立达尼号（西班牙海军 *Nuestra Señora de la Santísima Trinidad*，四层甲板旗舰；严禁误作英军「圣三一荣冠号」）
- `HMS Elephant`：大象号（英国皇家海军战舰）

---

## 四、主要势力与历史地名（保持经典史学规范）

- `France`：法国；`French Republic`：法兰西共和国
- `Great Britain`：大不列颠（或「英国」）；`British`：英国 / 不列颠
- `Prussia`：普鲁士；`Austria`：奥地利；`Russia`：俄罗斯
- `Ottoman Empire`：奥斯曼帝国；`Spain`：西班牙；`Portugal`：葡萄牙
- `United Provinces` / `Batavian Republic`：荷兰联合省 / 巴达维亚共和国
- `Sweden`：瑞典；`Denmark`：丹麦；`Kingdom of Italy`：意大利王国
- `Napoleon Bonaparte`：拿破仑·波拿巴；`Duke of Wellington`：威灵顿公爵
- `Archduke Charles`：查理大公；`Gebhard von Blücher`：格布哈德·冯·布吕歇尔
- `Mikhail Kutuzov`：米哈伊尔·库图佐夫；`Karl Schwarzenberg`：卡尔·施瓦岑贝格
- `Joachim Murat`：若阿基姆·缪拉；`Michel Ney`：米歇尔·内伊；`Soult`：苏尔特
- 经典战役名：洛迪之战、阿科莱之战、里沃利之战、金字塔之战、马伦哥之战、奥斯特里茨之战、耶拿-奥厄施泰特之战、弗里德兰之战、瓦格拉姆之战、博罗季诺之战、莱比锡会战、滑铁卢之战、特拉法加海战、尼罗河海战等。

---

## 五、输出规范

- 每个批次输出 JSON 字典：`{"原文key或唯一ID": "中文译文"}`，UTF-8 编码。
- 严格保留原有 `key` 不增不减；只翻译值，不改 key。
- 人名、地名间隔号使用中文间隔号 `·`。
- 英文引号 `"` / 中文弯引号 `“` `”` 一律使用**半角直引号 `"`**（原版 `.cuf` 对 `U+201C` / `U+201D` 预设了窄拉丁字形与西文字距，混排在汉字旁容易出现位置偏移）。

---

## 六、v2.1 外交/史学译名规范与热血演说文风准则

本节固化 v2.1 两轮多角色审核（外交史学、英文教授、文学校准、全战玩家语体）达成的硬性规范与文风尺度，后续增补与维护一律遵照执行。

### 1. 君主世系无 `·` 与波旁特例
- 欧洲君主世系称号与王号之间**不加中文间隔号 `·`**（例：`拿破仑一世`、`弗朗茨一世`、`亚历山大一世`、`乔治三世`、`腓特烈·威廉三世`）。
- **法国波旁王朝特例**：按中文史学通行习惯省略「世」字，写作 **「路易十四」「路易十五」「路易十六」「路易十八」**（严禁写作 `路易十四世`、`路易十五世`、`路易十六世`、`路易十八世`）。

### 2. 「兼」字使用边界
- 仅在明确表述兼任官职、双头衔或身兼两职的法定/历史情形下审慎使用「兼」字；不得滥用于并列身份或荣誉头衔。
- 拿破仑与俄国名将经典人物署名范例：
  - `core_s4388`：**「拿破仑·波拿巴，法兰西皇帝与将军」**（不用「兼」）
  - `core_s4273`：**「亚历山大·瓦西里耶维奇·苏沃洛夫亲王，雷姆尼克伯爵，俄国将军」**

### 3. 舰名统一加「号」
- 全部战舰名录（`ships` 表共 2,064 条）及兵种描述、事件、外交文本中的舰名引用**统一以「号」结尾**（例：`蒂尔西特号`、`达埃号`、`胜利号`、`圣特立达尼号`、`布桑托尔号`、`可畏号`、`柏勒洛丰号`、`皇家君主号`、`雷霆号`）。
- 严禁出现 `号号`、`舰号` 等叠词错误；引号置于「号」外侧（统一写作 `"X号"`，而非 `"X"号`）。
- 跨表舰名严格对齐，防止张冠李戴或重名混淆：
  - `HMS Indefatigable` → **「不倦号」**（`Indomptable` → **「不屈号」**）
  - `HMS Swiftsure` → **「疾速号」**（`Speedy` → **「迅捷号」**）
  - `HMS Neptune` → **「涅普顿号」**
  - `Pégase` → **「珀伽索斯号」**
  - `Foudroyant` / `Rayo` → **「雷霆号」**（`Tonnant` → **「雷鸣号」** 以示区分）
- 舰种术语跨表统一：`Bomb Ketch` 一律译 **「臼炮船」**（严禁残存 `臼炮舰`）。

### 4. 俄语父称全译
- 历史名将、重要人物及人物名言署名中的俄语父称一律按标准俄汉音译**全译**并保留 `·` 分隔（如 **「亚历山大·瓦西里耶维奇·苏沃洛夫亲王」**），不得随意省略父称或缩写为单字母。
- 仅英/德文通行以首字母缩写的近代学者/人物（如 `G·W·F·黑格尔`、`C·S·路易斯`、`P·D·詹姆斯`、`罗伯特·E·李`、`查尔斯·W·多伊尔`）保留拉丁首字母。

### 5. 外文格言与口号体例
- 名言、历史事件与演说中的拉丁语、法语、西班牙语等经典格言与口号统一采用 **「精炼中文。（外文原文）」** 体例（中文在前、外文括注在后）：
  - `core_s4649`：`语言被赋予我们，是为了掩饰思想。（La parole nous a été donnée pour déguiser notre pensée）`
  - `p2_events_00422`：`为了帝国的荣耀！（Pour la gloire de l'Empire!）`
  - `p2_events_00444`：`共和国万岁！（Vive la République!）`
  - `p2_events_00461`：`为了自由！（Por la libertad!）`
  - `p2_events_00431`：`"条顿之怒"（Furor Teutonicus）`

### 6. 政体、元帅、邦联、官职与条约规范
- **政体**：`Absolute Monarchy` → **君主专制**；`Constitutional Monarchy` → **君主立宪制**；`Republic` → **共和国**；`Empire` → **帝国**。
- **元帅体系**：`Maréchal d'Empire` → **帝国元帅**；`Field Marshal` → **陆军元帅**；波旁时期 `Maréchal de France` → **法兰西元帅**。
- **邦联与条约**：`Confederation of the Rhine` → **莱茵邦联**（严禁写作 `莱茵联邦`）；经典和约统一使用书名号，如 **《普雷斯堡条约》**、**《枫丹白露条约》**、**《政教协定》**。
- **官职与地名跨表统一**：`Secretary at War` → **军务大臣**（非 `战时大臣`）；`Alvinczi` → **阿尔文齐**；`Vittorio Amedeo` → **维托里奥·阿梅代奥**；`Mantua` → **曼图亚**（统一替代 `曼托瓦`）；`La Belle Alliance` → **美丽联盟农庄**；`Murad Bey` → **穆拉德贝伊**。

### 7. `您` / `你` 语体分层
- **面向玩家的全部系统与界面语域一律使用尊称「您」**：包括 UI、教程（`bt_tutorial`）、顾问建议（`advice`）、系统提示，以及同组战前横幅（`factions_attack/defend_desc` 与 `random_localisation_strings_string_attack/defend_*` 必须 100% 统一为「您」，保留凝练战意句式）。
- **第一/第二人称叙事与对白按身份与关系自然分层**：战前演说面对士卒、敌对通牒/宣战书、历史名言等可按语境使用「你/你们」或尊称「陛下/将军阁下/您」，避免同一对话或同一文本组内「您」「你」混用割裂。

### 8. 文学化润色与 UI 克制分区准则
- **高感染力演说与史诗叙事区**（历史会战演讲 `hb_speeches`、过场字幕 `subtitles`、外交宣战/通牒/和议、战役背景、事件叙述、名言 `quotes_quote`）：追求十九世纪欧洲军事史书与热血演说质感，句式铿锵、文气连贯，允许适度锤炼对仗与节奏；但必须守住 **「信度底线」**——不得因润色导致国家归属丢失（如英舰误作敌舰）、史实错置（如埃及「攻占」误作「光复」、1812 年莫斯科「旧都」误作「都城」、邦克山「失利」软化）、兵器与战术条件矛盾，或提前错置后世典故。
- **禁止过度浮夸与出戏网络语/方言俗词**：避免「震古烁今」「无上绝顶」「碾碎/碾压」「最顶级」「诞世」等网文浮夸词，禁用「一发入魂」「纵马狂飙」「巨无霸」「套路」「照进现实」「门儿都没有」「送上西天」「咱们」「娘们儿」等现代流行语或违和方言；避免 `！！`/`！！！`/`？！` 叠用标点。
- **清除欧化翻译腔**：在建议、UI、外交、兵种列传与科技建筑文本中剔除冗余「进行……」「允许您……」「被……」「作出/做出……」「别忘了」等生硬直译结构。
- **UI 克制与长度安全区**：按钮、标签、兵种卡、属性栏、战前横幅（9–16 字为宜）与过场字幕（控制合理比例）以简洁干脆、不溢出不遮挡为第一优先级，绝不为了堆砌辞藻破坏界面排版。
---

## 七、v2.3 官方全战结算体系与跨表消歧定稿

本节汇总 v2.3 对照《全面战争：战锤3》官方 `local_cn.pack`（212,584 行）与《全面战争：三国》官方中文确定的高可见度用语，以及 28 组 `mappings.json` 跨表拆分后的最终标准译名。

### 1. 九档战斗结算评价（全四字对称体系）

- `Heroic Victory`：**史诗大捷**
- `Decisive Victory`：**酣畅大胜**（同步成就与玩家统计为 `赢得10场酣畅大胜`、`酣畅大胜场次`）
- `Close Victory`：**略处上风**
- `Pyrrhic Victory`：**血战险胜**
- `Draw`：**平局**
- `Valiant Defeat`：**血战惜败**
- `Close Defeat`：**略处下风**
- `Decisive Defeat`：**悲惨失败**
- `Crushing Defeat`：**一败涂地**

### 2. 官方对齐的状态、界面与外交术语

- **疲劳度阶梯**：`Active`（跃跃欲试）、`Tired`（略为疲劳）；保留 `精力充沛`、`气喘吁吁`、`非常疲惫`、`筋疲力尽`。
- **士气阶梯**：`Steady`（军心稳固）、`Shaken`（军心不稳）、`Wavering`（军心动摇）、`Broken`（军心瓦解）。
- **高频界面词**：选项 `Key:`（按键：）、天气 `Dry`（晴朗）、外交 `Your Demands`（我方要求）、`You`（我方）、`vs.`（对阵）、`Buildings Constructed`（建筑完工）、`Next`（下一个）、`Trade route`（贸易路线，涵盖海陆）。
- **跨文件统一**：`Building Browser`（建筑总览）、`Tutorial`（教程）、`Allied`（同盟）、`Region:`（地区：）、`campaign map`（战役地图）、`subterfuge`（谍报）、`grand battery`（大炮兵阵）。

### 3. 重点跨表消歧与实体修正定稿

- `Gunsmith`：随从人物保留 **枪械师**，6 条 1 级军火建筑键及顾问提示/任务文本统一为 **枪匠作坊**。
- `Doctor`：随从人物保留 **医生**，绅士学术荣誉 1 级外号改为 **博士**。
- `Patron`：海军大臣特性保留 **海军资助人**，外交立场改为 **宗主国**。
- `August`：波兰王室人名保留 **奥古斯特**，回合月份改为 **8月**。
- `Lost`（战斗结算与损耗列）：改为 **损失**。
- `Naval Secretary`：随从保留 **海军秘书**，内阁官职改为 **海军部长**。
- `Chancellor`：按职能拆分为 **财政大臣**、**宰相**（俄国政府首脑）、**大法官**（法国司法）。
- `Rektör`：共和国国家元首职务改为 **执政长官**。
- `Clearances`（农业链 2 级）：改为 **圈地牧场**。
- 兵种补漏与修正：共和派 `Horse Guards` 统一为 **蓝衫近卫骑兵**；`88th Foot "Connaught Rangers"` 修正为 **第88步兵团"康诺特游击兵"**。
- 反讽负面特性（半角直引号）：`Fun at Parties`（`"宴会红人"`）、`A Barrel of Laughs`（`"开心果"`）。
