# logs/ 运行记录索引（第二题 个人宏观投研系统）

本目录保存本次项目的关键运行记录，用于体现三个 agent 按入口说明依次执行、各自读取与输出的文件路径，以及两轮试运行的保存结果。项目运行入口与完整流程见 `../README.md`。

> 注：本文中项目内路径（如 `agents/...`、`materials/...`、`results/...`）均相对项目根目录，而非 `logs/` 目录。

## 一、记录文件清单

| 对应阶段 | 文件 | 输入 | 体现的执行顺序与对应输出文件 |
| --- | --- | --- | --- |
| 前期编写（未运行系统） | `2026-12-17-提示词与入口说明编写.md` | 课件 03 与第二题题面要求 | 编写三份提示词与入口说明的设计要点、自查项；本轮不运行 agent，材料与结果目录为空 |
| 第一轮试运行 | `2026-12-17-第一轮试运行记录.md` | 仅 A 组材料 A1—A4 | ① 材料判断 agent → `materials/materials.md`（登记 A1—A4）→ ② 宏观分析 agent → `results/round1/draft.md` → ③ 结果判断 agent → `results/round1/result.md`、`results/round1/result.json`（C1—C7 核查，退回 0 次） |
| 第二轮试运行（信息更新） | `2026-12-17-第二轮试运行记录.md` | B1（同一时点追加）；另读取已保存的 A1—A4 与第一轮结果 | ① 材料判断 agent → `materials/materials.md` 追加 B1（A1—A4 旧卡片未改动）→ ② 宏观分析 agent → `results/round2/draft.md`（含相对上一轮变化）→ ③ 结果判断 agent → `results/round2/result.md`、`results/round2/result.json`、`results/comparison_round1_round2.md`（C1—C7 通过，round1 文件未被覆盖） |

## 二、三个 agent 的固定调用顺序（每次运行，详见 `../README.md` 第 2 节）

1. **材料判断 agent**（`agents/01-材料判断.md`）→ 追加保存 `materials/materials.md` → 向宏观分析 agent 交接本轮可用编号；
2. **宏观分析 agent**（`agents/02-宏观分析.md`）→ 保存分析草稿 `results/round{N}/draft.md` → 交结果判断 agent；
3. **结果判断 agent**（`agents/03-结果判断.md`）→ 核验通过后保存 `results/round{N}/result.md`、`results/round{N}/result.json`（第 2 轮起另生成 `results/comparison_round1_round2.md`）。

每份试运行记录内均含「执行顺序、输入输出与对应文件」表，与上表逐行对应；并写明保存位置、校验结果与不覆盖确认。

## 三、使用约定

- 关键任务记录每条一个文件，命名 `YYYY-MM-DD-主题.md`；记明日期、任务、输入、关键结论、**本人作出的重要判断**（采纳 / 否决 / 修改）。
- 本人独立撰写 `README.md` 第 7 节「个人设计说明与人工核对」后，可在对应运行记录中追加留痕（本人判断部分不由 AI 代写）。
- 不要把密钥、账号密码等无关个人资料放进来。
