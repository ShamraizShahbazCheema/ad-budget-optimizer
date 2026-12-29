# Data dictionary

The data is **simulated** by the notebook. `sample_1000_rows.csv` holds the first 1,000 records so you can see the format. The large files are created when the notebook runs and deleted afterwards.

**One record = one ad's result for one audience group on one day.** The analysis uses 100,000 records covering 2025.

| Column | Type | Meaning |
|---|---|---|
| date | Date | Day of the result |
| campaign | Category | 6 campaigns, such as Eid Sale |
| platform | Category | Facebook, Instagram, Google, TikTok, YouTube |
| age, gender, city, device | Category | Audience group |
| impressions | Number | Times the ad was shown |
| clicks | Number | Clicks on the ad |
| spend | Number | Cost in rupees |
| conversions | Number | Orders |
| revenue | Number | Sales from those orders, in rupees |

All assumptions (cost, click rate, conversion rate, order value, diminishing returns) are at the top of the notebook.
