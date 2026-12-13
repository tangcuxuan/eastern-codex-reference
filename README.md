# Eastern Codex Open Reference Datasets

Open, machine-readable reference datasets published by **[Eastern Codex](https://easterncodex.com)** — an independent, privacy-first digital archive and calendrical workbench for classical Chinese astrology (BaZi, Zi Wei Dou Shu, Tang Bone Weight) and Ming–Qing bibliographic holdings.

## What Is Included

| File | Description | Live Reference Page |
|---|---|---|
| [`data/glossary-translation-contract.json`](./data/glossary-translation-contract.json) | **77 canonical Chinese Shushu terms** with Traditional/Simplified characters, toned Pinyin, A/B/C translation tiers, 15 mistranslation warnings ("Dangerous Terms"), 10 English False Friends, and 17 Do-Not-Translate terms. | [easterncodex.com/glossary](https://easterncodex.com/glossary) |
| [`data/classical-canon-index.json`](./data/classical-canon-index.json) | **36 classical texts** across *Siku Quanshu* (juan 108–111), Ming–Qing folk treatises, *Zhengtong Daozang*, excavated bamboo strips, and Japanese archival transmissions, plus **15 global public-domain digital library portals**. | [easterncodex.com/canon](https://easterncodex.com/canon) |
| [`data/true-solar-time-benchmarks.json`](./data/true-solar-time-benchmarks.json) | **Calendrical verification test cases** covering exact-minute *Li Chun* solar-term boundaries, China's 1986–1991 historical Daylight Saving Time, far-west longitude cross-day rollbacks, and 23:00 Late Zi transitions. | [easterncodex.com/tools/five-elements](https://easterncodex.com/tools/five-elements) |

## Core Calendrical Boundaries

- **BaZi (Four Pillars / 子平八字)** runs strictly on the **astronomical 24 Solar Terms** (*Li Chun* for the Year Pillar, 12 sectional *Jie* terms for Month Pillars) and **Local Apparent Solar Time** (True Solar Time).
- **Zi Wei Dou Shu (紫微斗数)** and **Tang Bone Weight (袁天罡称骨)** run on the **traditional Chinese lunisolar (lunar) calendar**, with True Solar Time applied before determining the two-hour *Shichen*.

## Citation & License

All datasets in this repository are released under **[CC BY 4.0](./LICENSE)**. Attribution to **Eastern Codex (`https://easterncodex.com`)** is appreciated when reusing the translation contract, bibliographic index, or calendrical benchmarks in academic, software, or AI evaluation workflows.

- Website: https://easterncodex.com
- LLM Index: https://easterncodex.com/llms.txt
- Editorial Contact: `editorial@easterncodex.com`
