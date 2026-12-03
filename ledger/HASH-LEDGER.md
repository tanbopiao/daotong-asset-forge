# 资产台账（HASH-LEDGER）

每份资产入库登记一行。哈希对资产文件内容计算（sha256，取前 16 位登记，全量哈希存归档索引）。

## 字段

| 字段 | 说明 |
| --- | --- |
| asset_id | 资产唯一 ID（如 DRAMA-012、AESTH-002、CONCEPT-DAO） |
| version | 语义化版本 |
| depends | 依赖元法则（MT-xxx），多个用分号 |
| source | 来源（原创演绎 / 文献基线 / 当代转译） |
| created | 生产时间（绝对日期） |
| hash16 | 内容 sha256 前 16 位 |
| location | 归档位置（仓库路径） |
| notes | 备注（评审记录、演绎标注等） |

## 台账

| asset_id | version | depends | source | created | hash16 | location | notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MAINLINE | 0.1 | MT-003;MT-004 | 原创演绎 | 2026-12-03 | （入库时计算） | mainline/绝地天通主叙事.md | 立项基线 |
| META-LAWS | 0.1 | — | 文献基线+当代转译 | 2026-12-03 | （入库时计算） | meta-laws/meta_laws.csv | MT-006/007 待评审 |
| ENTITIES | 0.1 | 见各行 | 混合 | 2026-12-03 | （入库时计算） | entities/core_entities.jsonl | 首批 20 实体 |
| CONCEPT-DAO | 1.0 | MT-002;MT-004 | 文献基线+当代转译 | 2026-12-03 | 82553e564055a51c | concepts/CONCEPT-DAO.md | 待评审 |
| CONCEPT-QI | 1.0 | MT-002;MT-004 | 文献基线+当代转译 | 2026-12-03 | f8bb019a3f1d72b1 | concepts/CONCEPT-QI.md | 待评审 |
| CONCEPT-XIN | 1.0 | MT-001;MT-005 | 文献基线+当代转译 | 2026-12-03 | 8348eaee339f0660 | concepts/CONCEPT-XIN.md | 待评审 |
| CONCEPT-XING | 1.0 | MT-004;MT-005 | 文献基线+当代转译 | 2026-12-03 | 3b7603e87a4e966c | concepts/CONCEPT-XING.md | 待评审 |
| CONCEPT-TIANREN | 1.0 | MT-001;MT-002 | 文献基线+当代转译 | 2026-12-03 | c289421c6549adbb | concepts/CONCEPT-TIANREN.md | 待评审 |
| AESTH-001 | 1.0 | MT-003;MT-004 | 原创演绎 | 2026-12-03 | 8722ed68bd52dcf1 | aesthetics/AESTH-001.json | 待评审 |
| AESTH-002 | 1.0 | MT-003;MT-001 | 原创演绎 | 2026-12-03 | 64b627d5ca7676c8 | aesthetics/AESTH-002.json | 用户原案，待评审 |
| AESTH-003 | 1.0 | MT-002 | 原创演绎 | 2026-12-03 | 5aaf6737698719d4 | aesthetics/AESTH-003.json | 待评审 |
| STORY-ATOMS | 1.0 | MT-003;MT-004 | 原创演绎 | 2026-12-03 | 83308d4a69c5db20 | story-atoms/story_atoms.md | 四类原子各 5 条 |
| DRAMA-001 | 0.1 | MT-003;MT-001 | 原创演绎 | 2026-12-03 | 38eae32e60cb6f4f | workorders/DRAMA-001.md | 首单试跑，待评审 |
