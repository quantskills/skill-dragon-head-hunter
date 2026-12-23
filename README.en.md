[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **易斋** · Program: Cohort 3 (LSY-03) (`TS-LSY03-010`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# Dragon Head Hunter — A-Share Leader Review Skill

A rule-based A-share market-leader (龙头战法) quantitative research and post-trade review toolkit. It decomposes subjective momentum review into six reproducible modules—leader scoring, sector/concept heat, Dragon-Tiger List (龙虎榜) seat profiling, entry/holding checklists, risk-budget sizing, and market-regime diagnostics—backed by modular Python scripts.

## Key Highlights

- Modular Python analyzers for leader scoring, concept heat, LHB seats, and market environment (`scripts/dragon_scorer.py`, `concept_heat.py`, `lhb_analyzer.py`, `market_env.py`).
- Enforces data-backed rule checks instead of discretionary storytelling during limit-up stock reviews.
- Includes `.env.example` and `requirements.txt` for reproducible local setup.

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Top-Level Files & Directories

- `scripts/`
- `.env.example`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `requirements.txt`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: A-share daily/intraday price, limit-up board, sector/concept, and Dragon-Tiger List (LHB) data accessed via configured market data client (`scripts/data_client.py`).
- **Assumptions**: Board height, sector breadth, and historical LHB seat behavior reflect short-term A-share momentum structure.
- **Parameters**: Scoring weights, consecutive limit-up thresholds, sector heat cutoffs, and drawdown/risk-budget rules in `scripts/`.
- **Limitations**: High-momentum limit-up stocks exhibit extreme gap risk, sudden limit-downs, and liquidity dry-ups that rule scores cannot prevent.
- **Risk Boundary**: Strictly a research and post-trade review framework; outputs (including any buy/hold/sell rule labels) are analytical exercises and not investment advice.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **易斋** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).
