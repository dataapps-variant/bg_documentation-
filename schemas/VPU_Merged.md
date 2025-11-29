# Dataset: VPU_Merged
*Generated: 2025-11-29 13:28:32*
---
## Summary
- **Total Tables**: 11
- **Total Views**: 0
- **Total Rows**: 775,403
- **Total Size**: 163,919,045 bytes (0.15 GB)

---

# Tables & Views

- [Table: 15K_Crystal_Ball_30](#15k-crystal-ball-30)
- [Table: 15K_Main_Table_30](#15k-main-table-30)
- [Table: 15K_Main_Table_300](#15k-main-table-300)
- [Table: 15K_Main_Table_MP](#15k-main-table-mp)
- [Table: 15K_SOT_Ratio](#15k-sot-ratio)
- [Table: 15K_Vol_Val](#15k-vol-val)
- [Table: Active_Plans_6M](#active-plans-6m)
- [Table: Entity_Level_Main_MP](#entity-level-main-mp)
- [Table: Plan_List](#plan-list)
- [Table: Refund_Table](#refund-table)
- [Table: User_Count_by_Day](#user-count-by-day)

## Table Name: 15K_Crystal_Ball_30 {#15k-crystal-ball-30}
**Type**: TABLE  
**Rows**: 221,832  
**Size**: 59,109,754 bytes  
**Created**: 2025-11-27T15:24:32.773000+00:00  
**Modified**: 2025-11-29T06:45:32.293000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Cohort_Size` | INTEGER | NULLABLE |  |
| `Limiting_days` | INTEGER | NULLABLE |  |
| `Minimum_Rebill_Count` | INTEGER | NULLABLE |  |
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
| `SS_Users` | INTEGER | NULLABLE |  |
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
| `T30D_New_Users` | INTEGER | NULLABLE |  |

---

## Table Name: 15K_Main_Table_30 {#15k-main-table-30}
**Type**: TABLE  
**Rows**: 89,370  
**Size**: 22,216,526 bytes  
**Created**: 2025-11-27T15:06:52.078000+00:00  
**Modified**: 2025-11-28T10:17:43.814000+00:00  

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
**Rows**: 89,370  
**Size**: 24,132,333 bytes  
**Created**: 2025-11-27T15:17:27.143000+00:00  
**Modified**: 2025-11-28T10:18:50.208000+00:00  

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
**Rows**: 85,320  
**Size**: 26,738,522 bytes  
**Created**: 2025-11-27T15:49:05.112000+00:00  
**Modified**: 2025-11-28T10:27:21.775000+00:00  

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

## Table Name: 15K_SOT_Ratio {#15k-sot-ratio}
**Type**: TABLE  
**Rows**: 86,180  
**Size**: 6,294,330 bytes  
**Created**: 2025-10-22T11:32:23.509000+00:00  
**Modified**: 2025-11-28T10:20:22.487000+00:00  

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
**Rows**: 17,380  
**Size**: 2,108,984 bytes  
**Created**: 2025-11-29T07:05:40.122000+00:00  
**Modified**: 2025-11-29T07:05:40.123000+00:00  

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
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `CB_Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `CB_Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `CB_Recent_CAC` | FLOAT | NULLABLE |  |
| `T30_Days_User` | INTEGER | NULLABLE |  |
| `BC4_CAC_Ceiling` | FLOAT | NULLABLE |  |
| `CB_BC4_CAC_Ceiling` | FLOAT | NULLABLE |  |
| `Profit` | FLOAT | NULLABLE |  |
| `CB_Profit` | FLOAT | NULLABLE |  |

---

## Table Name: Active_Plans_6M {#active-plans-6m}
**Type**: TABLE  
**Rows**: 14  
**Size**: 549 bytes  
**Created**: 2025-11-29T07:05:02.808000+00:00  
**Modified**: 2025-11-29T07:05:02.809000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `App_Name` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Start_Date` | DATE | NULLABLE |  |
| `End_Date` | DATE | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: Entity_Level_Main_MP {#entity-level-main-mp}
**Type**: TABLE  
**Rows**: 21,450  
**Size**: 4,049,100 bytes  
**Created**: 2025-11-28T10:16:59.240000+00:00  
**Modified**: 2025-11-28T10:16:59.241000+00:00  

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
**Rows**: 59  
**Size**: 3,191 bytes  
**Created**: 2025-11-28T10:20:59.201000+00:00  
**Modified**: 2025-11-28T10:20:59.202000+00:00  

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
**Rows**: 86,180  
**Size**: 15,295,016 bytes  
**Created**: 2025-10-22T11:24:41.882000+00:00  
**Modified**: 2025-11-28T10:19:53.718000+00:00  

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

## Table Name: User_Count_by_Day {#user-count-by-day}
**Type**: TABLE  
**Rows**: 78,248  
**Size**: 3,970,740 bytes  
**Created**: 2025-11-28T10:21:52.384000+00:00  
**Modified**: 2025-11-28T10:21:52.385000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date_of_Sale` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Spend_Country_Code_AFID` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `BC` | INTEGER | NULLABLE |  |
| `Daily_Users` | INTEGER | NULLABLE |  |

---

