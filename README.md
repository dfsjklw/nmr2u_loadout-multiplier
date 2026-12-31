# nmr2u_loadout-multiplier

> 状态：**开发准备阶段**（当前仅包含开发文档、规格设计与开发辅助工具，尚未开始编写 mod 实现代码）

[NMRiH2 Unchained](https://github.com/dysphie/nmrih2_unchained) 的原生 mod 独立仓库，用于分别调整**开局带入物品数量倍率**。

## 核心需求（严格限定三类）

- **医疗物品倍率（Medical）**：独立调整开局带入的医疗物品数量倍率。
- **投掷物倍率（Throwables）**：独立调整开局带入的投掷物数量倍率。
- **弹药倍率（Ammo）**：独立调整开局带入的弹药数量倍率。

> 只包含以上三类独立可配置倍率，不混入其他无关物品或属性调整。

## 文档与工具目录

- [`docs/SPEC.md`](docs/SPEC.md)：详细功能规格、三类倍率配置项与边界行为
- [`docs/DEV_GUIDE.md`](docs/DEV_GUIDE.md)：NMRiH2 Unchained API 12 / build `27282489` 开发规范与常用偏移
- [`docs/RESEARCH_CHECKLIST.md`](docs/RESEARCH_CHECKLIST.md)：开写前需要在游戏中逆向确认的发包/背包/物品分类清单
- [`tools/check_env.ps1`](tools/check_env.ps1)：开发环境自检脚本（SDK / MSVC / Python / 游戏路径）
- [`tools/inspect_exe_offsets.py`](tools/inspect_exe_offsets.py)：PE 时间戳校验及 `sdk/find.py` 封装

## 新会话开发起步

```powershell
powershell -ExecutionPolicy Bypass -File tools\check_env.ps1
```

然后阅读 `docs/SPEC.md` → `docs/RESEARCH_CHECKLIST.md` → `docs/DEV_GUIDE.md` 即可开始实现。
