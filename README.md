> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

<div align="center">

# ⚡ FlashQuant · A Quant Toolbox Driven by Breaking News

**Multi-source news and sentiment aggregation · Second-level event monitoring · News-sentiment quant strategies**

> Aggregates 35+ financial data sources and uses an impact score to surface "the information that moves prices fastest", with backtests and paper trading running end to end on vnpy.

[![GitHub stars](https://img.shields.io/github/stars/pipi-520/FlashQuant?style=flat-square&logo=github&color=gold)](https://github.com/pipi-520/FlashQuant/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/pipi-520/FlashQuant?style=flat-square&logo=github)](https://github.com/pipi-520/FlashQuant/network/members)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![GitHub last commit](https://img.shields.io/github/last-commit/pipi-520/FlashQuant?style=flat-square)](https://github.com/pipi-520/FlashQuant/commits/master)

[中文](README.md) · [English](README_EN.md)

</div>

---

## ✨ What is this?

`FlashQuant` is an open-source quantitative research toolkit built for A-shares and US equities. It solves one problem:

> **How do you catch the news that moves a stock as fast as possible — and turn it into a signal you can backtest and trade?**

It wires up the entire chain — data collection → sentiment scoring → impact-score ranking → real-time alerts → quant strategy — and runs locally or in the cloud, free and reproducible.

## 🧩 Core features

- **35+ data sources aggregated**: Chinese newswires (Cailianpress Telegraph / Eastmoney 7×24 / Sina / 10jqka / Futu / Wallstreetcn / Jin10) + first-hand English sources (AP / Reuters / Bloomberg) + central banks and macro (Fed / ECB / BOJ / PBoC / FRED / CPI / nonfarm payrolls) + alternative data (Quiver / northbound flows / congressional trades).
- **Pluggable sentiment engine**: `lexicon` offline dictionary (zero dependencies, instant results), `finbert` financial model, `llm` (OpenAI-compatible) — with automatic fallback to the lexicon on failure.
- **Impact-score model**: combines "source authority × breaking-news burst × sentiment intensity × portfolio relevance × topic heat" so that the genuinely important stories rise to the top.
- **Second-level event monitoring**: 15-second polling + deduplication + event keywords → A-share concept/sector boards → individual stocks. Pushes the moment something hits; alerts only, never places orders.
- **Multiple push channels**: WeCom / ServerChan (WeChat) / Telegram / ntfy.
- **Production-ready with vnpy**: a news-sentiment-driven CTA strategy that runs through historical backtests + local paper trading.
- **Ready-to-run deployment**: GitHub Actions daily reports + systemd 24/7 monitoring + Docker, plus one-click and self-check scripts.

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph SRC[Multi-source data]
        CN[Chinese newswires<br/>Cailianpress/Eastmoney/Sina<br/>10jqka/Futu/Jin10]
        EN[First-hand English sources<br/>AP/Reuters/Bloomberg<br/>White House/central banks/FRED]
        ALT[Alternative data<br/>Quiver/northbound<br/>congressional trades]
    end

    subgraph AGG[news_aggregator aggregator]
        FETCH[fetchers.py<br/>fetch and normalize]
        TAG[tagger.py<br/>stock tagging]
        SENT[sentiment.py<br/>lexicon/finbert/llm]
        IMPACT[impact.py<br/>impact-score ranking]
    end

    subgraph APP[Application layer]
        RUN[run.py<br/>daily sentiment report]
        MON[monitor.py<br/>second-level real-time monitoring]
        BOARD[boards.py<br/>event → sector → stock]
    end

    PUSH[Multi-channel push<br/>WeCom/ServerChan/Telegram/ntfy]
    STRAT[vnpy strategy<br/>backtest + paper trading]

    CN & EN & ALT --> FETCH
    FETCH --> TAG --> SENT --> IMPACT
    IMPACT --> RUN --> PUSH
    FETCH --> MON --> BOARD --> PUSH
    SENT --> STRAT
```

## 🚀 Quick start

### 1. Install dependencies (Python 3.12)

```bash
python -m venv .venv
# Windows
.venv\Scripts\python -m pip install -r requirements.txt
# Linux / macOS
.venv/bin/python -m pip install -r requirements.txt
```

### 2. Run a single news aggregation pass + generate the daily report

```bash
python news_aggregator/run.py          # fetch + sentiment scores + impact scores + daily report
python news_aggregator/run.py --push   # also push to WeCom
```

### 3. Start second-level event monitoring (24/7)

```bash
python news_aggregator/monitor.py               # long-running poll (15s by default)
python news_aggregator/monitor.py --once        # run a single round
python news_aggregator/monitor.py --dry-run     # detect only, no push
```

### 4. Run the quant backtest + paper trading

```bash
python scripts/download_data.py       # download market data
python scripts/sentiment_score.py     # generate sentiment scores
python scripts/backtest.py            # vnpy backtest -> results/
python scripts/paper_trade.py         # local paper trading
python scripts/paper_trade.py --reversal   # reversal-factor paper trading (42-stock pool, random control p=0.025)
python scripts/predictive_power.py    # event predictive-power lookback
```

> Research findings at a glance (see the three reports under `results/`):
> At daily frequency, neither the lexicon sentiment scores nor the event signals pass the random-control test; **the short-term reversal factor is significant** (p=0.025),
> but it is sensitive to execution costs (net returns approach zero under retail-level commissions + slippage).

## 📂 Project layout

```
FlashQuant/
├─ news_aggregator/          # 多源聚合 + 实时监测核心
│  ├─ fetchers.py            #   35+ 数据源抓取
│  ├─ sentiment.py           #   lexicon / finbert / llm 情绪后端
│  ├─ impact.py              #   影响分模型（权威/爆发/强度/相关/主题）
│  ├─ boards.py              #   事件 → A股概念/行业板块 → 个股
│  ├─ themes.yaml            #   精选主题事件库（数据驱动，可扩展）
│  ├─ monitor.py             #   秒级实时监测器
│  ├─ run.py                 #   每日聚合 + 日报
│  ├─ tagger.py / push.py    #   标签 / 多通道推送
├─ strategies/               # vnpy CTA 策略
├─ scripts/                  # 行情/情绪/回测/模拟盘/部署脚本
├─ deploy/                   # systemd / Docker 部署
├─ news/                     # 原始新闻归档 + 情绪历史（每日自动累积）
└─ config.yaml               # 统一配置
```

## 🔔 告警示例

```
[事件告警] 创新药/疫苗
主题：创新药/疫苗
命中关键词：FDA / mRNA / 抗癌 / 疫苗
情绪分：+0.620　影响分：0.84
来源：财联社　时间：2026-08-21 20:30:00
原文：美国FDA批准某款mRNA抗癌疫苗三期临床成功……
相关板块：
- 创新药(概念)：恒瑞医药 +2.1%、药明康德 +1.8%
- 疫苗(概念)：智飞生物 +1.5%、沃森生物 +1.2%
```

## 📊 数据源一览

| 类别 | 来源 |
|---|---|
| 中文快讯 | 财联社电报 · 东财 7×24 · 新浪 7×24 · 同花顺 7×24 · 富途牛牛 · 华尔街见闻 · 金十快讯 · 政策公告 |
| 英文一手 | AP · Reuters · AFP · 彭博（Google News RSS） |
| 央行/宏观 | 美联储 · ECB · BOJ · BOE · 中国人民银行 · FRED · 非农/CPI · GDP/PCE · ISM PMI · EIA · OPEC/IEA · CFTC · VIX · AAII |
| 另类数据 | Quiver · 北向资金 · Bargo 国会交易 · SEC EDGAR |
| 行业 | 半导体 · 航运 BDI |
| 地缘/政策 | 白宫 · 中国外交部 · 美国国务院 · 国会听证会 · IMF/世界银行 |

## 🗺️ Roadmap

- [x] 35+ 数据源聚合 + 情绪打分 + 影响分排序
- [x] 秒级事件监测 + 多通道推送
- [x] vnpy 回测 + 模拟盘 + 云部署
- [x] 事件预测力回看（`predictive_power.py`）
- [ ] 事件信号接入模拟盘，形成「捕捉 → 信号 → 交易」闭环
- [ ] 基于回看结果自动调优主题词库与影响分阈值

## 📖 文档

- [README（英文）](README_EN.md)
- [量化策略说明](量化策略说明.md)
- [云部署指南](deploy/README.md)
- [GitHub 炒股实用项目推荐](GitHub炒股实用项目推荐.md)

## 🤝 贡献

欢迎提 Issue / PR。提交前请看 [CONTRIBUTING.md](CONTRIBUTING.md)。

## ⭐ Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=pipi-520/FlashQuant&type=Date)](https://star-history.com/#pipi-520/FlashQuant&Date)

## ⚠️ 免责声明

本项目仅用于**学习与研究**，不构成任何投资建议。股市有风险，入市需谨慎。

## 📄 License

[MIT](LICENSE) © 2026 [pipi-520](https://github.com/pipi-520)

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
