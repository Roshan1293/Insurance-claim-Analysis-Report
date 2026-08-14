# EIC Motor & Auto Insurance Analysis - Power BI

**Tool:** Power BI, Power Query, DAX  
**Skill:** Insurance Analytics, Financial Analysis, Data Visualization, Risk Assessment  
**Duration:** 2014 - 2018 | **Dataset:** 57K Policies

---

## 📊 Project Overview
This is an interactive data visualization built in Power BI to explore the financial struggles of EIC (Motor & Auto Insurance). 

The goal was to audit 5 years of historical performance from 2014 to 2018 and understand what went wrong with their profitability, claims processing, and risk assessment models.

By breaking down policies, premiums, and claims across different demographics and vehicle types, this project uncovers the root causes behind the company's financial strain.

## 🖼️ Dashboard Preview
![EIC Insurance Dashboard](eic-dashboard.png)

---

## 📈 Key Insights & Financial Struggles

Based on the dashboard analytics, 5 critical factors contributed to EIC's financial difficulties:

- **Unsustainable Premium-to-Claim Ratio:** EIC has paid out **$337.3M** in claims against **$383.9M** in total collected premiums. The "Premium to Claims" ratio sits alarmingly at **113.8%**, indicating the company is struggling to maintain a profitable margin.
- **High-Risk Demographic:** The demographic breakdown shows "Sex 0" is responsible for nearly half of all claims (**49.67%**), suggesting a need for adjusted premium pricing for this cohort.
- **Unprofitable Usage Segments:** The profitability heat map highlights severe operational bleeds. Segments like *General Cartage*, *Fare Paying Passengers*, and *Learners* consistently show deeply unprofitable margins across 2014-2018. 
- **Pricing Misalignment:** The *Premium vs. Claim (averages)* scatter plot reveals dangerous outliers. Specific policy clusters have average claims of **$50K–$150K+** that drastically outweigh the average premium collected.
- **Customer Base vs. Risk:** While *Motor-cycles* make up the largest volume of opened policies (16.2K), claims data shows volatile payout spikes for larger vehicles like Buses and Automobiles between 2015 and 2017. 

---

## 📊 Dashboard Features & KPIs

The dashboard provides an interactive experience to slice and dice the data:

- **Core Financial KPIs:** Policies Opened `57K`, Total Premium `$383.9M`, Total Claims Paid `$337.3M`, Average Premium vs. Claim amounts.
- **Time Intelligence Filters:** Interactive slicer to filter data by **Policy Year (2014 - 2018)** for YoY performance.
- **Customer Distribution:** Bar chart + Treemap for breakdown by vehicle type and top manufacturing makes like Toyota, Bajaj, Isuzu.
- **Trend Analysis:** Stacked Area Chart visualizing which vehicle categories claimed the most over 5 years.
- **Profitability Matrix:** Color-coded heatmap tracking financial health of different vehicle usage categories over time.

---

## 🛠️ Tools & Technologies Used

- **Microsoft Power BI:** Data modeling, DAX calculations, and interactive visualization.
- **Power Query:** Data cleaning, transformation, and shaping the raw insurance dataset.

---

## 🎯 Business Solution & Impact

After analyzing 5 years of EIC data, the dashboard delivered 3 actionable recommendations:

1.  **Reprice High-Risk Segments:** Increase premiums by 20-30% for "Sex 0" demographic and for unprofitable usages like *General Cartage*. Introduce stricter underwriting rules.
2.  **Fix Pricing Model:** Use scatter plot outliers to rebuild the risk assessment model. Flag policies where `Avg. Claim > 2x Avg. Premium` for immediate repricing.
3.  **Portfolio Optimization:** Reduce exposure to loss-making vehicle types like Buses during 2015-2017 spike years. Focus on profitable segments like *Private* and *Own Goods*.

**Projected Result:** Implementing these changes can potentially bring the Premium-to-Claims ratio down from **113.8% to < 85%**, moving EIC from loss to profitability within 12 months.
