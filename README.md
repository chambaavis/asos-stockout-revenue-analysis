# ASOS Stockout & Lost Revenue Analysis ##

- I went through 18,378 ASOS product listings in Python to see which brands run out of sizes the most and roughly how much revenue gets left on the table when they do.

![Brand Strategy Scatter Plot](brand_strategy_scatter.png)

## What stood out ##

- Most listings in the cleaned dataset (`brand_counts > 5`) come from ASOS (4,844), Topshop (1,017), New Look (511), River Island (467), and Miss Selfridge (429).
- Single items with the highest estimated lost revenue (`price * Stockout_Count`):
  1. Barbour Beadnell wax jacket in black — £219.0, 9 out-of-stock sizes (£1,971.0)
  2. Topshop premium real leather collared zip jacket — £260.0, 7 out-of-stock sizes (£1,820.0)
  3. ASOS DESIGN premium real leather trench coat — £220.0, 7 out-of-stock sizes (£1,540.0)
  4. ASOS EDITION geo embellished fringe plunge midi — £250.0, 6 out-of-stock sizes (£1,500.0)
  5. Topshop Baggy co-ord jeans in green cord — £50.0, 27 out-of-stock sizes (£1,350.0)
- **Quadrant 1 - Top right (price > £40, stockout rate > 0.40):** `TopshopLove`, `Pull&BearThrow`, `Mango`, `VilaAll`, and `Naked`. People still buy these at higher prices and they sell out fast, so stocking deeper here makes the most sense.
- **Quadrant 2 - Top left (price <= £40, stockout rate > 0.40):** Cheaper items that still move quickly, mostly everyday basics worth keeping topped up.
- **Quadrant 3 - Bottom left (price <= £40, stockout rate <= 0.40):** Where most brands sit—lower price, slower sell-through.
- **Quadrant 4 - Bottom right (price > £40, stockout rate <= 0.40):** Pricier brands sitting on stock that could probably be cleared with markdowns to free up budget for the top-right group.

## Quick notes on the data ##

- Loaded `products_asos.csv` with `on_bad_lines='skip'`, converted `price` to numeric, and dropped missing prices (18,378 rows left).
- Pulled the first word after `'by '` in `description` and cleaned up `New`, `River`, `Miss`, and `TopshopWelcome`, keeping brands with more than 5 listings (and more than 10 on the scatter plot).
- A few scraped descriptions had no space right after the brand name, which is why labels like `TopshopLove`, `Pull&BearThrow`, and `VilaAll` show up that way on the plot.
- `Lost_Revenue` is just a rough estimate assuming one missed sale per `'Out of stock'` size.

## Running it ##
- Built in Google Colab with `pandas`, `matplotlib`, and `seaborn`. Drop `products_asos.csv` into the same folder as `asos_stockout_analysis.ipynb` and run top to bottom (`brand_strategy_scatter.png` saves at 300 DPI).
Built in Google Colab with `pandas`, `matplotlib`, and `seaborn`. Drop `products_asos.csv` into the same folder as `asos_stockout_analysis.ipynb` and run top to bottom (`brand_strategy_scatter.png` saves at 300 DPI).
