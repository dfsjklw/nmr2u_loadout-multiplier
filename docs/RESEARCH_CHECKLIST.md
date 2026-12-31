# 逆向与调查清单 (`loadout-multiplier`)

开始编写 `src/mod.cpp` 前，需要优先在游戏进程 / 资源中确认以下问题：

## 1. 开局带入物品的生成时机与入口
- [ ] 查找玩家开局发包（Responder / Loadout / StartingInventory）相关类与函数：
  - `AKPlayerController` / `AKGameMode` / `UKInventoryComponent` / `UKLoadoutComponent`
  - 出生时发放初始装备的函数及 `Loadout` DataTable / DataAsset
- [ ] 确认 `nmrih2_unchained` 的 `core/backend.h` 或 responder sheet 中是否已经包含初始携带物品清单（`unchained-responder`）。
- [ ] 确认多人联机下房主修改开局发放数量后，客户端背包是否通过正常复制（replication）自动同步。

## 2. 三类物品的分类方式
- [ ] 确认物品描述符（`UKItemDescriptor` 或 `UDataTable` 行）中可用的分类字段 / GameplayTag：
  - **医疗（Medical）**：绷带、医疗包、止痛药/方阵药丸（Phalanx）、解毒/疫苗等
  - **投掷物（Throwables）**：手雷、燃烧瓶、诱饵/闪光/其他投掷类
  - **弹药（Ammo）**：各口径盒装/散装弹药、备弹（确认是否包含弹匣内子弹）
- [ ] 检查是否存在同时命中两个分类标签的物品（确保互斥优先级或明确归类）。

## 3. 数量与堆叠限制
- [ ] 检查物品 `StackSize` / `MaxStackSize` / `Count` 存储位置（`FItemInstance`？`UKAttributeSet_Item`？`UDataTable`？）。
- [ ] 确认 `AKPlayerController` 刚生成但 `api->player()` 尚未返回（玩家未移动）时，能否通过 `UC_JOIN` / `clients` / `PostLogin` 可靠拿到玩家对象。
- [ ] 验证：若开局给予 `3` 倍弹药且超过单格堆叠上限，游戏是自动拆格、截断还是丢失超出部分。
