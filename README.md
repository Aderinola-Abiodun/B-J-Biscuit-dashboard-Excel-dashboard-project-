# B&J-Biscuit-dashboard-Excel-dashboard-project-
The B&J Biscuit Dashboard is a sales and profitability performance tracker built in Microsoft Excel. This dashboard analyses transactional data across multiple United States cities, covering product categories, customer demographics, payment methods, and salesperson performance. This business generated $61.57M in total revenue in the 2024 fiscal year, against $34.78M in costs, yielding a healthy $26.78M profit and a 44% profit margin, indicating a well-managed, profitable retail biscuit operation.


![Biscuit Image](https://img.freepik.com/premium-photo/biscuit-wafer-cream-advertising-design-background_726330-4773.jpg)


## Data Cleaning Steps 
1. Duplicate transaction removal — Raw sales records were checked for duplicate order IDs or repeated entries. Any exact duplicates were removed before aggregation.
2. Standardisation of product categories — Product names and city names that were wrongly spelled or not written properly were adjusted, and I also checked for inconsistencies in the data set.
3. Age grouping — Ages were extracted from the year of birth, and Customer ages were grouped into five defined brackets (15–29, 30–44, 45–59, 60–74, 75–89). 
4. Gender encoding — Gender values were standardised to three categories (Male, Female, Other), and any blank, inconsistent, or free-text gender entries were deleted.
5. Payment method consolidation — Payment types were reduced to exactly four clean categories (Cash, Credit Card, Debit Card, Mobile Payment), removing any non-standard entries such as "bank transfer" or misspellings.
6. Salesperson attribution — Each transaction was linked to a single salesperson record. Transactions with missing salesperson IDs were deleted.
7. Revenue and profit calculations — Derived fields like Total Revenue, Total COGS, Total Profit, and Profit Margin were computed from base fields (unit price, quantity, cost price). 
8. Null and missing value treatment — Key fields like Customer Name, Age, Gender, and Location were checked for blanks. Incomplete records were deleted.
9. Data type formatting — Currency fields were formatted consistently to dollar values, dates standardised to a common format, and numeric fields stripped of text characters.


## Key Performance Indicators (KPIs)
i. **Quantity sold =** 3,050,309 units

ii. **Total COGS =** $34.78M cost of goods

iii. **Total revenue =** $61.57M gross sales

iv. **Total profit =** $26.78M net earnings 

v. **Profit margin =** 44% revenue retained

vi. **Top brand =** Shortbread

vii. **Top location =** San Antonio

viii. **Top customer =** Robert Hernandez

ix. **Top salesperson =** Travis Doyle

x. **Most profitable age group =** 60–74


## Observation 

-- Expensive products generate 90% of revenue: The revenue split between high-price and low-price products is 90% vs 10%, meaning the business depends almost entirely on premium-tier biscuits for income.

-- Male customers dominate spending at 84.4%: Males account for $52.0M of revenue (84.4%), females $5.8M (9.5%), and "Other" $3.8M (6.1%). Female customers are a largely untapped revenue segment. 

-- The 60–74 age group is the most profitable: The 60–74 bracket contributes the highest revenue among age groups at $14.8M, ahead of 45–59 ($14.4M) and 30–44 ($14.8M). The youngest group (15–29) at $12.0M is notably lower.

-- San Antonio leads all cities with $7.3M: San Antonio outperforms all other cities. San Jose and Philadelphia are tied at $6.3M. Chicago and Phoenix are the lowest at $5.7M each, suggesting untapped potential there.

-- All four payment methods are nearly equal: Cash ($15.2M), Credit Card ($15.2M), Debit Card ($15.6M), and Mobile Payment ($15.5M) are remarkably balanced — no single method dominates, suggesting broad payment flexibility.

-- Top customer contributes over 2 times the second best: Robert Hernandez at $845.4K is more than double Alexander Smith ($398.4K). The top 5 customers vary widely, suggesting a risk of revenue concentration at the very top.

-- 44% margin is strong for a consumer goods business: A 44% profit margin in the biscuit sector is well above industry norms (typically 10–20%). This indicates efficient cost management and strong pricing power.

-- 75–89 group contributes the least at $5.6M: The elderly segment (75–89) generates only $5.6M — roughly half of the peak age groups. This may reflect mobility or accessibility barriers rather than low brand preference.

## Conclusion
B&J Biscuit is a financially healthy, high-margin consumer goods business generating $61.57M in revenue with a 44% profit margin, well above typical benchmarks. The business is strongly dependent on its premium (expensive) product tier, which accounts for 90% of revenue, and on male customers, who represent 84.4% of total spend. Geographically, San Antonio is the clear leader, while Chicago and Phoenix are underperforming relative to other cities. The 60–74 age group is the most profitable customer segment, though the 30–44 and 45–59 groups are closely behind, indicating a broad mid-to-senior adult customer base. Payment methods are evenly distributed, suggesting good payment infrastructure. Top salesperson Travis Doyle and top customer Robert Hernandez are each significant enough to the business that their individual performance warrants close monitoring.

## Recommendations
1. Diversify the product revenue mix: The 90/10 split between expensive and less expensive products is a significant concentration risk. If premium product demand softens — due to economic pressure or competition — revenue could drop sharply. B&J should assess whether the less-expensive tier can be reformulated or repositioned to grow its revenue contribution to at least 25–30%.
2. Develop a female customer acquisition strategy: With female customers contributing only 9.5% of revenue despite being a large share of the general population, there is substantial untapped potential. Targeted marketing campaigns, flavour profiling research, and female-oriented packaging or promotions could meaningfully grow this segment.
3. Invest in underperforming cities: Chicago and Phoenix each contribute $5.7M — roughly $1.6M less than the top city. B&J should investigate whether this gap is due to lower market penetration, fewer distribution points, weaker salesforce performance, or demographic mismatch, then deploy targeted city-level growth plans.
4. Protect and nurture the top customer relationship: Robert Hernandez at $845.4K is a disproportionately large single customer. The business should ensure Robert Hernandez has a dedicated account manager, personalised offers, and a retention plan — losing this customer would represent a material revenue impact.
5. Build a youth engagement strategy: The 15–29 age group generates the lowest revenue at $12.0M. As older high-spending cohorts age out, the business needs a pipeline of younger loyal customers. Initiatives like social media marketing, campus or event presence, and affordable entry-level product lines could begin building this cohort now.
6. Explore the 75–89 accessibility gap: The sharp drop in revenue from the 60–74 group ($14.8M) to the 75–89 group ($5.6M) may reflect accessibility challenges — e.g., difficulty purchasing online or in-store. Home delivery partnerships, simplified ordering, or senior-specific promotions could help capture more spending from this group.
