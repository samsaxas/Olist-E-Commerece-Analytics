# Olist E-Commerce Analytics – Power BI Dashboard

This is a nine-page Power BI report built on the **Brazilian E-Commerce Public Dataset by Olist**. It looks at sales, products, customers, sellers, delivery and customer satisfaction across about 100,000 orders placed between 2016 and 2018.

![Executive Performance](images/02_executive.png)

---

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). The data is real but anonymised: names and company references were removed by Olist.

| File | Records | Description |
|---|---:|---|
| `olist_orders_dataset.csv` | 99,441 | Order status plus purchase, approval, carrier, delivery and estimated dates |
| `olist_order_items_dataset.csv` | 112,650 | One row per unit sold: product, seller, price, freight |
| `olist_order_payments_dataset.csv` | 103,886 | Payment method, instalments and value |
| `olist_order_reviews_dataset.csv` | 99,224 | Review score (1–5) and comments |
| `olist_customers_dataset.csv` | 99,441 | Customer per order, unique customer ID, city, state |
| `olist_products_dataset.csv` | 32,951 | Category, photos, weight and dimensions |
| `olist_sellers_dataset.csv` | 3,095 | Seller city and state |
| `olist_geolocation_dataset.csv` | 1,000,163 | Zip prefix → latitude / longitude |
| `product_category_name_translation.csv` | 71 | Portuguese → English category names |
| **Total** | **1,550,922** | **9 files** |

**Coverage:** purchases from 04 Sep 2016 to 17 Oct 2018. Sep–Dec 2016 has only 329 orders and Sep–Oct 2018 only 20, so trend and growth charts use the **20 complete months from Jan 2017 to Aug 2018**.

### Data quality notes

| Issue | Treatment |
|---|---|
| `customer_id` is new for every order | `customer_unique_id` is used to count real customers (96,096) |
| 1M geolocation rows but only 19,015 zip prefixes; 42 points fall outside Brazil | Points outside Brazil removed, then reduced to one averaged row per zip prefix |
| 610 products have no category; 2 categories have no English name | Mapped to "Uncategorized", and the missing translations added |
| Spelling errors in the translation file (`costruction`, `fashio_female`, `home_confort`) | Corrected |
| `review_id` is not unique (789 IDs are linked to 2+ orders) | Kept at review–order grain |
| 8 delivered orders have no delivery date; 188 have out-of-sequence timestamps | Flagged and left out of delivery KPIs, not deleted |
| 775 orders have no item rows (mostly unavailable or cancelled) | Kept in order counts; they contribute no item sales |

No records were deleted from the source files.

---

## Data model

The model is a star schema with `FactOrders` as the order-header table. All relationships are one-to-many and single-direction, and there are no many-to-many relationships.

```
DimDate ──► FactOrders ◄── DimCustomers ◄── DimGeography
              │   │   │
   FactPayments   │   FactReviews
                  ▼
           FactOrderItems ◄── DimProducts ◄── DimCategory
                  ▲
              DimSellers
```

| Table | Grain |
|---|---|
| FactOrders | 1 row per order |
| FactOrderItems | 1 row per unit sold |
| FactPayments | 1 row per payment record |
| FactReviews | 1 row per review–order link |
| DimCustomers / DimProducts / DimSellers / DimCategory | 1 row per key |
| DimGeography | 1 row per Brazilian state, with its region |
| DimDate | 1 row per day, 2016–2018, marked as the date table |

Items, payments and reviews never join directly to each other, so sales and payment values cannot be double-counted.

---

## Dashboard pages

| # | Page | Question answered |
|---|---|---|
| 1 | Company & Business Overview | Who is Olist, what data is used, and which questions are investigated? |
| 2 | Executive Performance | How is the marketplace performing overall? | 
| 3 | Sales & Revenue | What drives sales: seasonality, growth, payment methods, regions? |
| 4 | Products & Categories | Which categories and products contribute most? |
| 5 | Customers | Who are the customers, and how and when do they buy? |
| 6 | Sellers | How concentrated is seller activity? |
| 7 | Delivery & Logistics | How efficiently are orders delivered, and where are they late? |
| 8 | Customer Satisfaction | How is delivery performance associated with review scores? |
| 9 | Insights & Recommendations | What should the business do or investigate next? |

**Features:** page navigation, a "clear all slicers" button, page-specific slicers (year, region, category, order status, payment method, seller state), drill-down from region to state, and 99 DAX measures organised in display folders.

1.

![alt text](image.png) 

2.

![alt text](image-1.png)

3.

![alt text](image-2.png)

4.

![alt text](image-3.png)

5

![alt text](image-4.png)

6.

![alt text](image-5.png)

7.

![alt text](image-6.png)

8.

![alt text](image-7.png)

9.

![alt text](image-7.png)

---

## Key findings

| Area | Finding |
|---|---|
| Scale | 99,441 orders · **R$13.59M item sales** (+R$2.25M freight) · 96,096 unique customers · AOV R$137.75 |
| Growth | Jan–Aug 2018 sales **+137.3%** vs Jan–Aug 2017; monthly peak of R$1.01M in Nov 2017 (busiest day: 24 Nov 2017, 1,176 orders) |
| Payments | Credit card makes up 78.3% of payment value, and 66.9% of card payments are split into instalments |
| Geography | Southeast customers generate 65.4% of item sales; São Paulo alone 38.3% |
| Categories | The top 10 categories make up 62.4% of sales; Health & Beauty leads with R$1.26M |
| Customers | Only **3.1%** of customers ordered more than once |
| Sellers | The top 20% of sellers produce **82.7%** of item sales |
| Delivery | Average delivery is 12.6 days against a 23.7-day estimate; **6.8% of orders arrive late**, rising to 21.4% in Alagoas |
| Satisfaction | Average score 4.09; late orders average **2.27** vs 4.29 for on-time orders (an association, not proven cause) |

---

## Repository structure

```
Olist_Dashboard/
├── Olist_Dashboard.pbip              # open this in Power BI Desktop
├── Olist_Dashboard.SemanticModel/    # model, Power Query, DAX (TMDL)
├── Olist_Dashboard.Report/           # report pages and visuals (PBIR)
├── Data/                             # the 9 Olist CSV files
└── images/                           # dashboard screenshots
```

## How to run

1. Clone or download the repository.
2. Open `Olist_Dashboard.pbip` in an up-to-date Power BI Desktop.
3. **Transform data → Edit parameters → `DataFolder`**: enter the full path to the `Data` folder.
4. **File → Options → Current File → Privacy → Ignore Privacy Levels**.
5. **Refresh**.

> The Kaggle dataset is ~125 MB. If you don't commit the CSVs, download them from Kaggle into `Data/` and keep the original file names.

---

## Limitations

- Product and seller names are not in the dataset, so short ID codes are shown instead.
- There is no cost, commission or margin data. Item sales is not revenue or profit.
- The data is a sample of Olist's orders, not the whole business.
- The review analysis shows correlation only.

## Tools

Power BI Desktop · Power Query (M) · DAX · TMDL / PBIR (Power BI Project format)

## Acknowledgement

Data provided by **Olist** under the [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) licence via Kaggle.
