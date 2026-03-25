# 📊 GitHub 金融·股票·量化·交易 知识库

> 收录 GitHub 上与金融、股票、期货、行情、资讯、量化、交易相关的优质开源项目

---

## 🏆 核心项目（按分类）

### 📈 量化交易平台
| 项目 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [vnpy/vnpy](https://github.com/vnpy/vnpy) | 23k+ | Python | **推荐** 基于Python的开源量化交易平台开发框架，支持CTP接口 |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | 10k+ | C#/Python | Lean算法交易引擎，支持多交易所 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 2k+ | Python | Multi-Agents LLM金融交易框架 |

### 🤖 AI量化
| 项目 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [microsoft/qlib](https://github.com/microsoft/qlib) | 20k+ | Python | **推荐** 微软AI量化投资平台，支持ML/RL多种建模方式 |
| [AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) | 10k+ | Python | 金融大语言模型开源项目 |
| [OpenBB-finance/OpenBB](https://github.com/OpenBB-finance/OpenBB) | 30k+ | Python | **推荐** 面向分析师/量化/AI agent的金融数据平台 |

### 📊 财经数据API
| 项目 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [akfamily/akshare](https://github.com/akfamily/akshare) | 20k+ | Python | **推荐** 开源财经数据接口库（A股/期货/宏观等） |
| [yfinance](https://github.com/ranaroussi/yfinance) | 10k+ | Python | Yahoo Finance市场数据Python接口 |
| [waditu/tushare](https://github.com/waditu/tushare) | 10k+ | Python | A股历史数据爬虫接口 |

### 📉 交易工具 & Dashboard
| 项目 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [plotly/dash](https://github.com/plotly/dash) | 25k+ | Python | Python数据可视化Dashboard框架 |
| [backtrader](https://github.com/mementum/backtrader) | 10k+ | Python | 量化回测框架 |

### 📚 学习资源
| 项目 | Stars | 语言 | 说明 |
|------|-------|------|------|
| [stefan-jansen/machine-learning-for-trading](https://github.com/stefan-jansen/machine-learning-for-trading) | 8k+ | Python | 算法交易机器学习教材 |
| [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) | 5k+ | - | Quant量化资源大全列表 |

---

## 🛠️ 快速上手指南

### 1. akshare（A股/期货数据）⭐⭐⭐⭐⭐
```bash
pip install akshare
```
```python
import akshare as ak

# 实时行情
df = ak.stock_zh_a_spot_em()

# 涨停股池
df = ak.stock_zt_pool_em(date="20260325")

# 行业资金流向
df = ak.stock_fund_flow_industry()

# 个股资金流
df = ak.stock_individual_fund_flow(symbol="000001")
```

### 2. vnpy（量化交易平台）⭐⭐⭐⭐
```bash
git clone https://github.com/vnpy/vnpy.git
cd vnpy
pip install vnpy
```
- 支持CTP期货接口
- 支持多策略组合
- 支持回测和实盘

### 3. OpenBB（金融数据分析）⭐⭐⭐⭐⭐
```bash
pip install openbb
pip install openbb[extension]  # 扩展包
```
```python
from openbb import obb

# 股票数据
stock_data = obb.stock.price.historical("AAPL")

# 财务数据
financials = obb.stock.fa.income("AAPL")

# 量化因子
因子数据 = obb.stock因子.get_factor()
```

### 4. qlib（AI量化）⭐⭐⭐⭐
```bash
git clone https://github.com/microsoft/qlib.git
cd qlib
pip install .
```
```python
from qlib.data.dataset import DatasetH
from qlib.data.transform import Drop

# qlib支持：Alpha158、CNE5等因子库
# 支持LightGBM、XGBoost等ML模型
```

### 5. Backtrader（回测）⭐⭐⭐
```bash
pip install backtrader
```
```python
import backtrader as bt

class MyStrategy(bt.Strategy):
    def __init__(self):
        self.sma = bt.indicators.SimpleMovingAverage(self.data, period=15)
    
    def next(self):
        if self.data.close > self.sma:
            self.buy()
        elif self.data.close < self.sma:
            self.sell()

cerebro = bt.Cerebro()
cerebro.addstrategy(MyStrategy)
```

### 6. Tushare（A股数据）⭐⭐⭐
```bash
pip install tushare
```
```python
import tushare as ts
ts.set_token('你的token')
pro = ts.pro_api()

# 日线行情
df = pro.daily(ts_code='000001.SZ', start_date='20260301')
```

---

## 🔗 量化相关MCP工具

### 已有MCP（可直接用）
| MCP | 功能 | 仓库 |
|-----|------|------|
| akshare-stock | A股/期货/宏观数据 | 内置skill |
| mx-finance-data | 财务查数 | clawhub安装 |
| mx-macro-data | 宏观数据 | clawhub安装 |
| tradingview-screener | 多资产筛选 | 内置skill |
| fundamental-stock-picker | 基本面选股 | 内置skill |

---

## 📋 更新日志
- 2026-03-25: 初始化知识库，收录14个核心项目

---

*本知识库由 AI 自动维护，定期更新*
