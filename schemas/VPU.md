# Dataset: VPU
*Generated: 2025-11-29 13:28:30*
---
## Summary
- **Total Tables**: 11
- **Total Views**: 0
- **Total Rows**: 538,823
- **Total Size**: 148,540,258 bytes (0.14 GB)

---

# Tables & Views

- [Table: 15K_Crystal_Ball](#15k-crystal-ball)
- [Table: 15K_Crystal_Ball_MP](#15k-crystal-ball-mp)
- [Table: 15K_Main_Table](#15k-main-table)
- [Table: 15K_Main_Table_300](#15k-main-table-300)
- [Table: 15K_Main_Table_MP](#15k-main-table-mp)
- [Table: 15K_SOT_Ratio](#15k-sot-ratio)
- [Table: 15K_Vol_Val](#15k-vol-val)
- [Table: Entity_Level_Main_MP](#entity-level-main-mp)
- [Table: Plan_List](#plan-list)
- [Table: Refund_Table](#refund-table)
- [Table: VPU_Dim_MergedPlansDetails](#vpu-dim-mergedplansdetails)

## Table Name: 15K_Crystal_Ball {#15k-crystal-ball}
**Type**: TABLE  
**Rows**: 7,650  
**Size**: 3,321,765 bytes  
**Created**: 2025-10-03T15:30:07.683000+00:00  
**Modified**: 2025-11-28T08:45:15.983000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Limiting_days` | INTEGER | NULLABLE |  |
| `Minimum_User_count` | INTEGER | NULLABLE |  |
| `Retry_engine_Period` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Regular_BC_period` | INTEGER | NULLABLE |  |
| `Exchange_rate` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `BC_start_date` | DATE | NULLABLE |  |
| `BC_end_date` | DATE | NULLABLE |  |
| `Denominator_BC` | INTEGER | NULLABLE |  |
| `cohort_source` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `Day_0_user` | INTEGER | NULLABLE |  |
| `Day_0_values` | FLOAT | NULLABLE |  |
| `SOT_Ratio` | FLOAT | NULLABLE |  |
| `CB_User` | FLOAT | NULLABLE |  |
| `CB_Value` | FLOAT | NULLABLE |  |
| `Single_Sale_Value` | FLOAT | NULLABLE |  |
| `Spend_amount` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Refund_ratio` | FLOAT | NULLABLE |  |
| `CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `ARPU` | FLOAT | NULLABLE |  |
| `ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `Key` | STRING | NULLABLE |  |
| `BASE` | FLOAT | NULLABLE |  |
| `WA_RATIO` | FLOAT | NULLABLE |  |
| `CAC_WA` | FLOAT | NULLABLE |  |
| `Recent_CAC_WA` | FLOAT | NULLABLE |  |
| `ARPU_WA` | FLOAT | NULLABLE |  |
| `ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `Net_ARPU_WA` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `Net_LTV_WA` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted_WA` | FLOAT | NULLABLE |  |

---

## Table Name: 15K_Crystal_Ball_MP {#15k-crystal-ball-mp}
**Type**: TABLE  
**Rows**: 43,675  
**Size**: 18,372,326 bytes  
**Created**: 2025-11-21T13:51:11.730000+00:00  
**Modified**: 2025-11-28T08:45:18.768000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Limiting_days` | INTEGER | NULLABLE |  |
| `Minimum_User_count` | INTEGER | NULLABLE |  |
| `Retry_engine_Period` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Regular_BC_period` | INTEGER | NULLABLE |  |
| `Exchange_rate` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `BC_start_date` | DATE | NULLABLE |  |
| `BC_end_date` | DATE | NULLABLE |  |
| `Denominator_BC` | INTEGER | NULLABLE |  |
| `cohort_source` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `Day_0_user` | INTEGER | NULLABLE |  |
| `Day_0_values` | FLOAT | NULLABLE |  |
| `SOT_Ratio` | FLOAT | NULLABLE |  |
| `CB_User` | FLOAT | NULLABLE |  |
| `CB_Value` | FLOAT | NULLABLE |  |
| `Single_Sale_Value` | FLOAT | NULLABLE |  |
| `Spend_amount` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Refund_ratio` | FLOAT | NULLABLE |  |
| `CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `ARPU` | FLOAT | NULLABLE |  |
| `ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `Key` | STRING | NULLABLE |  |
| `BASE` | FLOAT | NULLABLE |  |
| `WA_RATIO` | FLOAT | NULLABLE |  |
| `CAC_WA` | FLOAT | NULLABLE |  |
| `Recent_CAC_WA` | FLOAT | NULLABLE |  |
| `ARPU_WA` | FLOAT | NULLABLE |  |
| `ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `Net_ARPU_WA` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `Net_LTV_WA` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted_WA` | FLOAT | NULLABLE |  |

---

## Table Name: 15K_Main_Table {#15k-main-table}
**Type**: TABLE  
**Rows**: 76,055  
**Size**: 19,168,678 bytes  
**Created**: 2025-10-15T07:24:35.745000+00:00  
**Modified**: 2025-10-15T07:24:35.746000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Limiting_days` | INTEGER | NULLABLE |  |
| `Minimum_User_count` | INTEGER | NULLABLE |  |
| `Retry_engine_Period` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Regular_BC_period` | INTEGER | NULLABLE |  |
| `Exchange_rate` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `BC_start_date` | DATE | NULLABLE |  |
| `BC_end_date` | DATE | NULLABLE |  |
| `Denominator_BC` | INTEGER | NULLABLE |  |
| `cohort_source` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
| `Single_Sale_Value` | FLOAT | NULLABLE |  |
| `Spend_amount` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Refund_ratio` | FLOAT | NULLABLE |  |
| `CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `ARPU` | FLOAT | NULLABLE |  |
| `ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |

---

## Table Name: 15K_Main_Table_300 {#15k-main-table-300}
**Type**: TABLE  
**Rows**: 77,450  
**Size**: 20,752,495 bytes  
**Created**: 2025-10-15T19:06:05.788000+00:00  
**Modified**: 2025-10-20T10:55:58.253000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Limiting_days` | INTEGER | NULLABLE |  |
| `Minimum_User_count` | INTEGER | NULLABLE |  |
| `Retry_engine_Period` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Regular_BC_period` | INTEGER | NULLABLE |  |
| `Exchange_rate` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `BC_start_date` | DATE | NULLABLE |  |
| `BC_end_date` | DATE | NULLABLE |  |
| `Denominator_BC` | INTEGER | NULLABLE |  |
| `cohort_source` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
| `Single_Sale_Value` | FLOAT | NULLABLE |  |
| `Spend_amount` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Refund_ratio` | FLOAT | NULLABLE |  |
| `CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `ARPU` | FLOAT | NULLABLE |  |
| `ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |

---

## Table Name: 15K_Main_Table_MP {#15k-main-table-mp}
**Type**: TABLE  
**Rows**: 155,825  
**Size**: 63,313,041 bytes  
**Created**: 2025-10-15T19:29:24.642000+00:00  
**Modified**: 2025-10-20T11:11:40.721000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Limiting_days` | INTEGER | NULLABLE |  |
| `Minimum_User_count` | INTEGER | NULLABLE |  |
| `Retry_engine_Period` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Regular_BC_period` | INTEGER | NULLABLE |  |
| `Exchange_rate` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `BC_start_date` | DATE | NULLABLE |  |
| `BC_end_date` | DATE | NULLABLE |  |
| `Denominator_BC` | INTEGER | NULLABLE |  |
| `cohort_source` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
| `Single_Sale_Value` | FLOAT | NULLABLE |  |
| `Spend_amount` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Refund_ratio` | FLOAT | NULLABLE |  |
| `CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `ARPU` | FLOAT | NULLABLE |  |
| `ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `Key` | STRING | NULLABLE |  |
| `BASE` | FLOAT | NULLABLE |  |
| `WA_RATIO` | FLOAT | NULLABLE |  |
| `CAC_WA` | FLOAT | NULLABLE |  |
| `Recent_CAC_WA` | FLOAT | NULLABLE |  |
| `ARPU_WA` | FLOAT | NULLABLE |  |
| `ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `Net_ARPU_WA` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `Net_LTV_WA` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted_WA` | FLOAT | NULLABLE |  |

---

## Table Name: 15K_SOT_Ratio {#15k-sot-ratio}
**Type**: TABLE  
**Rows**: 77,500  
**Size**: 5,645,440 bytes  
**Created**: 2025-10-07T14:55:02.564000+00:00  
**Modified**: 2025-10-20T11:12:26.965000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `SOT_Users` | INTEGER | NULLABLE |  |
| `SOT_Ratio` | FLOAT | NULLABLE |  |

---

## Table Name: 15K_Vol_Val {#15k-vol-val}
**Type**: TABLE  
**Rows**: 4,508  
**Size**: 829,472 bytes  
**Created**: 2025-10-03T15:32:58.666000+00:00  
**Modified**: 2025-10-03T15:32:58.667000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted_WA` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC_WA` | FLOAT | NULLABLE |  |
| `CB_Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `CB_Net_ARPU_Discounted_WA` | FLOAT | NULLABLE |  |
| `CB_Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `CB_Net_LTV_Discounted_WA` | FLOAT | NULLABLE |  |
| `CB_Recent_CAC` | FLOAT | NULLABLE |  |
| `CB_Recent_CAC_WA` | FLOAT | NULLABLE |  |
| `T30_Days_User` | INTEGER | NULLABLE |  |
| `BC4_CAC_Ceiling` | FLOAT | NULLABLE |  |
| `CB_BC4_CAC_Ceiling` | FLOAT | NULLABLE |  |
| `Profit` | FLOAT | NULLABLE |  |
| `Profit_WA` | FLOAT | NULLABLE |  |
| `CB_Profit` | FLOAT | NULLABLE |  |
| `CB_Profit_WA` | FLOAT | NULLABLE |  |

---

## Table Name: Entity_Level_Main_MP {#entity-level-main-mp}
**Type**: TABLE  
**Rows**: 18,655  
**Size**: 3,521,490 bytes  
**Created**: 2025-10-15T19:31:41.518000+00:00  
**Modified**: 2025-10-15T19:31:41.519000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
| `Single_Sale_Value` | FLOAT | NULLABLE |  |
| `Spend_amount` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `Recent_Spend_MP` | FLOAT | NULLABLE |  |
| `Recent_Users_MP` | INTEGER | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `Wt_Avg_Refund_ratio` | FLOAT | NULLABLE |  |
| `Avg_Refund_ratio` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `Cohort_CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC_MP` | FLOAT | NULLABLE |  |
| `ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |

---

## Table Name: Plan_List {#plan-list}
**Type**: TABLE  
**Rows**: 55  
**Size**: 2,979 bytes  
**Created**: 2025-10-17T15:28:34.281000+00:00  
**Modified**: 2025-10-17T15:28:34.282000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |

---

## Table Name: Refund_Table {#refund-table}
**Type**: TABLE  
**Rows**: 77,440  
**Size**: 13,612,192 bytes  
**Created**: 2025-10-15T18:56:35.964000+00:00  
**Modified**: 2025-10-20T11:15:39.100000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Minimum_User_count` | INTEGER | NULLABLE |  |
| `Retry_engine_Period` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |
| `Regular_BC_period` | INTEGER | NULLABLE |  |
| `Exchange_rate` | FLOAT | NULLABLE |  |
| `Denominator_BC` | INTEGER | NULLABLE |  |
| `BC_start_date` | DATE | NULLABLE |  |
| `BC_end_date` | DATE | NULLABLE |  |
| `start_offset_days` | INTEGER | NULLABLE |  |
| `end_offset_days` | INTEGER | NULLABLE |  |
| `Cohort_final_users` | INTEGER | NULLABLE |  |
| `Refund_Count` | INTEGER | NULLABLE |  |
| `Refund_Amount` | FLOAT | NULLABLE |  |
| `Refund_Ratio` | FLOAT | NULLABLE |  |

---

## Table Name: VPU_Dim_MergedPlansDetails {#vpu-dim-mergedplansdetails}
**Type**: TABLE  
**Rows**: 10  
**Size**: 380 bytes  
**Created**: 2025-10-17T13:17:29.690000+00:00  
**Modified**: 2025-10-17T13:17:29.690000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Product_Name_final` | STRING | NULLABLE |  |
| `Start_Date` | DATE | NULLABLE |  |
| `End_Date` | DATE | NULLABLE |  |
| `Product_Name_Final_Merged` | STRING | NULLABLE |  |

---

