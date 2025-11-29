# View Queries: Sticky_Data
*Generated: 2025-11-29 13:28:20*
---

**Total Views**: 37

# Views

- [View: Sales_SS](#sales-ss)
- [View: Sales_SS1](#sales-ss1)
- [View: Sales_SS_API](#sales-ss-api)
- [View: Sales_SS_Merged](#sales-ss-merged)
- [View: Sales_SS_original_API_Merged](#sales-ss-original-api-merged)
- [View: Sticky_Sales_PD_API_V](#sticky-sales-pd-api-v)
- [View: Sticky_Sales_V](#sticky-sales-v)
- [View: Sticky_Sales_V_AT_W_EC](#sticky-sales-v-at-w-ec)
- [View: Sticky_Sales_V_CN_W_EC](#sticky-sales-v-cn-w-ec)
- [View: Sticky_Sales_V_CT_W_EC](#sticky-sales-v-ct-w-ec)
- [View: Sticky_Sales_V_FS_W_EC](#sticky-sales-v-fs-w-ec)
- [View: Sticky_Sales_V_JF_W_EC](#sticky-sales-v-jf-w-ec)
- [View: Sticky_Sales_V_Merged](#sticky-sales-v-merged)
- [View: Sticky_Sales_V_PD_API_W_EC](#sticky-sales-v-pd-api-w-ec)
- [View: Sticky_Sales_V_PD_API_W_EC_test](#sticky-sales-v-pd-api-w-ec-test)
- [View: Sticky_Sales_V_PD_W_EC](#sticky-sales-v-pd-w-ec)
- [View: Sticky_Sales_V_W_EC](#sticky-sales-v-w-ec)
- [View: Sticky_Sales_V_W_EC_Merged](#sticky-sales-v-w-ec-merged)
- [View: Sticky_Sales_V_test](#sticky-sales-v-test)
- [View: Sticky_data_API_Original_V_W_EC_Merged](#sticky-data-api-original-v-w-ec-merged)
- [View: Sticky_data_API_original_AT](#sticky-data-api-original-at)
- [View: Sticky_data_API_original_AT_11](#sticky-data-api-original-at-11)
- [View: Sticky_data_API_original_AT_W_EC](#sticky-data-api-original-at-w-ec)
- [View: Sticky_data_API_original_AT_W_EC_1](#sticky-data-api-original-at-w-ec-1)
- [View: Sticky_data_API_original_CN](#sticky-data-api-original-cn)
- [View: Sticky_data_API_original_CN_W_EC](#sticky-data-api-original-cn-w-ec)
- [View: Sticky_data_API_original_CT](#sticky-data-api-original-ct)
- [View: Sticky_data_API_original_CT_W_EC](#sticky-data-api-original-ct-w-ec)
- [View: Sticky_data_API_original_FS](#sticky-data-api-original-fs)
- [View: Sticky_data_API_original_FS_W_EC](#sticky-data-api-original-fs-w-ec)
- [View: Sticky_data_API_original_JF](#sticky-data-api-original-jf)
- [View: Sticky_data_API_original_JF_W_EC](#sticky-data-api-original-jf-w-ec)
- [View: Sticky_data_API_original_PD_V](#sticky-data-api-original-pd-v)
- [View: Sticky_data_API_original_PD_V_W_EC](#sticky-data-api-original-pd-v-w-ec)
- [View: Sticky_data_API_original_V_Merged](#sticky-data-api-original-v-merged)
- [View: Sticky_data_API_original_merged_TEST_Q](#sticky-data-api-original-merged-test-q)
- [View: sticky_data_merge_data_view_for_validation](#sticky-data-merge-data-view-for-validation)

## View Name: Sales_SS {#sales-ss}
**SQL Query**:
```sql
SELECT 
  s.*,
  a.Product_Name_Final_Main,
  a.Allocation_Percentage ,
  s.Plan_Price_USD * a.Allocation_Percentage AS Plan_Price_Allocated_USD,
  s.Order_Total_USD * a.Allocation_Percentage AS Order_Total_Allocated_USD,
  s.Sales_Tax_Amount_USD * a.Allocation_Percentage AS         Sales_Tax_Amount_Allocated_USD,
  s.Order_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Order_Price_Net_of_Tax_Allocated_USD,
  s.Plan_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Plan_Price_Net_of_Tax_Allocated_USD
 
FROM Sticky_Data.Sticky_Dim_SS a 
LEFT JOIN Sticky_Data.Sticky_Sales_V s
 ON a.Product_Name_Final_SS = s.Product_Name_Final  
 AND s.Date_of_Sale BETWEEN a.Start_Date AND a.End_Date
```

---

## View Name: Sales_SS1 {#sales-ss1}
**SQL Query**:
```sql
WITH Dim_SS_Dedup AS (
    SELECT *
    FROM (
        SELECT 
            a.*,
            ROW_NUMBER() OVER (
                PARTITION BY Product_Name_Final_SS, Start_Date, End_Date
                ORDER BY Start_Date DESC
            ) AS rn
        FROM `Sticky_Data.Sticky_Dim_SS` a
    )
    WHERE rn = 1
)
SELECT 
  s.*,
  d.Product_Name_Final_Main,
  d.Allocation_Percentage,
  s.Plan_Price_USD * d.Allocation_Percentage AS Plan_Price_Allocated_USD,
  s.Order_Total_USD * d.Allocation_Percentage AS Order_Total_Allocated_USD,
  s.Sales_Tax_Amount_USD * d.Allocation_Percentage AS Sales_Tax_Amount_Allocated_USD,
  s.Order_Price_Net_of_Tax_USD * d.Allocation_Percentage AS Order_Price_Net_of_Tax_Allocated_USD,
  s.Plan_Price_Net_of_Tax_USD * d.Allocation_Percentage AS Plan_Price_Net_of_Tax_Allocated_USD
FROM Dim_SS_Dedup d
LEFT JOIN `Sticky_Data.Sticky_Sales_V` s
  ON d.Product_Name_Final_SS = s.Product_Name_Final
 AND s.Date_of_Sale BETWEEN d.Start_Date AND d.End_Date
```

---

## View Name: Sales_SS_API {#sales-ss-api}
**SQL Query**:
```sql
SELECT 
  s.*,
  a.Product_Name_Final_Main,
  a.Allocation_Percentage ,
  s.Plan_Price_USD * a.Allocation_Percentage AS Plan_Price_Allocated_USD,
  s.Order_Total_USD * a.Allocation_Percentage AS Order_Total_Allocated_USD,
  s.Sales_Tax_Amount_USD * a.Allocation_Percentage AS         Sales_Tax_Amount_Allocated_USD,
  s.Order_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Order_Price_Net_of_Tax_Allocated_USD,
  s.Plan_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Plan_Price_Net_of_Tax_Allocated_USD
 
FROM Sticky_Data.Sticky_Dim_SS a 
LEFT JOIN Sticky_Data.Sticky_Sales_PD_API_V s
 ON a.Product_Name_Final_SS = s.Product_Name_Final  
 AND s.Date_of_Sale BETWEEN a.Start_Date AND a.End_Date
```

---

## View Name: Sales_SS_Merged {#sales-ss-merged}
**SQL Query**:
```sql
SELECT 
  s.*,
  a.Product_Name_Final_Main,
  a.Allocation_Percentage ,
  s.Plan_Price_USD * a.Allocation_Percentage AS Plan_Price_Allocated_USD,
  s.Order_Total_USD * a.Allocation_Percentage AS Order_Total_Allocated_USD,
  s.Sales_Tax_Amount_USD * a.Allocation_Percentage AS         Sales_Tax_Amount_Allocated_USD,
  s.Order_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Order_Price_Net_of_Tax_Allocated_USD,
  s.Plan_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Plan_Price_Net_of_Tax_Allocated_USD
 
FROM Sticky_Data.Sticky_Dim_SS a 
LEFT JOIN `Sticky_Data.Sticky_Sales_V_Merged` s
 ON a.Product_Name_Final_SS = s.Product_Name_Final  
 AND s.Date_of_Sale BETWEEN a.Start_Date AND a.End_Date
```

---

## View Name: Sales_SS_original_API_Merged {#sales-ss-original-api-merged}
**SQL Query**:
```sql
SELECT 
  s.*,
  a.Product_Name_Final_Main,
  a.Allocation_Percentage ,
  s.Plan_Price_USD * a.Allocation_Percentage AS Plan_Price_Allocated_USD,
  s.Order_Total_USD * a.Allocation_Percentage AS Order_Total_Allocated_USD,
  s.Sales_Tax_Amount_USD * a.Allocation_Percentage AS         Sales_Tax_Amount_Allocated_USD,
  s.Order_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Order_Price_Net_of_Tax_Allocated_USD,
  s.Plan_Price_Net_of_Tax_USD * a.Allocation_Percentage AS Plan_Price_Net_of_Tax_Allocated_USD
 
FROM Sticky_Data.Sticky_Dim_SS a 
LEFT JOIN Sticky_Data.Sticky_data_API_original_V_Merged  s
 ON a.Product_Name_Final_SS = s.Product_Name_Final  
 AND s.Date_of_Sale BETWEEN a.Start_Date AND a.End_Date
```

---

## View Name: Sticky_Sales_PD_API_V {#sticky-sales-pd-api-v}
**SQL Query**:
```sql
WITH Prev_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated) 
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_Sales_V_PD_API_W_EC_test cl
),
Next_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated)
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_Sales_V_PD_API_W_EC_test cl
),

CL AS (
  SELECT * FROM Sticky_Data.Sticky_Sales_V_W_EC
),
CL_With_Joins AS (
  SELECT 
    CL.*,
    Prev.Date_of_Sale AS Prev_Date_of_Sale,
    Next.Date_of_Sale AS Next_Date_of_Sale
  FROM CL
  LEFT JOIN Prev_bc Prev
    ON CL.Updated_Cust_ID = PREV.Updated_Cust_ID
   AND Prev.Billing_Cycle_Updated = CL.Billing_Cycle_Updated - 1
   AND Prev.rn = 1
  LEFT JOIN Next_bc Next
    ON CL.Updated_Cust_ID = NEXT.Updated_Cust_ID 
   AND Next.Billing_Cycle_Updated = CL.Billing_Cycle_Updated + 1
   AND Next.rn = 1
)
SELECT
  CL.*,

  30 AS Reg_BC_Period,


CASE 
    WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
    ELSE CL.Prev_Date_of_Sale
END AS Privious_BC_date_SOT,


DATE_DIFF(
    CL.Date_Of_Sale,
    CASE 
        WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
        WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
        ELSE CL.Prev_Date_of_Sale
    END,
    DAY
) AS Actual_BC_days_SOT,


CASE 
    WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
         OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
    ELSE 31
END AS Expected_BC_days_SOT,


CASE 
    WHEN (DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
          )
          - CASE 
                WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                     OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
                ELSE 31
            END
        ) = -1 
    THEN 0
    ELSE (
        DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
        )
        - CASE 
            WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                 OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
            WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
            ELSE 31
        END
    )
END AS Delay_days_SOT,

  CL.Next_Date_of_Sale AS Next_BC_date_Actual,

  DATE_ADD(
    CL.Date_Of_Sale,
    INTERVAL (
      CASE 
        WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
        ELSE 30
      END + 1
    ) DAY
  ) AS Next_BC_Date_Calculated,

  CASE 
    WHEN DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    ) = -1 THEN 0
    ELSE DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    )
  END AS Delay_Crystal_Ball

FROM CL_With_Joins CL
```

---

## View Name: Sticky_Sales_V {#sticky-sales-v}
**SQL Query**:
```sql
WITH Prev_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated) 
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_Sales_V_W_EC cl
),
Next_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated)
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_Sales_V_W_EC cl
),

CL AS (
  SELECT * FROM Sticky_Data.Sticky_Sales_V_W_EC
),
CL_With_Joins AS (
  SELECT 
    CL.*,
    Prev.Date_of_Sale AS Prev_Date_of_Sale,
    Next.Date_of_Sale AS Next_Date_of_Sale
  FROM CL
  LEFT JOIN Prev_bc Prev
    ON CL.Updated_Cust_ID = PREV.Updated_Cust_ID
   AND Prev.Billing_Cycle_Updated = CL.Billing_Cycle_Updated - 1
   AND Prev.rn = 1
  LEFT JOIN Next_bc Next
    ON CL.Updated_Cust_ID = NEXT.Updated_Cust_ID 
   AND Next.Billing_Cycle_Updated = CL.Billing_Cycle_Updated + 1
   AND Next.rn = 1
)
SELECT
  CL.*,

  30 AS Reg_BC_Period,


CASE 
    WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
    ELSE CL.Prev_Date_of_Sale
END AS Privious_BC_date_SOT,


DATE_DIFF(
    CL.Date_Of_Sale,
    CASE 
        WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
        WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
        ELSE CL.Prev_Date_of_Sale
    END,
    DAY
) AS Actual_BC_days_SOT,


CASE 
    WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
         OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
    ELSE 31
END AS Expected_BC_days_SOT,


CASE 
    WHEN (DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
          )
          - CASE 
                WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                     OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
                ELSE 31
            END
        ) = -1 
    THEN 0
    ELSE (
        DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
        )
        - CASE 
            WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                 OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
            WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
            ELSE 31
        END
    )
END AS Delay_days_SOT,

  CL.Next_Date_of_Sale AS Next_BC_date_Actual,

  DATE_ADD(
    CL.Date_Of_Sale,
    INTERVAL (
      CASE 
        WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
        ELSE 30
      END + 1
    ) DAY
  ) AS Next_BC_Date_Calculated,

  CASE 
    WHEN DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    ) = -1 THEN 0
    ELSE DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    )
  END AS Delay_Crystal_Ball

FROM CL_With_Joins CL
```

---

## View Name: Sticky_Sales_V_AT_W_EC {#sticky-sales-v-at-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    ATT.*,
    'AT' AS Entity_Name,
    LOWER(TRIM(SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT
      .IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM Sticky_Data.Sticky_AT as ATT
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    COALESCE(CC3.Country_Name, CC2.Country_Name, CC1.Country_Name) AS IP_Country_Name,
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name

  FROM IP_Parse IP

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('AT_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
),

Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
    
         COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     COALESCE(CL.sales_tax_factor,0) as sales_tax_factor,
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('AT_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('AT_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CC_Tax.Country_Code AS Tax_Country_Code,
  CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
  END AS Plan_Price_Native_Currency,

  CL.Order_Total AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    CL.Order_Total,
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  CL.Order_Total,
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      CL.Order_Total,
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  OS.Code AS FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY(CL.Refund_Amount,
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('AT_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('AT_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('AT_', CAST(CAST(CL.Offer_Id AS FLOAT64) AS INT64)) = CONCAT(OFR.Entity, '_', OFR.ID)


LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  ON CONCAT('AT_', CL.Order_Status) = CONCAT('AT_', OS.Order_Status)

WHERE CL.test = 'NO'
and OS.Code in(2,6)
```

---

## View Name: Sticky_Sales_V_CN_W_EC {#sticky-sales-v-cn-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    CN.*,
    'CN' AS Entity_Name,
    LOWER(TRIM(SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN
      .IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM Sticky_Data.Sticky_CN  CN
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    COALESCE(CC3.Country_Name, CC2.Country_Name, CC1.Country_Name) AS IP_Country_Name,
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name

  FROM IP_Parse IP

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('CN_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
),

Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
         COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     COALESCE(CL.sales_tax_factor,0) as sales_tax_factor,
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('CN_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('CN_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CC_Tax.Country_Code AS Tax_Country_Code,
  CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
  END AS Plan_Price_Native_Currency,

  CL.Order_Total AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    CL.Order_Total,
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  CL.Order_Total,
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      CL.Order_Total,
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  OS.Code AS FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY(CL.Refund_Amount,
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('CN_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('CN_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('CN_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  ON CONCAT('CN_', CL.Order_Status) = CONCAT('CN_', OS.Order_Status)

WHERE CL.test = 'NO'
and OS.Code in(2,6)
```

---

## View Name: Sticky_Sales_V_CT_W_EC {#sticky-sales-v-ct-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    CT.*,
    'CT' AS Entity_Name,
    LOWER(TRIM(SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT
      .IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM `Sticky_Data.Sticky_CT`  CT
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    COALESCE(CC3.Country_Name, CC2.Country_Name, CC1.Country_Name) AS IP_Country_Name,
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name

  FROM IP_Parse IP

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('CT_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
),

Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
         COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     COALESCE(CL.sales_tax_factor,0) as sales_tax_factor,
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('CT_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('CT_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CC_Tax.Country_Code AS Tax_Country_Code,
  CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
  END AS Plan_Price_Native_Currency,

  CL.Order_Total AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    CL.Order_Total,
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  CL.Order_Total,
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      CL.Order_Total,
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  OS.Code AS FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY(CL.Refund_Amount,
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('CT_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('CT_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('CT_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  ON CONCAT('CT_', CL.Order_Status) = CONCAT('CT_', OS.Order_Status)

WHERE CL.test = 'NO'
and OS.Code in(2,6)
```

---

## View Name: Sticky_Sales_V_FS_W_EC {#sticky-sales-v-fs-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    FS.*,
    'FS' AS Entity_Name,
    LOWER(TRIM(SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS
      .IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM `Sticky_Data.Sticky_FS`  FS
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    COALESCE(CC3.Country_Name, CC2.Country_Name, CC1.Country_Name) AS IP_Country_Name,
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name

  FROM IP_Parse IP

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('FS_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
),

Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
         COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     COALESCE(CL.sales_tax_factor,0) as sales_tax_factor,
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('FS_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('FS_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CC_Tax.Country_Code AS Tax_Country_Code,
  CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
  END AS Plan_Price_Native_Currency,

  CL.Order_Total AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    CL.Order_Total,
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  CL.Order_Total,
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      CL.Order_Total,
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  OS.Code AS FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY(CL.Refund_Amount,
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('FS_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('FS_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('FS_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  ON CONCAT('FS_', CL.Order_Status) = CONCAT('FS_', OS.Order_Status)

WHERE CL.test = 'NO'
and OS.Code in(2,6)
```

---

## View Name: Sticky_Sales_V_JF_W_EC {#sticky-sales-v-jf-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    JF.*,
    'JF' AS Entity_Name,
    LOWER(TRIM(SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF
      .IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM `Sticky_Data.Sticky_JF`  JF
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    COALESCE(CC3.Country_Name, CC2.Country_Name, CC1.Country_Name) AS IP_Country_Name,
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name

  FROM IP_Parse IP

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('JF_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
),

Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
         COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     COALESCE(CL.sales_tax_factor,0) as sales_tax_factor,
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('JF_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('JF_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CC_Tax.Country_Code AS Tax_Country_Code,
  CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
  END AS Plan_Price_Native_Currency,

  CL.Order_Total AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    CL.Order_Total,
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  CL.Order_Total,
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      CL.Order_Total,
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  OS.Code AS FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY(CL.Refund_Amount,
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('JF_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('JF_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('JF_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  ON CONCAT('JF_', CL.Order_Status) = CONCAT('JF_', OS.Order_Status)

WHERE CL.test = 'NO'
and OS.Code in(2,6)
```

---

## View Name: Sticky_Sales_V_Merged {#sticky-sales-v-merged}
**SQL Query**:
```sql
WITH Prev_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated) 
           ORDER BY Date_of_Sale
         ) AS rn
  FROM `Sticky_Data.Sticky_Sales_V_W_EC_Merged` cl
),
Next_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated)
           ORDER BY Date_of_Sale
         ) AS rn
  FROM `Sticky_Data.Sticky_Sales_V_W_EC_Merged` cl
),

CL AS (
  SELECT * FROM `Sticky_Data.Sticky_Sales_V_W_EC_Merged`
),
CL_With_Joins AS (
  SELECT 
    CL.*,
    Prev.Date_of_Sale AS Prev_Date_of_Sale,
    Next.Date_of_Sale AS Next_Date_of_Sale
  FROM CL
  LEFT JOIN Prev_bc Prev
    ON CL.Updated_Cust_ID = PREV.Updated_Cust_ID
   AND Prev.Billing_Cycle_Updated = CL.Billing_Cycle_Updated - 1
   AND Prev.rn = 1
  LEFT JOIN Next_bc Next
    ON CL.Updated_Cust_ID = NEXT.Updated_Cust_ID 
   AND Next.Billing_Cycle_Updated = CL.Billing_Cycle_Updated + 1
   AND Next.rn = 1
)
SELECT
  CL.*,

  30 AS Reg_BC_Period,


CASE 
    WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
    ELSE CL.Prev_Date_of_Sale
END AS Privious_BC_date_SOT,


DATE_DIFF(
    CL.Date_Of_Sale,
    CASE 
        WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
        WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
        ELSE CL.Prev_Date_of_Sale
    END,
    DAY
) AS Actual_BC_days_SOT,


CASE 
    WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
         OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
    ELSE 31
END AS Expected_BC_days_SOT,


CASE 
    WHEN (DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
          )
          - CASE 
                WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                     OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
                ELSE 31
            END
        ) = -1 
    THEN 0
    ELSE (
        DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
        )
        - CASE 
            WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                 OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
            WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
            ELSE 31
        END
    )
END AS Delay_days_SOT,

  CL.Next_Date_of_Sale AS Next_BC_date_Actual,

  DATE_ADD(
    CL.Date_Of_Sale,
    INTERVAL (
      CASE 
        WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
        ELSE 30
      END + 1
    ) DAY
  ) AS Next_BC_Date_Calculated,

  CASE 
    WHEN DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    ) = -1 THEN 0
    ELSE DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    )
  END AS Delay_Crystal_Ball

FROM CL_With_Joins CL
```

---

## View Name: Sticky_Sales_V_PD_API_W_EC {#sticky-sales-v-pd-api-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    PD.*,
    'PD' AS Entity_Name,
    LOWER(TRIM(SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM `variant_finance_data_project_Sticky_Data_TEST_1.PD_API_V` as PD
  ),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
   
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency

  FROM IP_Parse IP

 
  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('PD_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
    
 
  LEFT JOIN `Sticky_Data.Sticky_Dim_Country_Code` CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN `Sticky_Data.Sticky_Dim_Country_Code` CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateway_API` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity_Name,'_',cast(GT.Gateway_ID as string))
),
Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     COALESCE(cast(cast(CL.sales_tax_factor as float64) as int),0) as sales_tax_factor,
     
     
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('PD_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('PD_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(AF.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_Code, 'OR') AS Tax_Country_Code,
  --Cl.Tax_Country_Code AS Tax_Country_Code,
  --CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  cast(Cast(CL.Order_Total as float64)as int64) AS Order_Total_Native_Currency,
---------------------------------------------------------------------------------------------
  
  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)--if null then 0
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END
 AS Sales_Tax_Amount_Native_Currency,

  
  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  )
 AS Order_Price_Net_of_Tax_Native_Currency,

  
  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)---if null then 0
    )
  END
  
 AS Plan_Price_Net_of_Tax_Native_Currency,

-----------------------------------------------------------------------------------------------------

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN Cast(CL.Sales_Tax_Factor as Float64)
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN Cast(CL.Sales_Tax_Factor as float64)
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  --CL.FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('PD_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('PD_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('PD_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

--LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  --ON CONCAT('PD_', cast(cast(CL.Order_Status as float64) as int64)) = CONCAT('PD_', OS.-Order_Status)

WHERE CL.test = '0'
and CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_Sales_V_PD_API_W_EC_test {#sticky-sales-v-pd-api-w-ec-test}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    PD.*,
    'PD' AS Entity_Name,
    LOWER(TRIM(SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM `variant_finance_data_project_Sticky_Data_TEST_1.PD_API_V` as PD
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency

  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('PD_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
    
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateway_API` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity_Name,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(sales_tax_factor) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
      COALESCE(ST.VAT_Rate,0) as VAT_Rate,
      COALESCE(cast(cast(CL.sales_tax_factor as float64) as int),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL

    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code, 'OR') = CC_Tax.Country_Name

    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('PD_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('PD_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(AF.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_Code, 'OR') AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  cast(Cast(CL.Order_Total as float64)as int64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN Cast(CL.Sales_Tax_Factor as Float64)
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN Cast(CL.Sales_Tax_Factor as float64)
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('PD_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('PD_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('PD_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_Sales_V_PD_W_EC {#sticky-sales-v-pd-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    PD.*,
    'PD' AS Entity_Name,
    LOWER(TRIM(SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM `Sticky_Data.Sticky_PDFinal` PD
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    COALESCE(CC3.Country_Name, CC2.Country_Name, CC1.Country_Name) AS IP_Country_Name,
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name

  FROM IP_Parse IP

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('PD_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
),

Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     COALESCE(CL.sales_tax_factor,0) as sales_tax_factor,
     
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('PD_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('PD_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CC_Tax.Country_Code AS Tax_Country_Code,
  CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
  END AS Plan_Price_Native_Currency,

  CL.Order_Total AS Order_Total_Native_Currency,
---------------------------------------------------------------------------------------------
  
  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR--if null then 0
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END
 AS Sales_Tax_Amount_Native_Currency,

  
  SAFE_SUBTRACT(
    CL.Order_Total,
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  )
 AS Order_Price_Net_of_Tax_Native_Currency,

  
  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END,
      (1 + STL.VAT_Rate)---if null then 0
    )
  END
  
 AS Plan_Price_Net_of_Tax_Native_Currency,

-----------------------------------------------------------------------------------------------------

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  CL.Order_Total,
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      CL.Order_Total,
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  OS.Code AS FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY(CL.Refund_Amount,
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('PD_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('PD_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('PD_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  ON CONCAT('PD_', CL.Order_Status) = CONCAT('PD_', OS.Order_Status)

WHERE CL.test = 'NO'
and OS.Code in(2,6)
```

---

## View Name: Sticky_Sales_V_W_EC {#sticky-sales-v-w-ec}
**SQL Query**:
```sql
WITH IP_Parse AS (
  SELECT 
    PD.*,
    'PD' AS Entity_Name,
    LOWER(TRIM(SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM `Sticky_Data.Sticky_PDFinal` PD
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    COALESCE(CC3.Country_Name, CC2.Country_Name, CC1.Country_Name) AS IP_Country_Name,
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name

  FROM IP_Parse IP

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('PD_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
),

Sales_Tax_Latest AS (
  SELECT 
  
    CL.Order_Id,
    COALESCE(ST.VAT_Rate,0) as VAT_Rate,
    COALESCE(CL.sales_tax_factor,0) as sales_tax_factor,
    ROW_NUMBER() OVER (
      PARTITION BY CL.Order_Id
      ORDER BY ST.From_Date DESC
    ) AS rn
  FROM Country_Lookup_Base CL

  LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
    ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, 'OR') = CC_Tax.Country_Name

  LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
    ON ST.Country = CC_Tax.Country_Code
   AND ST.App_Name = CL.App_Name
   AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
)

SELECT 
  CL.*,
  
  CONCAT('PD_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('PD_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CC_Tax.Country_Code AS Tax_Country_Code,
  CC_Spend.Country_Code AS Spend_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
  END AS Plan_Price_Native_Currency,

  CL.Order_Total AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    CL.Order_Total,
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.SALES_TAX_FACTOR
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  CL.Order_Total,
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      CL.Order_Total,
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN CL.Sales_Tax_Factor
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(CL.Order_Total, 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, CL.Quantity)
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, CL.Quantity)
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  OS.Code AS FINAL_ORDER_STATUS,
  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY(CL.Refund_Amount,
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id AND STL.rn = 1

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON CONCAT('PD_', CL.AFID) = CONCAT(AF.ENTITY, '_', AF.AFID)

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('PD_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Name, AF.Country_name, 'OR') = CC_Tax.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Country_Code CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Name, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('PD_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

LEFT JOIN Sticky_Data.Sticky_Dim_Order_Status OS
  ON CONCAT('PD_', CL.Order_Status) = CONCAT('PD_', OS.Order_Status)

WHERE CL.test = 'NO'
and OS.Code in(2,6)
```

---

## View Name: Sticky_Sales_V_W_EC_Merged {#sticky-sales-v-w-ec-merged}
**SQL Query**:
```sql
SELECT * REPLACE(
  CAST(Time_of_Sale AS TIME) AS Time_of_Sale
)
FROM `Sticky_Data.Sticky_Sales_V_AT_W_EC`
UNION ALL
SELECT *  
FROM `Sticky_Data.Sticky_Sales_V_PD_W_EC`
UNION ALL
SELECT * REPLACE(
  CAST(Time_of_Sale AS TIME) AS Time_of_Sale
)
FROM `Sticky_Data.Sticky_Sales_V_CN_W_EC`
UNION ALL
SELECT * REPLACE(
  CAST(Time_of_Sale AS TIME) AS Time_of_Sale
)
FROM `Sticky_Data.Sticky_Sales_V_FS_W_EC`
UNION ALL
SELECT * REPLACE(
  CAST(Time_of_Sale AS TIME) AS Time_of_Sale
)
FROM `Sticky_Data.Sticky_Sales_V_CT_W_EC`
UNION ALL
SELECT * REPLACE(
  CAST(Time_of_Sale AS TIME) AS Time_of_Sale
)
FROM `Sticky_Data.Sticky_Sales_V_JF_W_EC`
```

---

## View Name: Sticky_Sales_V_test {#sticky-sales-v-test}
**SQL Query**:
```sql
WITH Prev_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated) 
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_Sales_V cl
),
Next_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated)
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_Sales_V cl
),

CL AS (
  SELECT * FROM Sticky_Data.Sticky_Sales_V
),
CL_With_Joins AS (
  SELECT 
    CL.*,
    Prev.Date_of_Sale AS Prev_Date_of_Sale,
    Next.Date_of_Sale AS Next_Date_of_Sale
  FROM CL
  LEFT JOIN Prev_bc Prev
    ON CL.Updated_Cust_ID = PREV.Updated_Cust_ID
   AND Prev.Billing_Cycle_Updated = CL.Billing_Cycle_Updated - 1
   AND Prev.rn = 1
  LEFT JOIN Next_bc Next
    ON CL.Updated_Cust_ID = NEXT.Updated_Cust_ID 
   AND Next.Billing_Cycle_Updated = CL.Billing_Cycle_Updated + 1
   AND Next.rn = 1
)
SELECT
  CL.*,

  30 AS Reg_BC_Period,


CASE 
    WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
    ELSE CL.Prev_Date_of_Sale
END AS Privious_BC_date_SOT,


DATE_DIFF(
    CL.Date_Of_Sale,
    CASE 
        WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
        WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
        ELSE CL.Prev_Date_of_Sale
    END,
    DAY
) AS Actual_BC_days_SOT,


CASE 
    WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
         OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
    ELSE 31
END AS Expected_BC_days_SOT,


CASE 
    WHEN (DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
          )
          - CASE 
                WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                     OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
                ELSE 31
            END
        ) = -1 
    THEN 0
    ELSE (
        DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
        )
        - CASE 
            WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                 OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
            WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
            ELSE 31
        END
    )
END AS Delay_days_SOT,

  CL.Next_Date_of_Sale AS Next_BC_date_Actual,

  DATE_ADD(
    CL.Date_Of_Sale,
    INTERVAL (
      CASE 
        WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
        ELSE 30
      END + 1
    ) DAY
  ) AS Next_BC_Date_Calculated,

  CASE 
    WHEN DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    ) = -1 THEN 0
    ELSE DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    )
  END AS Delay_Crystal_Ball

FROM CL_With_Joins CL
```

---

## View Name: Sticky_data_API_Original_V_W_EC_Merged {#sticky-data-api-original-v-w-ec-merged}
**SQL Query**:
```sql
SELECT * 
FROM `Sticky_Data.Sticky_data_API_original_AT_W_EC`
UNION ALL
SELECT *  
FROM `Sticky_Data.Sticky_data_API_original_PD_V_W_EC`
UNION ALL
SELECT * 
FROM `Sticky_Data.Sticky_data_API_original_CN_W_EC`
UNION ALL
SELECT * 
FROM `Sticky_Data.Sticky_data_API_original_FS_W_EC`
UNION ALL
SELECT * 
FROM `Sticky_Data.Sticky_data_API_original_CT_W_EC`
UNION ALL
SELECT * EXCEPT(custom_fields)
FROM `Sticky_Data.Sticky_data_API_original_JF_W_EC`
```

---

## View Name: Sticky_data_API_original_AT {#sticky-data-api-original-at}
**SQL Query**:
```sql
WITH combined_data AS (
  -- Union all the tables first
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_1`
  
  UNION ALL
  
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_2`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_3`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_4`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_5`

  UNION ALL
  
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_6`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_7`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_8`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_9`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_updated_AT`
),
ranked_data AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY Order_Id 
      ORDER BY last_updated DESC
    ) as rn
  FROM combined_data
)
SELECT * EXCEPT(rn)
FROM ranked_data
WHERE rn = 1
```

---

## View Name: Sticky_data_API_original_AT_11 {#sticky-data-api-original-at-11}
**SQL Query**:
```sql
WITH combined_data AS (
  -- Union all the tables first
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_1`
  
  UNION ALL
  
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_2`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_3`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_4`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_5`

  UNION ALL
  
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_6`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_7`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_8`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_9`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_updated_AT`
),
ranked_data AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY Order_Id 
      ORDER BY last_updated DESC
    ) as rn
  FROM combined_data
)
SELECT * EXCEPT(rn)
FROM ranked_data
WHERE rn = 1
```

---

## View Name: Sticky_data_API_original_AT_W_EC {#sticky-data-api-original-at-w-ec}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    ATT.*,
    'AT' AS Entity_Name,
    LOWER(TRIM(SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT as ATT
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency,
    -----------------------------------------
    AF.Country_Code,
     IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,
---------------------------------------------------------


  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('AT_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
----------------------------------------------------------
  LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON  ip.AFID =  AF.AFID  
 ----------------------------------------------------   
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateways` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(cast(SALES_TAX_FACTOR as float64)) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     
      COALESCE(cast(CL.SALES_TAX_FACTOR as float64),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL
----------------------------------------------------------------------------------------
    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code,CL.Country_Code ,'OR') = CC_Tax.Country_Code
----------------------------------------------------------------------------------------
    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('AT_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('AT_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  Cast(CL.Order_Total as float64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

 -- IFNULL(CL.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

--LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
--  ON  CL.AFID =  AF.AFID

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('AT_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') = CC_Tax.Country_Code

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Code

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('AT_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6,8)
```

---

## View Name: Sticky_data_API_original_AT_W_EC_1 {#sticky-data-api-original-at-w-ec-1}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    ATT.*,
    'AT' AS Entity_Name,
    LOWER(TRIM(SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(ATT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(ATT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT as ATT
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency

  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('AT_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
    
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateways` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(sales_tax_factor) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
      COALESCE(ST.VAT_Rate,0) as VAT_Rate,
      COALESCE(cast(cast(CL.sales_tax_factor as float64) as int),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL

    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code, 'OR') = CC_Tax.Country_Name

    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('AT_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('AT_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(AF.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(AF.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_Code, 'OR') AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  cast(Cast(CL.Order_Total as float64)as int64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN Cast(CL.Sales_Tax_Factor as Float64)
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN Cast(CL.Sales_Tax_Factor as float64)
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

  IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON  CL.AFID =  AF.AFID

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('AT_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, AF.Country_name, 'OR') = CC_Tax.Country_Code

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(AF.Country_name, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Name

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('AT_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_data_API_original_CN {#sticky-data-api-original-cn}
**SQL Query**:
```sql
WITH combined_data AS (
  -- Union all the CN tables first
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CN_2`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    "" AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CN_1`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_updated_CN`
),
ranked_data AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY Order_Id 
      ORDER BY last_updated DESC
    ) as rn
  FROM combined_data
)
SELECT * EXCEPT(rn)
FROM ranked_data
WHERE rn = 1
```

---

## View Name: Sticky_data_API_original_CN_W_EC {#sticky-data-api-original-cn-w-ec}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    CN.*,
    'CN' AS Entity_Name,
    LOWER(TRIM(SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CN.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CN.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CN as CN
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency,
    -----------------------------------------
    AF.Country_Code,
     IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,
---------------------------------------------------------


  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('CN_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
----------------------------------------------------------
  LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON  ip.AFID =  AF.AFID  
 ----------------------------------------------------   
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateways` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(cast(SALES_TAX_FACTOR as float64)) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     
      COALESCE(cast(CL.SALES_TAX_FACTOR as float64),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL

    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code,CL.Country_Code ,'OR') = CC_Tax.Country_Code

    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('CN_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('CN_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  Cast(CL.Order_Total as float64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

 -- IFNULL(CL.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

--LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
--  ON  CL.AFID =  AF.AFID

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('CN_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') = CC_Tax.Country_Code

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Code

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('CN_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_data_API_original_CT {#sticky-data-api-original-ct}
**SQL Query**:
```sql
WITH combined_data AS (
  -- Union all the CT tables first
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_1`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_2`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_3`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_4`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_5`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_updated_CT`
),
ranked_data AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY Order_Id 
      ORDER BY last_updated DESC
    ) as rn
  FROM combined_data
)
SELECT * EXCEPT(rn)
FROM ranked_data
WHERE rn = 1
```

---

## View Name: Sticky_data_API_original_CT_W_EC {#sticky-data-api-original-ct-w-ec}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    CT.*,
    'CT' AS Entity_Name,
    LOWER(TRIM(SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(CT.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(CT.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT as CT
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency,
---------------------------------------------------------
    AF.Country_Code,
     IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,
---------------------------------------------------------


  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('CT_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
----------------------------------------------------------
  LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON  ip.AFID =  AF.AFID  
 ----------------------------------------------------   
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateways` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(cast(SALES_TAX_FACTOR as float64)) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     
      COALESCE(cast(CL.SALES_TAX_FACTOR as float64),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL

    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code,CL.Country_Code ,'OR') = CC_Tax.Country_Code

    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('CT_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('CT_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  CASE 
    WHEN CL.Campaign_Id IN ('61', '62') THEN 'JP'
    ELSE COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR')
  END AS Spend_Country_Code,
  
  CASE 
    WHEN CL.Campaign_Id IN ('61', '62') THEN 'JP'
    ELSE COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR')
  END AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  Cast(CL.Order_Total as float64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

 -- IFNULL(CL.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

--LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
--  ON  CL.AFID =  AF.AFID

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('CT_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') = CC_Tax.Country_Code

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Code

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('CT_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_data_API_original_FS {#sticky-data-api-original-fs}
**SQL Query**:
```sql
WITH combined_data AS (
  -- Union all the FS tables first
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_1`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_2`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_3`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_4`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_updated_FS`
),
ranked_data AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY Order_Id 
      ORDER BY last_updated DESC
    ) as rn
  FROM combined_data
)
SELECT * EXCEPT(rn)
FROM ranked_data
WHERE rn = 1
```

---

## View Name: Sticky_data_API_original_FS_W_EC {#sticky-data-api-original-fs-w-ec}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    FS.*,
    'FS' AS Entity_Name,
    LOWER(TRIM(SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(FS.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(FS.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS as FS
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency,
    -----------------------------------------
    AF.Country_Code,
     IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,
---------------------------------------------------------


  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('FS_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
----------------------------------------------------------
  LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON  ip.AFID =  AF.AFID  
 ----------------------------------------------------   
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateways` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(cast(SALES_TAX_FACTOR as float64)) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     
      COALESCE(cast(CL.SALES_TAX_FACTOR as float64),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL

    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code,CL.Country_Code ,'OR') = CC_Tax.Country_Code

    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('FS_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('FS_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  Cast(CL.Order_Total as float64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

 -- IFNULL(CL.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

--LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
--  ON  CL.AFID =  AF.AFID

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('FS_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') = CC_Tax.Country_Code

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Code

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('FS_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_data_API_original_JF {#sticky-data-api-original-jf}
**SQL Query**:
```sql
WITH combined_data AS (
  -- Union all the JF tables first
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    custom_fields AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_1`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    custom_fields AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_2`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    custom_fields AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_3`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    null AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_4`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    custom_fields AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_5`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    custom_fields AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_6`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    null AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_7`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id,
    custom_fields AS custom_fields
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_updated_JF`
),
ranked_data AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY Order_Id 
      ORDER BY last_updated DESC
    ) as rn
  FROM combined_data
)
SELECT * EXCEPT(rn)
FROM ranked_data
WHERE rn = 1
```

---

## View Name: Sticky_data_API_original_JF_W_EC {#sticky-data-api-original-jf-w-ec}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    JF.*,
    'JF' AS Entity_Name,
    LOWER(TRIM(SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(JF.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(JF.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
    
  FROM variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF as JF
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    
    -- NEW: Two-tier App_Name lookup strategy
    COALESCE(
      CASE 
        WHEN AF.JF_App_Name IS NOT NULL 
         AND TRIM(AF.JF_App_Name) != '' 
         AND UPPER(TRIM(AF.JF_App_Name)) != 'COMBINED' 
        THEN AF.JF_App_Name
        ELSE NULL
      END,
      CAM.App_Name,
      'JF'
    ) AS App_Name,
    
    GT.Currency,
    -----------------------------------------
    AF.Country_Code,
     IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,
---------------------------------------------------------

  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  -- Tier 1: AFID Lookup - Get JF_App_Name from AFID dimension
  LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
    ON ip.AFID = AF.AFID  
  
  -- Tier 2: Campaign Lookup - Get App_Name from Campaign dimension
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON IP.Entity_Name = CAM.Entity
   AND IP.Campaign_Id = CAM.Campaign_Id
    
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateways` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(cast(SALES_TAX_FACTOR as float64)) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     
      COALESCE(cast(CL.SALES_TAX_FACTOR as float64),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL

    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code,CL.Country_Code ,'OR') = CC_Tax.Country_Code

    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('JF_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('JF_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  Cast(CL.Order_Total as float64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

 -- IFNULL(CL.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

--LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
--  ON  CL.AFID =  AF.AFID

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('JF_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') = CC_Tax.Country_Code

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Code

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('JF_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_data_API_original_PD_V {#sticky-data-api-original-pd-v}
**SQL Query**:
```sql
WITH combined_data AS (
  -- Union all the PD tables first
  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_PD`

  UNION ALL

  SELECT
    FORMAT_TIMESTAMP('%Y-%m-%d %H:%M:%S', _airbyte_extracted_at) AS last_updated,
    order_id AS Order_Id,
    billing_first_name AS Bill_First,
    billing_last_name AS Bill_Last,
    billing_street_address AS Bill_Address1,
    billing_street_address2 AS Bill_Address2,
    billing_city AS Bill_City,
    billing_state AS Bill_State,
    billing_postcode AS Bill_Zip,
    billing_country AS Bill_Country,
    customers_telephone AS Bill_Phone,
    email_address AS Bill_Email,
    shipping_first_name AS Ship_First,
    shipping_last_name AS Ship_Last,
    shipping_street_address AS Ship_Address1,
    shipping_street_address2 AS Ship_Address2,
    shipping_city AS Ship_City,
    shipping_state AS Ship_State,
    shipping_postcode AS Ship_Zip,
    shipping_country AS Ship_Country,
    shipping_method_name AS Ship_Method_Name,
    shipping_amount AS Ship_Price,
    breakdown_subtotal AS Sub_Total,
    order_sales_tax AS Sales_Tax_Percent,
    order_sales_tax_amount AS Sales_Tax_Factor,
    order_total AS Order_Total,
    DATE(time_stamp) AS Date_of_Sale,
    tracking_number AS Tracking_Number,
    cc_type AS Payment,
    campaign_id AS Campaign_Id,
    customer_id AS Customer_Number,
    credit_card_number AS Credit_Card_Number,
    cc_expires AS Credit_Card_Expiration,
    prepaid_match AS Prepaid_Match,
    gateway_id AS Gateway_Id,
    gateway_descriptor AS Gateway_Descriptor,
    processor_id AS Processor_Id,
    ip_address AS IP_Address,
    ip_Address_lookup AS IP_Address_Lookup,
    cast(cast(order_status as float64) as int64) AS Final_Order_Status,
    decline_reason AS Decline_Reason,
    is_cascaded AS Is_Cascaded,
    is_fraud AS Is_Fraud,
    is_chargeback AS Is_Chargeback,
    chargeback_date AS Chargeback_Date,
    is_rma AS Is_RMA,
    rma_number AS RMA_Number,
    rma_reason AS RMA_Reason,
    return_reason AS Return_Reason,
    is_recurring AS Is_Recurring,
    recurring_date AS Recurring_Date,
    retry_date AS Retry_Date,
    transaction_id AS Transaction_Number,
    auth_id AS Auth_Number,
    retry_attempt AS Retry_Attempt,
    hold_date AS Hold_Date,
    is_void AS Is_Void,
    void_amount AS Void_Amount,
    void_date AS Void_Date,
    is_refund AS Is_Refund,
    refund_amount AS Refund_Amount,
    refund_date AS Refund_Date,
    afid AS AFID,
    sid AS SID,
    affid AS AFFID,
    c1 AS C1,
    c2 AS C2,
    c3 AS C3,
    aid AS AID,
    opt AS OPT,
    rebill_discount_percent AS Rebill_Discount,
    billing_cycle AS Billing_Cycle,
    parent_id AS Parent_Order_Id,
    main_product_id AS Product_Id,
    prd_name AS Product_Name,
    prd_price AS Product_Price,
    prd_sku AS Product_Sku,
    prd_product_qty AS Quantity,
    acquisition_date AS Acquisition_Date_Time,
    is_blacklisted AS Blacklisted,
    ancestor_id AS Ancestor_Order_Id,
    decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
    is_test_cc AS Test,
    prd_hold_type AS Hold_Type,
    prd_offer_id AS Offer_Id
  FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_updated_PD`
),
ranked_data AS (
  SELECT *,
    ROW_NUMBER() OVER (
      PARTITION BY Order_Id 
      ORDER BY last_updated DESC
    ) as rn
  FROM combined_data
)
SELECT * EXCEPT(rn)
FROM ranked_data
WHERE rn = 1
```

---

## View Name: Sticky_data_API_original_PD_V_W_EC {#sticky-data-api-original-pd-v-w-ec}
**SQL Query**:
```sql
WITH 
-- Step 1: Deduplicate Country Dimension to prevent join multiplication
Country_Clean AS (
  SELECT DISTINCT
    Country_Code,
    FIRST_VALUE(Country_Name) OVER (
      PARTITION BY Country_Code 
      ORDER BY 
        -- Prefer names without parentheses
        CASE WHEN REGEXP_CONTAINS(Country_Name, r'\(.*\)') THEN 2 ELSE 1 END,
        -- Prefer shorter names
        LENGTH(Country_Name),
        -- Alphabetical as tie-breaker
        Country_Name
    ) AS Country_Name
  FROM Sticky_Data.Sticky_Dim_Country_Code
),

IP_Parse AS (
  SELECT 
    PD_V.*,
    'PD' AS Entity_Name,
    LOWER(TRIM(SPLIT(PD_V.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD_V.IP_Address_Lookup, ' ')) - 1)])) AS last_1_word,
    LOWER(TRIM(
      SPLIT(PD_V.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD_V.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD_V.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD_V.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_2_words,
    LOWER(TRIM(
      SPLIT(PD_V.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD_V.IP_Address_Lookup, ' ')) - 3)] || ' ' ||
      SPLIT(PD_V.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD_V.IP_Address_Lookup, ' ')) - 2)] || ' ' ||
      SPLIT(PD_V.IP_Address_Lookup, ' ')[SAFE_OFFSET(ARRAY_LENGTH(SPLIT(PD_V.IP_Address_Lookup, ' ')) - 1)]
    )) AS last_3_words
  FROM variant-finance-data-project.Sticky_Data.Sticky_data_API_original_PD_V as PD_V
),

Country_Lookup_Base AS (
  SELECT 
    IP.*,
    
    COALESCE(CC3.Country_Code, CC2.Country_Code, CC1.Country_Code) AS IP_Country_Code,
    
    COALESCE(CC_Bill_Name.Country_Code, IP.Bill_Country) AS Bill_Country_Code,
    COALESCE(CC_Ship_Name.Country_Code, IP.Ship_Country) AS Ship_Country_Code,
    
    CONCAT(CAM.Entity,'_',CAM.Campaign_Id) AS CAMPAIGN_KEY,
    CAM.App_Name,
    GT.Currency,
    -----------------------------------------
    AF.Country_Code,
     IFNULL(AF.AFID_CHANNEL, 99) AS AFID_CHANNEL,
---------------------------------------------------------


  FROM IP_Parse IP

  -- Replace all Country_Code joins with the cleaned version
  LEFT JOIN Country_Clean CC1
    ON LOWER(CC1.Country_Name) = IP.last_1_word

  LEFT JOIN Country_Clean CC2
    ON LOWER(CC2.Country_Name) = IP.last_2_words

  LEFT JOIN Country_Clean CC3
    ON LOWER(CC3.Country_Name) = IP.last_3_words
  
  LEFT JOIN `Sticky_Data.Sticky_Dim_Campaign` CAM
    ON CONCAT('PD_', ip.Campaign_Id) = CONCAT(CAM.Entity,'_',CAM.Campaign_Id)
----------------------------------------------------------
  LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
  ON  ip.AFID =  AF.AFID  
 ----------------------------------------------------   
  LEFT JOIN Country_Clean CC_Bill_Name
    ON IP.Bill_Country = CC_Bill_Name.Country_Name
    
  LEFT JOIN Country_Clean CC_Ship_Name
    ON IP.Ship_Country = CC_Ship_Name.Country_Name

  LEFT JOIN  `Sticky_Data.Sticky_Dim_Gateways` GT
    ON concat(IP.Entity_Name,'_',IP.Gateway_ID) = concat(GT.Entity,'_',cast(GT.Gateway_ID as string))
),

-- Step 2: Fix Sales Tax CTE to ensure one record per Order_Id
Sales_Tax_Latest AS (
  SELECT DISTINCT
    Order_Id,
    FIRST_VALUE(VAT_Rate) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as VAT_Rate,
    FIRST_VALUE(cast(SALES_TAX_FACTOR as float64)) OVER (
      PARTITION BY Order_Id 
      ORDER BY From_Date DESC, VAT_Rate
      ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) as sales_tax_factor
  FROM (
    SELECT 
      CL.Order_Id,
     COALESCE(ST.VAT_Rate,0) as VAT_Rate,
     
      COALESCE(cast(CL.SALES_TAX_FACTOR as float64),0) as sales_tax_factor,
      ST.From_Date,
      ROW_NUMBER() OVER (
        PARTITION BY CL.Order_Id
        ORDER BY ST.From_Date DESC, ST.VAT_Rate
      ) AS rn
    FROM Country_Lookup_Base CL

    LEFT JOIN Country_Clean CC_Tax 
      ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_code,CL.Country_Code ,'OR') = CC_Tax.Country_Code

    LEFT JOIN Sticky_Data.Sticky_Dim_Sales_Tax ST 
      ON ST.Country = CC_Tax.Country_Code
     AND ST.App_Name = CL.App_Name
     AND ST.From_Date <= CAST(CL.Date_of_Sale AS DATE)
  )
  WHERE rn = 1
)

SELECT 
  CL.*,
  
  CONCAT('PD_', CL.Customer_Number,CL.Acquisition_Date_Time) AS Updated_Cust_ID,
  CONCAT('PD_', CL.Order_Id ) AS Updated_Order_ID,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country,
    OFR.Trial_Period,
    OFR.Trial_Price,
  OFR.Trial_Type,
  PROD.Product_Name_updated,
  CONCAT(CL.App_Name,PROD.Product_Name_updated,OFR.Trial_Type) AS Product_Name_Final,

  CASE 
    WHEN OFR.Trial_Type = 'NT' 
      THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
    ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
  END AS Billing_Cycle_Updated,

  COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Ship_Country, CL.Bill_Country, 'OR') AS Spend_Country_Code,
  COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') AS Tax_Country_Code,

  CASE 
    WHEN CL.Currency != 'USD' THEN FX.Value_USD
    ELSE 1.0
  END AS Exchange_Rate,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 0
    ELSE COALESCE(STL.VAT_Rate, 0)
  END AS Sales_Tax_Rate_Non_US,

  CASE
    WHEN (
      CASE 
        WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
        ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
      END
    ) = 0 THEN
      CASE 
        WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
        ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as float64))
      END
    ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as float64))
  END AS Plan_Price_Native_Currency,

  Cast(CL.Order_Total as float64) AS Order_Total_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64)
    ELSE SAFE_MULTIPLY(
           SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
           STL.VAT_Rate
         )
  END AS Sales_Tax_Amount_Native_Currency,

  SAFE_SUBTRACT(
    cast(CL.Order_Total as float64),
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END
  ) AS Order_Price_Net_of_Tax_Native_Currency,

  CASE 
    WHEN CC_Tax.Country_Code = 'US' THEN 
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END
    ELSE SAFE_DIVIDE(
      CASE 
        WHEN (
          CASE 
            WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
            ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
          END
        ) = 0 THEN 
          CASE 
            WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
            ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
          END
        ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
      END,
      (1 + STL.VAT_Rate)
    )
  END AS Plan_Price_Net_of_Tax_Native_Currency,

  SAFE_MULTIPLY(
    CASE 
      WHEN (
        CASE 
          WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
          ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
        END
      ) = 0 THEN 
        CASE 
          WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
          ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_USD,

SAFE_MULTIPLY(
  cast(CL.Order_Total as float64),
  CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
) AS Order_Total_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
      ELSE SAFE_MULTIPLY(
             SAFE_DIVIDE(cast(CL.Order_Total as float64), 1 + STL.VAT_Rate),
             STL.VAT_Rate
           )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Sales_Tax_Amount_USD,

  SAFE_MULTIPLY(
    SAFE_SUBTRACT(
      Cast(CL.Order_Total as Float64),
      CASE 
        WHEN CC_Tax.Country_Code = 'US' THEN cast(CL.SALES_TAX_FACTOR as float64) 
        ELSE SAFE_MULTIPLY(
               SAFE_DIVIDE(Cast(CL.Order_Total as Float64), 1 + STL.VAT_Rate),
               STL.VAT_Rate
             )
      END
    ),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Order_Price_Net_of_Tax_USD,

  SAFE_MULTIPLY(
    CASE 
      WHEN CC_Tax.Country_Code = 'US' THEN 
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END
      ELSE SAFE_DIVIDE(
        CASE 
          WHEN (
            CASE 
              WHEN OFR.Trial_Type = 'NT' THEN SAFE_CAST(CL.Billing_Cycle AS INT64) + 1
              ELSE SAFE_CAST(CL.Billing_Cycle AS INT64)
            END
          ) = 0 THEN 
            CASE 
              WHEN OFR.Trial_Type = 'SS' THEN SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
              ELSE SAFE_MULTIPLY(OFR.Trial_Price, Cast(CL.Quantity as Float64))
            END
          ELSE SAFE_MULTIPLY(PROD.Product_Price, Cast(CL.Quantity as Float64))
        END,
        1 + STL.VAT_Rate
      )
    END,
      CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX.Value_USD
  END
  ) AS Plan_Price_Net_of_Tax_USD,

 -- IFNULL(CL.AFID_CHANNEL, 99) AS AFID_CHANNEL,

  SAFE_MULTIPLY( Cast(CL.Refund_Amount as float64),
     CASE 
    WHEN CL.Currency = 'USD' THEN 1.0
    ELSE FX_Refund.Value_USD
  END
  )AS Refund_Amount_USD

FROM Country_Lookup_Base CL

LEFT JOIN Sales_Tax_Latest STL ON CL.Order_Id = STL.Order_Id

--LEFT JOIN Sticky_Data.Sticky_Dim_AFID AF 
--  ON  CL.AFID =  AF.AFID

LEFT JOIN Sticky_Data.Sticky_Dim_Product PROD 
  ON CONCAT('PD_', CL.Product_Id) = CONCAT(PROD.ENTITY, '_', PROD.Product_ID)

-- Use cleaned country dimension for remaining joins
LEFT JOIN Country_Clean CC_Tax 
  ON COALESCE(CL.Bill_Country, CL.Ship_Country, CL.IP_Country_Code, CL.Country_Code, 'OR') = CC_Tax.Country_Code

LEFT JOIN Country_Clean CC_Spend 
  ON COALESCE(CL.Country_Code, CL.IP_Country_Code, CL.Bill_Country, CL.Ship_Country, 'OR') = CC_Spend.Country_Code

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX 
  ON FX.Date = DATE(CL.Date_of_Sale) 
     AND FX.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Exchnage_Rate FX_Refund
  ON FX_Refund.Date = DATE(CL.Date_of_Sale)
     AND FX_Refund.Currency = CL.Currency

LEFT JOIN Sticky_Data.Sticky_Dim_Offer OFR 
  ON CONCAT('PD_', CL.Offer_Id) = CONCAT(OFR.Entity, '_', OFR.ID)

WHERE CL.test = '0'
  AND CL.Final_Order_Status in(2,6)
```

---

## View Name: Sticky_data_API_original_V_Merged {#sticky-data-api-original-v-merged}
**SQL Query**:
```sql
WITH Prev_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated) 
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_data_API_Original_V_W_EC_Merged cl
),
Next_bc AS (
  SELECT *,
         ROW_NUMBER() OVER (
           PARTITION BY concat(Updated_Cust_ID, Billing_Cycle_Updated)
           ORDER BY Date_of_Sale
         ) AS rn
  FROM Sticky_Data.Sticky_data_API_Original_V_W_EC_Merged cl
),

CL AS (
  SELECT * EXCEPT(Refund_Amount, Refund_Date),
         SAFE_CAST(Refund_Amount AS FLOAT64) AS Refund_Amount,
         SAFE_CAST(Refund_Date AS DATE) AS Refund_Date
  FROM Sticky_Data.Sticky_data_API_Original_V_W_EC_Merged
),
CL_With_Joins AS (
  SELECT 
    CL.*,
    Prev.Date_of_Sale AS Prev_Date_of_Sale,
    Next.Date_of_Sale AS Next_Date_of_Sale
  FROM CL
  LEFT JOIN Prev_bc Prev
    ON CL.Updated_Cust_ID = PREV.Updated_Cust_ID
   AND Prev.Billing_Cycle_Updated = CL.Billing_Cycle_Updated - 1
   AND Prev.rn = 1
  LEFT JOIN Next_bc Next
    ON CL.Updated_Cust_ID = NEXT.Updated_Cust_ID 
   AND Next.Billing_Cycle_Updated = CL.Billing_Cycle_Updated + 1
   AND Next.rn = 1
)
SELECT
  CL.*,

  30 AS Reg_BC_Period,

CASE 
    WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
    ELSE CL.Prev_Date_of_Sale
END AS Privious_BC_date_SOT,

DATE_DIFF(
    CL.Date_Of_Sale,
    CASE 
        WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
        WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
        ELSE CL.Prev_Date_of_Sale
    END,
    DAY
) AS Actual_BC_days_SOT,

CASE 
    WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
         OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
    WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
    ELSE 31
END AS Expected_BC_days_SOT,

CASE 
    WHEN (DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
          )
          - CASE 
                WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                     OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
                ELSE 31
            END
        ) = -1 
    THEN 0
    ELSE (
        DATE_DIFF(
            CL.Date_Of_Sale,
            CASE 
                WHEN CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Date_of_Sale
                WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0 THEN CL.Date_of_Sale
                ELSE CL.Prev_Date_of_Sale
            END,
            DAY
        )
        - CASE 
            WHEN (CL.Trial_Type = 'NT' AND CL.Billing_Cycle_Updated = 1)
                 OR (CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 0) THEN 0
            WHEN CL.Trial_Type <> 'NT' AND CL.Billing_Cycle_Updated = 1 THEN CL.Trial_Period + 1
            ELSE 31
        END
    )
END AS Delay_days_SOT,

  CL.Next_Date_of_Sale AS Next_BC_date_Actual,

  DATE_ADD(
    CL.Date_Of_Sale,
    INTERVAL (
      CASE 
        WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
        ELSE 30
      END + 1
    ) DAY
  ) AS Next_BC_Date_Calculated,

  CASE 
    WHEN DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    ) = -1 THEN 0
    ELSE DATE_DIFF(
      CL.Next_Date_of_Sale,
      DATE_ADD(
        CL.Date_Of_Sale,
        INTERVAL (
          CASE 
            WHEN CL.Billing_Cycle_Updated = 0 AND CL.Trial_Type <> 'NT' THEN CL.Trial_Period
            ELSE 30
          END + 1
        ) DAY
      ),
      DAY
    )
  END AS Delay_Crystal_Ball

FROM CL_With_Joins CL
```

---

## View Name: Sticky_data_API_original_merged_TEST_Q {#sticky-data-api-original-merged-test-q}
**SQL Query**:
```sql
SELECT 
    *,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT`

UNION ALL

SELECT 
    *,
    'CN' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CN`

UNION ALL

SELECT 
    *,
    'PD_V' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_PD_V`

UNION ALL

SELECT 
    *,
    'CT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT`

UNION ALL

SELECT 
    *,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF`

UNION ALL

SELECT 
    *,
    'FS' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS`
```

---

## View Name: sticky_data_merge_data_view_for_validation {#sticky-data-merge-data-view-for-validation}
**SQL Query**:
```sql
SELECT 
    order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'CN_1' as source_sub_table,
    'CN' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CN_2`
UNION ALL

SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'PD' as source_sub_table,
    'PD' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_PD`
UNION ALL


SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'FS_1' as source_sub_table,
    'FS' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_1`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'FS_2' as source_sub_table,
    'FS' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_2`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'FS_3' as source_sub_table,
    'FS' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_3`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'FS_4' as source_sub_table,
    'FS' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_FS_4`
UNION ALL



SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'CT_1' as source_sub_table,
    'CT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_1`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'CT_2' as source_sub_table,
    'CT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_2`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'CT_3' as source_sub_table,
    'CT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_3`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'CT_4' as source_sub_table,
    'CT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_4`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'CT_5' as source_sub_table,
    'CT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_CT_5`
UNION ALL

SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_1' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_1`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_2' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_2`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_3' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_3`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_4' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_4`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_5' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_5`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_6' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_6`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_7' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_7`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_8' as source_sub_table,
    'AT' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_8`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'AT_9' as source_sub_table,
    'AT' as source_table8
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_AT_9`
UNION ALL



SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'JF_1' as source_sub_table,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_1`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'JF_2' as source_sub_table,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_2`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'JF_3' as source_sub_table,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_3`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'JF_4' as source_sub_table,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_4`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'JF_5' as source_sub_table,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_5`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'JF_6' as source_sub_table,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_6`
UNION ALL
SELECT 
    	order_id AS Order_Id,
	billing_first_name AS Bill_First,
	billing_last_name AS Bill_Last,
	billing_street_address AS Bill_Address1,
	billing_street_address2 AS Bill_Address2,
	billing_city AS Bill_City,
	billing_state AS Bill_State,
	billing_postcode AS Bill_Zip,
	billing_country AS Bill_Country,
	customers_telephone AS Bill_Phone,
	email_address AS Bill_Email,
	shipping_first_name AS Ship_First,
	shipping_last_name AS Ship_Last,
	shipping_street_address AS Ship_Address1,
	shipping_street_address2 AS Ship_Address2,
	shipping_city AS Ship_City,
	shipping_state AS Ship_State,
	shipping_postcode AS Ship_Zip,
	shipping_country AS Ship_Country,
	shipping_method_name AS Ship_Method_Name,
	shipping_amount AS Ship_Price,
	breakdown_subtotal AS Sub_Total,
	order_sales_tax AS Sales_Tax_Percent,
	order_sales_tax_amount AS Sales_Tax_Factor,
	order_total AS Order_Total,
	time_stamp AS Date_of_Sale,
	tracking_number AS Tracking_Number,
	cc_type AS Payment,
	campaign_id AS Campaign_Id,
	customer_id AS Customer_Number,
	credit_card_number AS Credit_Card_Number,
	cc_expires AS Credit_Card_Expiration,
	prepaid_match AS Prepaid_Match,
	gateway_id AS Gateway_Id,
	gateway_descriptor AS Gateway_Descriptor,
	processor_id AS Processor_Id,
	ip_address AS IP_Address,
	ip_Address_lookup AS IP_Address_Lookup,
	order_status AS Final_Order_Status,
	decline_reason AS Decline_Reason,
	is_cascaded AS Is_Cascaded,
	is_fraud AS Is_Fraud,
	is_chargeback AS Is_Chargeback,
	chargeback_date AS Chargeback_Date,
	is_rma AS Is_RMA,
	rma_number AS RMA_Number,
	rma_reason AS RMA_Reason,
	return_reason AS Return_Reason,
	is_recurring AS Is_Recurring,
	recurring_date AS Recurring_Date,
	retry_date AS Retry_Date,
	transaction_id AS Transaction_Number,
	auth_id AS Auth_Number,
	retry_attempt AS Retry_Attempt,
	hold_date AS Hold_Date,
	is_void AS Is_Void,
	void_amount AS Void_Amount,
	void_date AS Void_Date,
	is_refund AS Is_Refund,
	refund_amount AS Refund_Amount,
	refund_date AS Refund_Date,
	afid AS AFID,
	sid AS SID,
	affid AS AFFID,
	c1 AS C1,
	c2 AS C2,
	c3 AS C3,
	aid AS AID,
	opt AS OPT,
	rebill_discount_percent AS Rebill_Discount,
	billing_cycle AS Billing_Cycle,
	parent_id AS Parent_Order_Id,
	main_product_id AS Product_Id,
	prd_name AS Product_Name,
	prd_price AS Product_Price,
	prd_sku AS Product_Sku,
	prd_product_qty AS Quantity,
	acquisition_date AS Acquisition_Date_Time,
	is_blacklisted AS Blacklisted,
	ancestor_id AS Ancestor_Order_Id,
	decline_salvage_discount_percent AS Decline_Salvage_Discount_per,
	is_test_cc AS Test,
	prd_hold_type AS Hold_Type,
	prd_offer_id AS Offer_Id,
    'JF_7' as source_sub_table,
    'JF' as source_table
FROM `variant-finance-data-project.Sticky_Data.Sticky_data_API_original_JF_7`
```

---

