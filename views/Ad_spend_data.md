# View Queries: Ad_spend_data
*Generated: 2025-11-29 13:27:44*
---

**Total Views**: 3

# Views

- [View: Merged_Spend_View](#merged-spend-view)
- [View: Merged_Spend_View_Split](#merged-spend-view-split)
- [View: Merged_Spend_View_Updated](#merged-spend-view-updated)

## View Name: Merged_Spend_View {#merged-spend-view}
**SQL Query**:
```sql
SELECT 
    Channel_name,
    Date,
    Channel_type,
    Channel_code,
    App_name,
    Final_URL_suffix_AFID,
    Country,
    CAST(Amount AS FLOAT64) as Amount,
    Source
FROM `variant-finance-data-project.vatiant_finance_Google_Query_Test.Google_merged_final_spend`

UNION ALL

-- TikTok Ads data
SELECT 
    Channel_name,
    Date,
    Channel_type,
    Channel_code,
    App_name,
    Final_URL_suffix_AFID,
    Country,
    CAST(Amount AS FLOAT64) as Amount,
    Source
FROM `variant-finance-data-project.Tiktok_ad_spend_data.TikTok_merged_spend_view`

UNION ALL

-- Microsoft Ads data
SELECT 
    Channel_name,
    Date,
    Channel_type,
    Channel_code,
    App_name,
    Final_URL_suffix_AFID,
    Country,
    Amount,
    Source
FROM `variant-finance-data-project.MS_ad_spend_data.MS_Merged_Spend_View`

UNION ALL

-- LinkedIn Ads data
SELECT 
    Channel_name,
    Date,
    Channel_type,
    Channel_code,
    App_name,
    Final_URL_suffix_AFID,
    Country,
    Amount,
    Source
FROM `variant-finance-data-project.Linkedin_ad_spend_data.Linkedin_merged_final_spend`

UNION ALL

-- Facebook Ads data
SELECT 
    Channel_name,
    Date,
    Channel_type,
    Channel_code,
    App_name,
    Final_URL_suffix_AFID,
    Country,
    Amount,
    Source
FROM `variant-finance-data-project.Facbook_ad_spend_data.Facebook_Merged_Spend_View`
```

---

## View Name: Merged_Spend_View_Split {#merged-spend-view-split}
**SQL Query**:
```sql
WITH ranked_matches AS (
  SELECT 
    -- All original columns from base table
    base.Channel_name,
    base.Date,
    base.Channel_type,
    base.Channel_code,
    base.App_name,
    base.Final_URL_suffix_AFID,
    base.Country,
    base.Amount,
    base.Source,
    
    -- Additional columns from dimension table
    dim.Product_Name_final,
    dim.Allocation,
    
    -- Calculated allocated spend column
    base.Amount * dim.Allocation AS allocated_spend,
    
    -- Ranking to identify records with highest Start_Date for each base record
    RANK() OVER (
      PARTITION BY 
        base.Channel_name, 
        base.Date, 
        base.Channel_type, 
        base.Channel_code, 
        base.App_name, 
        base.Final_URL_suffix_AFID, 
        base.Country, 
        base.Source
      ORDER BY dim.Start_Date DESC
    ) as start_date_rank
    
  FROM 
    `variant-finance-data-project.Ad_spend_data.Merged_Spend_View_Updated` base
  INNER JOIN 
    `variant-finance-data-project.Ad_spend_data.Dim_spend_split` dim
  ON 
    -- Match App names
    base.App_name = dim.App_Name
    -- Ensure date falls within the valid range
    AND base.Date >= dim.Start_Date
    AND base.Date <= dim.End_Date
)

-- Final result: Keep only records with highest Start_Date (rank = 1)
-- If multiple records have same highest Start_Date, all will be included
SELECT 
  Channel_name,
  Date,
  Channel_type,
  Channel_code,
  App_name,
  Final_URL_suffix_AFID,
  Country,
  Amount,
  Source,
  Product_Name_final,
  Allocation,
  allocated_spend
FROM 
  ranked_matches
WHERE 
  start_date_rank = 1
ORDER BY 
  Date, App_name, Product_Name_final
```

---

## View Name: Merged_Spend_View_Updated {#merged-spend-view-updated}
**SQL Query**:
```sql
SELECT 
  COALESCE(dim.Channel_Name, base.Channel_name) AS Channel_name,
  base.Date,
  COALESCE(dim.Channel_Type, base.Channel_type) AS Channel_type,
  COALESCE(dim.afid_channel, CAST(base.Channel_code AS INTEGER)) AS Channel_code,
  base.App_name,
  base.Final_URL_suffix_AFID,
  COALESCE(dim.Country_Code, base.Country) AS Country,
  base.Amount,
  base.Source
FROM 
  `variant-finance-data-project.Ad_spend_data.Merged_Spend_View` AS base
LEFT JOIN 
  `variant-finance-data-project.Sticky_Data.Sticky_Dim_AFID` AS dim
ON 
  base.Final_URL_suffix_AFID = dim.AFID
```

---

