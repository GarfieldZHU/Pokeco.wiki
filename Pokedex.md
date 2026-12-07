<img src="https://raw.githubusercontent.com/GarfieldZHU/Pokeco/e523ca5fa72b9331ac83a065973540f7e1e418fa/docs/assets/pokeco-logo.png" alt="Pokéco atlas logo" width="88" height="88">

English | [中文](#中文) · [Wiki home](https://github.com/GarfieldZHU/Pokeco/wiki)

**[Open the interactive Pokédex](https://garfieldzhu.github.io/Pokeco/#pokedex)**

Search by national number or Pokémon name. Narrow the list by generation or type, then select a species. The Pokédex runs on GitHub Pages so you can browse the data and follow links between entries.

## Species profiles

The live Pokédex organizes each species into **Profile**, **Distribution**, and **Moves**. Use the variety picker to compare forms with different stats, abilities, or moves.

| Section | What to look for |
| --- | --- |
| Profile | Artwork, types, height, weight, Pokédex text, and abilities, including hidden abilities when the snapshot has them |
| Base stats | A six-axis chart with exact HP, Attack, Defense, Sp. Atk, Sp. Def, and Speed values |
| Evolution | A branching family tree. Select any member to open its profile. |
| Moves | Change the edition or learning method to see what the selected variety learns. Each move links to its source record. |

Try [Eevee #0133](https://garfieldzhu.github.io/Pokeco/#pokedex/133) for a branching family or [Meowth #0052](https://garfieldzhu.github.io/Pokeco/#pokedex/52) to compare regional varieties.

Move availability follows the selected edition’s records. Power, accuracy, and PP use the values in the shared snapshot. Artwork and sprites are linked from [PokéAPI Sprites](https://github.com/PokeAPI/sprites).

## Distribution and encounter records

Open **Distribution** to filter by game, region, method, and condition. Select a mapped location to focus the map. **View on the world map** keeps your species and game filters, and the encounter record links back to that species. Hoenn Routes 124 and 126 have separate mapped underwater areas.

The published PokéAPI snapshot contains 117,585 source encounter rows for 847 species across 627 recorded locations. A version with missing snapshot rows shows a coverage gap. Scarlet / Violet, The Teal Mask and The Indigo Disk still need an encounter source. [Source and coverage guide](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/pokedex-ecology.md)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) published staggered ripples, route framing, and mapped-subarea symbols. Of the 627 recorded locations, 442 have map placements and 185 await placement. The world map now offers Chinese, English and Japanese. All 66 encounter methods and 53 version labels have Chinese and Japanese entries in addition to English. The release adds bilingual labels for 249 conditions and 172 numbered floors. The locale coverage report records remaining fallback labels. [Release status](Atlas-Coverage) · [Translation coverage #50](https://github.com/GarfieldZHU/Pokeco/issues/50)

The selected edition and variety stay active when you go from Distribution to the map, return to the Pokédex, and open Moves. Use the edition comparison to inspect wild, special acquisition and missing records. Alolan Meowth in Ultra Sun and Let’s Go, Eevee! is a published test case. [Edition research](https://github.com/GarfieldZHU/Pokeco/pull/88)

## 中文

[English](#species-profiles) | 中文 · [Wiki 首页](https://github.com/GarfieldZHU/Pokeco/wiki#中文)

**[打开互动图鉴](https://garfieldzhu.github.io/Pokeco/#pokedex)**

可按全国图鉴编号或名称搜索，再按世代、属性筛选。选中物种后，在详情里切换品种，例如喵喵的地区形态。

线上图鉴按「资料」「分布」「招式」组织内容。通过品种选择器可以对比不同形态的数据。

| 区域 | 可以查看 |
| --- | --- |
| 档案 | 插画、属性、身高、体重、图鉴描述和特性，包括快照已收录的隐藏特性 |
| 种族值 | 六维雷达图及 HP、攻击、防御、特攻、特防、速度的具体数值 |
| 进化链 | 分支进化树。点击任一成员即可打开对应图鉴。 |
| 招式 | 按版本和学习方式筛选当前品种的可学招式，点击招式名称可查来源。 |

可以用[伊布 #0133](https://garfieldzhu.github.io/Pokeco/#pokedex/133)查看分支进化，或用[喵喵 #0052](https://garfieldzhu.github.io/Pokeco/#pokedex/52)对比地区品种。

招式习得按版本区分，威力、命中和 PP 来自共用数据快照，图片来自 [PokéAPI Sprites](https://github.com/PokeAPI/sprites)。


### 分布与遭遇记录

打开「分布」后可按版本、地区、方式和条件筛选。选择地点可定位，「在大地图查看」会保留物种和版本筛选，大地图遭遇记录可返回同一图鉴。丰缘 124 和 126 号水路有单独的水下分区定位。

线上 PokéAPI 快照收录 117,585 条遭遇，覆盖 847 个物种和 627 个有记录地点。缺少快照资料的版本会标出覆盖缺口。《朱／紫》《碧之假面》《蓝之圆盘》仍需新增遭遇来源。[资料与覆盖说明](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/pokedex-ecology.md)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) 已发布错峰光环、线路取景和分区标记。627 个已有记录的地点中，442 个有落点，185 个待定位。世界地图可切换简体中文、英语和日语。全部 66 个遭遇方式和 53 个版本标签均提供中英日三语。本次新增 249 个条件和 172 个编号楼层的中日文标签。其余回退到英文的项目记录在语言覆盖报告中。[发布状态](Atlas-Coverage#中文) · [翻译覆盖 #50](https://github.com/GarfieldZHU/Pokeco/issues/50)

从分布切到地图，再回到图鉴并打开招式页时，所选版本和形态会保留。并排对照显示野外与固定遭遇、特殊取得方式及资料缺口。线上已用《究极之日》和《Let’s Go！伊布》的阿罗拉喵喵复验。[版本研究](https://github.com/GarfieldZHU/Pokeco/pull/88)
