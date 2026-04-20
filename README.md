# Case Study: Cyclistic Bike-Share Analysis
## Strategic Marketing: Converting Casual Riders to Annual Members

---

**Author:** Thabiso | Data Analyst  
**Contact:** rhythmicsecurity@gmail.com  
**Project Status:** Completed (April 2026)  
**Tools:** Python (Pandas, Matplotlib, Seaborn), Jupyter Notebook, VS Code

---

### 📌 Project Context & Business Background
**The Company:** Cyclistic is a premier bike-share provider in Chicago, Illinois. Since 2016, they have grown into a massive urban utility with a fleet of 5,824 bicycles and 692 geofenced stations.

**The Business Model:** Historically, Cyclistic has appealed to a broad audience by offering flexible pricing:
*   **Casual Riders:** Use the service via single-ride or full-day passes.
*   **Annual Members:** Use the service via a yearly subscription.

**The Strategic Shift:** While casual riders provide significant revenue, Cyclistic’s finance department has identified that **Annual Members are the key to long-term, sustainable profitability.**

**The Marketing Challenge:** The Director of Marketing, Lily Moreno, has moved away from "general awareness" marketing. Instead, she has launched a clear, high-stakes objective: **Convert existing Casual Riders into Annual Members.**

**My Role as Data Analyst:** To support this transition, I was tasked with identifying the distinct "usage fingerprints" of both rider types. By proving *how* and *why* casual riders use the bikes differently, I provided the marketing team with the specific evidence needed to design a conversion campaign that resonates with the leisure-seeking casual rider.

---

## 1. The Data Analysis Process

To ensure a structured and comprehensive analysis, I followed the six steps of the data analysis process: **Ask, Prepare, Process, Analyse, Share, and Act.**

### **Phase 1 & 2: Prepare and Process**
*   **Project Origin:** This project is a capstone for the [Google Data Analytics Professional Certificate](https://www.coursera.org/professional-certificates/google-data-analytics). The business case and scenario are based on the official case study brief provided by the programme.
*   **Data Source:** I utilised Cyclistic’s historical trip data from the previous 12 months. The raw datasets were sourced directly from the [official Divvy Trip Data bucket](https://divvy-tripdata.s3.amazonaws.com/index.html), made available by Motivate International Inc. under a [public data license](https://www.divvybikes.com/data-license-agreement).
*   **Data Integrity:** The dataset was comprehensive, but required significant cleaning. My process, executed in a Jupyter Notebook, involved:
    1.  **Consolidating** 12 separate monthly CSV files into a single master dataset.
    2.  **Treating Missing Values:** Removing over 1.3 million rows with null data to maintain analysis accuracy.
    3.  **Removing Duplicates** and filtering out anomalous rides (e.g., trips lasting less than 60 seconds).
    4.  **Feature Engineering:** Creating new columns for `ride_length`, `day_of_week`, and `hour` to enable deeper trend analysis.
*After processing, a robust dataset of **4,230,217** valid rides was established.*

*For a complete walkthrough of the technical data preparation, please see the `Cyclistic_Analysis.ipynb` file.*

---

## 2. Key Findings & Visualisations (The "Share" Phase)

My analysis revealed four key insights into the behavioural differences between the two rider segments.

### **Finding 1: Annual Members Form the Core, But Casual Riders are a Significant Segment**
**Business Insight:** While annual members make up the majority of rides (59.1%), casual riders still account for a substantial 40.9% of total activity, representing a large, addressable market for conversion.

![Market Share Donut Chart](Visualisations/1_donut_market_share.png)

### **Finding 2: The "Commute vs. Leisure" Divide in Ride Duration**
**Business Insight:** Casual riders' trips are, on average, more than twice as long as members'. This strongly suggests that members use the service for short, efficient commutes, while casuals use it for longer, recreational journeys.

![Average Duration Bar Chart](Visualisations/2_bar_avg_duration.png)

### **Finding 3: Weekday Consistency vs. Weekend Peaks**
**Business Insight:** Ride volume analysis by day of the week confirms the "commute vs. leisure" hypothesis. Annual members exhibit consistent, high usage throughout the work week, whereas casual rider activity surges dramatically on Saturdays and Sundays.

![Weekly Trends Line Chart](Visualisations/3_line_weekly_trends.png)

### **Finding 4: Distinct Daily Peak Hours**
**Business Insight:** The hourly usage data paints a clear picture of daily routines. Annual members show a classic "double-hump" pattern, with peaks during the morning (7-9 AM) and evening (4-6 PM) commute times. Casual riders, however, display a single, broad peak throughout the afternoon, consistent with leisure activities.

![Hourly Peaks Area Chart](Visualisations/4_area_hourly_peaks.png)

---

## 3. Final Recommendations (The "Act" Phase)

Based on these data-driven insights, I propose the following three recommendations to Lily Moreno and the Cyclistic executive team to effectively convert casual riders into annual members:

1.  **Introduce a "Leisure" Membership Tier:** Since casual riders prefer long, weekend rides, a full-priced membership optimised for daily commutes is not a compelling offer. A **"Weekend Warrior"** pass or a membership based on a set number of hours could be a perfect bridge product.

2.  **Launch Duration-Based Marketing Campaigns:** Target casual riders with in-app notifications immediately after they complete a long ride (e.g., >30 minutes). The message should show them exactly how much money they would have saved on that single trip with a membership, making the value proposition tangible and immediate.

3.  **Focus Marketing on Weekend & Leisure Hotspots:** Concentrate digital and physical advertising efforts at stations near parks, beaches, and tourist attractions, specifically on Fridays, Saturdays, and Sundays. The messaging should highlight the freedom of exploring for a full day with a membership, rather than the cost-per-minute anxiety of a single pass.

*For a more detailed, formal business report, please see the `Cyclistic_Analysis_Report.docx` file.*

---