# Car Sales Analysis

Used-car listings: what is related to price?

![Preview](images/preview.jpg)

## Key findings
- The data had 9,576 listings. After cleaning (duplicates, zero prices, impossible engine sizes, missing values) 9,455 remained.
- The median price is 9,500 (dataset currency). The mean is 16,260, pulled up by luxury cars, so the median is the better summary.
- Volkswagen is the most listed brand (927 ads), followed by Mercedes-Benz and BMW. Sedans and petrol cars dominate.
- Price rises with engine size (correlation +0.46) and manufacturing year (+0.40), and falls with mileage (-0.34).
- Among Volkswagen models, Touareg is the most expensive and Golf IV the cheapest.

## What I did
- Data cleaning with documented rules for each problem
- Feature engineering: car age, price category, mileage category
- Exploratory analysis with bar, pie, box, scatter and regression plots, and a correlation heatmap
- A Volkswagen case study and business recommendations for banks, insurers and dealers

## Project files
- `car_sales_analysis.ipynb`: the full analysis
- `reports/car_sales_full_presentation.pdf` (11 slides, full analysis)
- `reports/car_sales_client_presentation.pdf` (7 slides, summary for a client)
- `data/`: the dataset

## How to run
```bash
pip install -r requirements.txt
jupyter notebook car_sales_analysis.ipynb
```

## Data
The listings file was provided by the course instructor. It is used here for learning purposes only.

## Limitations
No information about car condition or location. Some zero prices were estimated from similar cars. Correlation does not prove cause.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn

## Author
Mena Allah Alsaidi · [GitHub](https://github.com/menaaalsaidi21-web)
