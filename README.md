<p align="center"><img src="images/header.png" alt="" width="100%"></p>

# Stock planning: from sales forecast to safety stock

Decides **how much of each product an online gift shop should buy every month**, balancing the cost of losing sales and the cost of keeping stock.

A forecast alone does not answer this question. Buying only the forecast, 37% of the products would have a stockout. This project uses the forecast to calculate a safety stock for each product, and shows the result in money.

![Total cost of each policy](images/total_cost.png)

## Result

The test simulates three monthly orders, in August, September and October 2011, with about 2,800 products in each one.

| | Average, best case | Model | Gain |
|---|---|---|---|
| Forecast error (units per product) | 179 | 157 | 12% less |
| Products without stockout | 86% | 95% | +9 points |
| Money in stock, at cost | £2.93 million | £2.52 million | 14% less |
| **Total cost per purchase cycle** | **£110 thousand** | **£80 thousand** | **27% less** |

"Average, best case" is a moving average plus the best number of extra weeks of stock, chosen after seeing the results. In real life the buyer would not have this advantage.

- **Same demand served, 36% less stock.** The model does not simply buy more. It moves the stock to the right products.
- **The textbook formula did not work here.** It promises 97% of the products without stockout and delivers 70%.
- **The conclusion holds with other assumptions.** In 9 combinations of margin and cost of stock, the model costs from 20% to 29% less than the best average.

![The model needs less stock](images/less_stock.png)

## What if wholesale orders are placed in advance?

Order lines of 100 units or more are only 1.3% of the lines, but products with these orders make 79% of the sales that are still lost. No model can guess the day of a big order, so I studied a change in the business rule: these customers order in advance and the shop does not keep stock for them.

| | All sales | Retail only |
|---|---|---|
| Money in stock, at cost | £2.52 million | £1.93 million |
| Total cost per purchase cycle | £80 thousand | £48 thousand |

The saving is equal to 15% of the wholesale sales, so there is room for a discount. If nobody accepts to order in advance and the stock was already reduced, the cost goes up to £103 thousand.

![General scenario and retail only](images/retail_only.png)

## How it works

1. **Clean the data:** more than 1 million rows with PySpark, without cancellations, postage and fees.
2. **Explore:** season, importance of each product, wholesale orders and weeks without sales.
3. **Forecast:** LightGBM estimates the sales of the next 8 weeks (4 of delivery + 4 until the next order arrives), using 18 features of the past weeks.
4. **Target:** the margin and the cost of stock define how much protection is worth paying for. Here, 97%.
5. **Stock level:** the same model, with quantile regression, estimates the quantity that is enough for each product.
6. **Money:** each policy is compared by the margin lost and the cost of keeping stock.

**No information from the future:** on each purchase day, the model is trained only with periods that were already finished.

## Assumptions

The data has only the sales. These numbers are **assumptions, not information of the company**:

| Assumption | Value |
|---|---|
| Delivery time | 4 weeks |
| Time between orders | 4 weeks |
| Gross margin | 40% |
| Cost of keeping stock | 30% per year |
| Wholesale order | 100 units or more in one order line |
| Missed sales | 100% lost |

## Project structure

```text
├── data/
│   └── raw/                       place for the Kaggle file
├── notebooks/
│   └── stock_planning.ipynb       full analysis, step by step
├── images/                        charts created by the notebook
├── requirements.txt
└── LICENSE
```

## Run it

You need Java 17 for PySpark.

```bash
git clone https://github.com/yuhmoreira/stock-planning-safety-stock.git
cd stock-planning-safety-stock
pip install -r requirements.txt
```

Download `online_retail_II.csv` from [Kaggle](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci), save it in `data/raw` and open `notebooks/stock_planning.ipynb`. The complete run takes about 5 minutes.

The notebook is also on [Kaggle](https://www.kaggle.com/code/moreirarogerson/how-much-to-buy-forecast-and-safety-stock).

## Limitations

- Sales are not demand. If a product was out of stock in 2011, the lost sale is not in the data.
- There are only two autumns in the data, so the model still has difficulty with Christmas products. The notebook shows one of these mistakes.
- The protection was 95%, a little below the target of 97%.
- Very new products, and products without sales in the last 8 weeks, are not in the forecast.
- The data does not say if wholesale customers would accept to order in advance.
- The same autumn was used in my [sales forecast project](https://github.com/yuhmoreira/sales-forecast-pyspark), so it is not a completely new test.

---

Data: [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), UCI Machine Learning Repository, CC BY 4.0.

Made by [Rogerson Moreira](https://github.com/yuhmoreira). MIT License for the code.
