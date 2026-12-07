# The Huaxia Daotong Asset Forge (daotong-asset-forge)

[中文](README.md) | English

Turning cultural heritage from impressions, lectures and sentiment into a cultural-asset engineering discipline that can be produced on a pipeline, distributed, accumulated, iterated, and rights-cleared.

Top-level scheduling: the Golden Circle (Why / How / What); implementation skeleton: a five-layer constraint stack (L0 meta-constitution → L1 ontology modeling → L2 asset pipeline → L3 distribution experience → L4 autonomous closed loop).

## Origin

- Master engineering plan: `docs/华夏道统工程化方案原文.md` (project started 2026-12-03; the original text is truncated at "highest-value direction" item 1 — the ordering has been completed per the plan's logic and confirmed).
- Main narrative anchor: 绝地天通 ("severing the sky-earth connection") — the cosmic order breaks, and humanity sets out to rediscover its connection with heaven and earth, the divine, and itself.

## Layout and usage

| Path | Contents | Usage |
| --- | --- | --- |
| `meta-laws/meta_laws.csv` | Meta-law registry (truth baseline) | Every output must declare the MT-xxx it depends on; new interpretations go through proposal review and never overwrite the baseline directly |
| `mainline/绝地天通主叙事.md` | Main narrative document (gravity center) | All side storylines (Luoding's eight scenic views, the Wen Pagoda park, the goddess genealogy, the young swordsman, etc.) attach to this trunk |
| `entities/core_entities.jsonl` | Core entity table (first batch of 20) | One JSON entity per line; extend using the same field structure |
| `ledger/HASH-LEDGER.md` | Asset ledger (ID/version/hash/archive location) | Every asset gets one row on intake; hashes are computed over the asset file contents |
| `templates/工单-叙事.md` etc. | Three work-order templates (narrative / visual / copy) | Copy a template to start work, then follow "truth check → production → QC → rights-cleared archiving → publish → feedback" |
| `governance.md` | Dual-track collaboration and conflict-escalation rules | How the principle track and the creative track interact, review thresholds, and default adjudication rules |

## Current status

The P0 five-piece set is in place (meta-law table, main narrative, entity table, ledger, work-order templates). Operating principle: run one real work order first and fill gaps as they appear — no aim for fully populated spreadsheets.

## Conventions

- The historical-fact baseline is read-only; the derivative layer is extensible but must be labeled as such, and never passed off as the sole truth.
- This repository is an original engineering framework with no upstream dependencies; its engineering discipline (version control, proposal review, hash ledger) draws on open-source collaboration practice.

## Acknowledgments

- With thanks to the Chinese classics (the *Book of Changes*, *Laozi*, *Zhuangzi*, the various schools, and the ancient mythological corpus) — they are the source of the truth baseline.
- With thanks to the open-source engineering community — the "keep the roots, innovate, consolidate" collaboration paradigm comes from there.

## License

[MIT](LICENSE) © 2026 tanbopiao

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智 AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by YUANSHU</sub></p>
<!-- PORTAL:END -->
