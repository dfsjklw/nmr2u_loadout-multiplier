# 功能规格书：开局带入物品数量倍率 (`loadout-multiplier`)

## 1. 目标

为房主（`Side=host`）提供**仅限三类**开局带入物品的数量倍率调整功能，三者彼此独立配置：
1. **医疗（Medical）**
2. **投掷物（Throwables）**
3. **弹药（Ammo）**

## 2. 配置项设计（游戏内 `mod.ini` 配置页）

- `MedicalMultiplier` (`number`, default `1`, min `0`, max `10`, step `0.25`)：开局带入的医疗物品数量倍率
- `ThrowableMultiplier` (`number`, default `1`, min `0`, max `10`, step `0.25`)：开局带入的投掷物数量倍率
- `AmmoMultiplier` (`number`, default `1`, min `0`, max `10`, step `0.25`)：开局带入的弹药数量倍率
- `LogReport` (`bool`, default `0`)：开启时在 `unchained.log` 打印每位玩家开局发放的三类物品分类结果、原始数量与倍率后数量
- 聊天命令：`!loadout`（打印当前倍率与最近一次开局发放统计）

> 明确**不**添加武器本体数量、背包格数、负重、地图刷物资等超出“开局带入三类物品数量”的杂项配置。

## 3. 边界行为与实现约束

1. **防重复乘算**：每个玩家（或每次开局出生）只应用一次；需要处理重开、切图（`UC_LEVEL`）、角色重生/中途加入（`UC_JOIN`）等场景。
2. **取整策略**：数量为整数，建议在 `SPEC` 中统一确定（例如 `std::round` 或 `std::ceil`，当 `multiplier > 0` 且原数量 `> 0` 时至少保留 `1` 个；`multiplier == 0` 时为 `0` / 不发放）。
3. **堆叠上限（`MaxStackSize`）与背包容量**：
   - 若放大后的数量超过单格 `MaxStackSize`，需确认是自动拆分多格（受背包剩余格数限制）还是钳制/临时放宽。
   - 若放宽堆叠上限，只应对本次开局物品安全生效或明确记录，避免破坏局内拾取逻辑。
4. **严格物品分类**：需要精确区分医疗、投掷物、弹药三类，避免把近战武器、任务道具、工具误算进倍率。
5. **房主守卫**：`if (api->joined()) return;`。
6. **还原能力**：`UC_DISABLE` 时恢复已修改的 CDO/发包表/堆叠属性（如果有改的话）。
7. **本地化**：提供英文 `mod.ini` 与简体中文 `lang/zh-Hans.ini`。
