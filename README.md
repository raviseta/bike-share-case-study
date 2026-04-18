# Cyclistic Bike-Share Analysis

## Overview
A data analytics case study analyzing how **casual riders** and **annual members** use Cyclistic bikes differently. This project follows the Google Data Analytics Capstone process: Ask, Prepare, Process, Analyze, Share, and Act.

**Business Question:** How do annual members and casual riders use Cyclistic bikes differently?

## Tools Used
- **Python** (pandas, matplotlib, seaborn)
- **Jupyter Notebook**
- **VS Code**

---
## Data Source
- **Source:** Motivate International Inc. (Divvy Bikes, Chicago)
- **License:** Public data — [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement)
- **Period:** 12 months of trip data
- **Note:** No personally identifiable information (PII) is included

## Process Summary
### 1. Ask
Defined the business task: identify differences between casual riders and annual members to support a membership conversion marketing strategy.
### 2. Prepare
 **Raw data not included in this repo due to file size**
- Download the data yourself here: [Divvy Trip Data](https://divvy-tripdata.s3.amazonaws.com/index.html)
- Place downloaded & unzipped CSV files into the `data/raw/` folder
- Verified data credibility using ROCCC framework
- Organized raw and processed data into separate folders 
### 3. Process
- Combined 12 CSV files into a single dataframe (~5M+ rows)
- Converted timestamps to datetime format
- Removed rows with missing station names
- Removed rides under 1 minute or over 24 hours
- Added calculated columns: `ride_length`, `day_of_week`, `month`, `hour`
### 4. Analyze
Key metrics calculated by user type:
- Average and median ride length
- Ride count by day of week
- Ride count by month (seasonal trends)
- Ride count by hour of day
- Rideable type preference
### 5. Share
Visualizations created:
- Average ride length: Members vs Casual Riders
- Rides by day of week
- Rides by month
- Rides by hour of day
- Rideable type preference
---
## Key Findings
- **Casual riders take longer rides** on average than members
- **Members ride more on weekdays** — consistent with commute patterns
- **Casual riders peak on weekends and summer months** — leisure-driven usage
- **Members ride year-round** more consistently than casual riders
---
## Top 3 Recommendations
1. **Weekend & Summer Promotions** — Target casual riders during their peak usage periods with discounted annual membership trials
2. **Commuter Value Campaign** — Highlight cost savings of annual membership vs repeated single-ride/day passes for frequent riders
3. **Station-Targeted Digital Ads** — Place digital promotions at top start stations most used by casual riders

## Author
**Ravi Seta**  
Google Data Analytics Certificate — Capstone Case Study 1
