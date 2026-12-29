# Olist 电商订单数据分析

基于巴西电商公开数据集 **Brazilian E-Commerce Public Dataset by Olist** 的订单数据分析项目，使用 Python + pandas 完成数据清洗、多维度分析、配送时效分析与 RFM 用户分层，并输出可视化图表。

## 数据来源

- 数据集：[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)（Kaggle）
- 使用表：`orders`、`order_items`、`order_payments`、`customers`、`products` 及品类翻译表；另用 `orders` 的送达/预计送达时间做配送时效分析。
- 数据需下载后放在 `data/archive/` 目录下（未包含在本仓库中）。

## 分析口径

- 仅分析 **已送达（delivered）** 订单：96,478 单、93,358 名用户
- 时间范围：2016-09-15 至 2018-08-29
- 金额单位为巴西雷亚尔（R$）
- 所有分组统计过滤掉订单数 < 100 的分组，避免小样本误导

## 分析流程

1. **数据读取**：5 张表，ID 字段固定为字符串，时间列解析为 datetime
2. **明细表聚合**：`items` / `payments` 为"一单多行"，先按 `order_id` 聚合为"一单一行"，再与 `orders` 左连接，避免行膨胀导致金额重复
3. **合并与清洗**：左连接 customers；缺失的支付总额用 `商品总额 + 运费总额` 兜底；筛选已送达订单
4. **数据质量校验**：订单无膨胀（`order_id` 唯一）、金额字段无缺失、无 `<=0` 非法金额
5. **时间趋势**：按月汇总订单数、营收、客单价
6. **品类分析**：回到 items 明细粒度，关联商品表与品类翻译表，计算销量/销售额/件单价
7. **地区分布**：按客户所在州统计订单数、营收及占比
8. **配送时效**：实际送达 vs 预计送达，计算配送天数与延迟率，分州、分月统计
9. **RFM 用户分层**：按 `customer_unique_id` 计算 R/F/M 并打分，划分 8 类客户

## 核心发现

| 指标 | 结果 |
|------|------|
| 总订单数（已送达） | 96,478 单 |
| 用户数 | 93,358 人 |
| 总营收 | 15,422,605.23 |
| 客单价 | 均值 159.86 / 中位数 105.28（右偏） |
| 营收峰值月 | 2017-11（7,289 单，约 115.4 万） |
| 销售额最高品类 | `health_beauty`（约 125.9 万） |
| 高单价且走量品类 | `watches_gifts`（件单价 201.14，销量 5,991 件） |
| 订单最多地区 | SP（圣保罗）占订单 42.0%、营收 37.4% |
| 平均配送天数 | 12.1 天（中位数 10.0 天） |
| 延迟订单占比 | 6.77%，延迟订单平均晚到 10.6 天 |
| 复购率（F ≥ 2） | 3.00% |

### 主要结论

- **业务高度集中**：SP 一州贡献约四成订单；`health_beauty`、`watches_gifts` 等头部品类贡献主要销售额，运营资源应优先保障核心地区与头部品类。
- **配送体验有短板**：整体延迟率 6.77%，但 BA、RJ 延迟率超 12%；2018-02 / 2018-03 延迟率分别约 14.1% / 19.0%。
- **复购是最大问题**：复购率仅 3.00%，绝大多数用户只买过一次，需要针对新用户设计复购激励。
- **高价值用户在流失**："一次性高价值流失"用户占人数 22.1% 却贡献 40.0% 营收；"新晋高价值客户"占 15.5% 贡献 28.3% 营收，适合优先做召回与留存。

## 图表

![月度营收趋势](figures/月度营收趋势.png)

![品类销售额Top10](figures/品类销售额Top10.png)

![各州营收Top10](figures/各州营收Top10.png)

![配送时效趋势](figures/配送时效趋势.png)

![RFM客户分层占比](figures/RFM客户分层占比.png)

## 项目结构

```
.
├── analysis.ipynb        # 主分析 notebook（含完整输出与图表）
├── requirements.txt
├── figures/              # 分析图表
├── outputs/              # 汇总结果表
└── data/archive/         # 原始数据（需自行下载，未提交）
```

## 如何运行

```bash
# 1. 创建环境并安装依赖
python -m venv venv
venv\Scripts\activate          # Windows；macOS/Linux 用 source venv/bin/activate
pip install -r requirements.txt

# 2. 下载数据集，解压到 data/archive/ 下
# 3. 打开并运行 analysis.ipynb（VS Code 或 Jupyter）
```

## 环境依赖

- Python 3.12
- pandas 3.1.1、numpy 2.5.5、matplotlib 3.11.2、seaborn 0.13.2

## 备注

- 约 1.4% 的商品行缺少品类信息（1,627 行），量级很小，保留并在结论中注明，未做填充。
- `part1.py`、`part2.py` 为分析过程脚本，核心内容已整合进 `analysis.ipynb`。