<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%B8%89%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=%E6%98%93%E6%96%8B&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院三期（2026年8月）** · 编号 `TS-LSY03-010` · 作者：**易斋**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 龙头猎手 · A 股龙头战法决策 Skill

> 六大模块的龙头战法决策助手，所有判断均可被数据与规则复现。

## 六大模块

| 模块 | 能力 | 脚本 |
|------|------|------|
| 一 · 龙头识别 | 龙头概率评分、板块效应、龙虎榜席位 | `dragon_scorer.py` / `concept_heat.py` / `lhb_analyzer.py` |
| 二 · 买点判断 | 打板 / 低吸 / 竞价的入场条件 | — |
| 三 · 持有与卖出 | 分歧、见顶、格局的退出规则 | — |
| 四 · 仓位计算 | 按龙头概率映射建议仓位 | — |
| 五 · 复盘记录 | 决策链路落地为标准复盘记录 | — |
| 六 · 市场环境 | 全市场最高连板、情绪档位 | `market_env.py` |

## 设计要点

- **量化优先**：每个判断必须附具体数字与阈值，禁止「走势较强」这类无锚表述。
- **概率而非确定性**：输出为概率区间（如「成为龙头的概率约 65%–70%」）。
- **强制前置校验**：涉及买卖建议前必须先跑模块六确认市场情绪档位；
  模块六返回「空仓观望」时，模块二默认给出「不建议入场」，模块三倾向「减仓/清仓」。
- **风险必标注**：每次判断附 1–2 条主要风险点。

## 快速开始

```bash
pip install -r requirements.txt
cp .env.example .env   # 填入 PandaData 凭据

# 1. 先取全市场最高连板
python scripts/market_env.py --date 20250127

# 2. 再做龙头识别（把上一步的 max_streak 传入）
python scripts/dragon_scorer.py --symbol 000001.SZ --theme 国家级 --market-height 5
```

## 免责声明

本项目仅提供分析框架与概率判断，不构成投资建议。
龙头战法在极端行情（股灾、流动性危机）中可能完全失效。用户自担交易风险。

## 风险边界、社区声明与开源协议

- **数据来源**：A-share daily/intraday price, limit-up board, sector/concept, and Dragon-Tiger List (LHB) data accessed via configured market data client (`scripts/data_client.py`).
- **核心假设**：Board height, sector breadth, and historical LHB seat behavior reflect short-term A-share momentum structure.
- **关键参数**：Scoring weights, consecutive limit-up thresholds, sector heat cutoffs, and drawdown/risk-budget rules in `scripts/`.
- **适用限制**：High-momentum limit-up stocks exhibit extreme gap risk, sudden limit-downs, and liquidity dry-ups that rule scores cannot prevent.
- **风险边界**：Strictly a research and post-trade review framework; outputs (including any buy/hold/sell rule labels) are analytical exercises and not investment advice.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **易斋** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
