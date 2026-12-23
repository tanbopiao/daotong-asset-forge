# 华夏道统资产工坊（daotong-asset-forge）

[中文](README.md) | English

把「道统」从感悟、讲经、情怀，变成可流水线生产、可分发、可沉淀、可迭代、可确权的文化资产工程。

顶层调度：黄金圈（Why / How / What）；落地骨架：五层约束栈（L0 元宪法 → L1 本体建模 → L2 资产流水线 → L3 分发体验 → L4 自治闭环）。

## 出处

- 工程化总方案：`docs/华夏道统工程化方案原文.md`（2026-12-03 立项，原文在「最高价值方向」第 1 条处截断，排序已按方案逻辑补全并经确认）。
- 主叙事锚点：绝地天通——天地秩序断裂，人重新寻找与天地、神灵、自我的连接。

## 目录结构与用法

| 路径 | 内容 | 用法 |
| --- | --- | --- |
| `meta-laws/meta_laws.csv` | 元法则登记库（真值基线） | 所有产出必须标注依赖的 MT-xxx；新增解读走提案评审，不直接覆盖基线 |
| `mainline/绝地天通主叙事.md` | 主叙事文档（引力中心） | 一切支线（罗定八景、文塔印象园、神女谱系、少年剑客等）挂靠此主干 |
| `entities/core_entities.jsonl` | 核心实体表（首批 20 个） | 每行一个 JSON 实体；扩展时沿用字段结构 |
| `ledger/HASH-LEDGER.md` | 资产台账（ID/版本/哈希/归档位置） | 每份资产入库登记一行；哈希对资产文件内容计算 |
| `templates/工单-叙事.md` 等 | 叙事 / 视觉 / 文案三套工单模板 | 开工复制模板填写，走「真值校验→生产→质检→确权归档→发布→反哺」 |
| `governance.md` | 双轨协同与冲突升级规则 | 义理轨与创作轨的联动、评审门槛、默认裁决规则 |

## 当前状态

P0 五件套已建（元法则表、主叙事、实体表、台账、工单模板）。启动原则：先跑一单真实工单，缺什么补什么，不追求表格铺满。

## 约定

- 史实基线只读；演绎层可扩展且必须标注，不冒充唯一真理。
- 本仓库为原创工程框架，无上游依赖；工程纪律（版本控制、提案评审、哈希台账）借鉴开源协作实践。

## 致谢

- 致谢华夏经典文献（《易》《老》《庄》、诸子与上古神话谱系）——它们是真值基线的源头。
- 致谢开源工程社区——「守根—创新—沉淀」的协作范式由此而来。

## License

[MIT](LICENSE) © 2026 tanbopiao

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is daotong-asset-forge?**
道统资产工坊 daotong-asset-forge (daotong-asset-forge) — 把「道统」变成可流水线生产、可分发、可沉淀、可迭代、可确权的文化资产工程. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
# 工程仓：阅读 README.md 目录结构与用法节；总方案原文在 docs/华夏道统工程化方案原文.md
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
