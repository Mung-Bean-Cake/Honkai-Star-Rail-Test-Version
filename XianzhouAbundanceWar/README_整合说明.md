# 仙舟联盟前传：丰饶民战争 × 崩坏：星穹铁道测试版 — GitHub 整合分支

## 基线与交付形态

- 整合基线：`256d8eed113f113280db3f8135c59623316ebdc0` — `完结撒花`（2026-12-27 上传前再次 fetch；本提交已 rebase 到该最新 main）。
- 本仓库是在该提交之上的单提交分支 `feature/xianzhou-abundance-integration`，未推送、未改写 `main`。
- 上游原有 3886 个跟踪文件全部保留（其中1个定义文件经下方冲突合并）。原安装版工作树共947文件：去掉与上游同名的 descriptor/thumbnail 后并入944个新模组文件，另1个 NGameplay 补丁合并进上游文件；因此本提交相对基线为 947 A + 1 M = 948 个文件。模组身份仍为上游测试版，本整合是上游内容的超集。
- 未把 `install_patch.ps1`、旧补丁 zip、临时诊断日志或 staged 副本当作模组内容提交。

## 适配时的实际冲突处理

1. **`common/defines/NGameplay`**：上游 `DOT_SR_defines.txt` 设置领袖等级/特质上限，我方旧 `zz_xz_ark.txt` 只设置 `DEFAULT_MAX_DISTRICTS_PER_PLANET = 12`。已将后者合入上游文件并移除我方重复定义，避免最后加载者覆盖上游定义的风险。
2. **`DOT_SR_HUMAN1_STRIKEFORCE` 本地化键**：双方各有一个同名键。已将我方两语言键改名为 `FYR7_XZ_EXPEDITIONARY_STRIKEFORCE`（本模组名称、文本不变），上游舰队名保持原样。
3. **`has_nomads_dlc` / `nomad_can_settle_trigger`**：上游最新版把可用起源限定为 `origin_astral_express` 与 `origin_Xianzhou`；我方旧复制版是宽泛原版条件且会按文件顺序覆盖上游。已在我方 `09_scripted_triggers_nomads.txt` 保留上游限定逻辑并加入 `origin_xz_abundance_war`。
4. **后期兼容层**：我方已有的 `zzzz_xz42_arkship.txt` 会委托 `is_civilian/science/military_arkship` 等上游分类器，并补充仙舟三阶舰；`~~~~_xzaw_titan_jiongxing_port.txt` 为晚加载的 Titan/Juggernaut 建造兼容层，已保留其上游分支与仙舟樛星港条件。未删除上游 `~~~_00_compatibility_scripted_triggers.txt`；若实机发现加载顺序不符，应把上述两个仙舟兼容文件排在 `~~~` 之后验证。
5. 其余同名 `on_actions` 键是 Stellaris 的多文件合并入口，不是覆盖；本地化语言根 `l_english/l_simp_chinese` 同理。双方事件命名空间、事件 ID 与独特内容键无交集。

## 验证与边界

- 本分支是**可提交 GitHub 的整合候选**，已做静态校验：路径/大小写冲突、文本括号、文件编码、关键资源引用与冲突合并检查。未替用户 push，也未进行实机双模组回归；上游本身有 2.6GB 游戏资产，GitHub 普通仓库体积限制/是否采用 LFS 由上游仓库既定策略决定。
- 需要进一步运行时验收的重点：上游 `has_nomads_dlc` 限定是否影响本模组旧式游牧事件、既有 `fyr7` 月脉冲与上游月脉冲同时启用后的性能、两套仙舟内容在游戏内的叙事/UI重叠。当前整合保留两套内容并存，没有删除或重写上游玩法。
- 完整开发变更史与功能说明见 `XianzhouAbundanceWar/补丁与开发记录.md`；屏蔽原版方舟事件明细见同目录。

## 2026-12-28 PresetFix

在最新 origin/main（a75f3ac0）之上应用 HSR_XZ_PresetFix.zip：origin_xz_abundance_war 的 playable/ai_playable 改用本模组自有的 xzaw_has_nomads_dlc = host_has_dlc(Nomads) 判定，避免与 HSR 重定义的同名 has_nomads_dlc 起源限定产生循环；xz42_alliance 预设 playable 同步改用 xzaw_has_nomads_dlc。新增 common/scripted_triggers/xzaw_preset_dlc.txt，并更新两个目标文件。


## 2026-12-28 Prequel R2

在提交 e51e0939 之上应用 HSR_XZ_Prequel_R2.zip（原包暂存至 incoming/HSR_XZ_Prequel_R2.zip）：合并 fyr7/fyr8/xz55_fort/zz_xz_starskiff 四个独立触发器文件到 common/scripted_triggers/fyr7.txt，后三者留说明注释；f7_active 改用 f7_side、f7_response_ship 改用 f7_military、f7_defense_zone 改用 f7_cluster_system；保留上一版 xzaw_has_nomads_dlc 的起源/预设修复并删除重复的 xzaw_preset_dlc.txt。


## 2026-12-28 CI 中文本地化修复

GitHub Actions 在 c38145c1 上报两处上游中文文本格式错误：erxiangleyuan_Script 中两条本地化被拼在同一行，honkai_star_leader 的 leader_extra_aha_add 多出一个未转义的 ASCII 双引号。已把它们拆成独立条目/移除多余引号，文本内容保留；仓库原 CI 等价的括号、UTF-8 BOM、中文引号检查均通过。


## 2026-12-28 XZ R4 Current

在 f5fdcd21 之上按用户指令删除 interface/customize_species_editors.gui（上游物种编辑界面覆盖），并将 XZ_R4_Current.zip 解压覆盖至 Honkai Star Rail Test Version 根目录：新增 common/scripted_triggers/xzaw_r4_nomads.txt；起源 playable/ai_playable 与预设 playable 改用 xzaw_r4_has_nomads_dlc；预设舰船改为 military_arkship_tier_1；zz_xz_ark.txt 的 is_starting_arkship 由 yes 改为 no。

