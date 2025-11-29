# Dataset: CWC
*Generated: 2025-11-29 13:27:45*
---
## Summary
- **Total Tables**: 5
- **Total Views**: 0
- **Total Rows**: 1,172,826
- **Total Size**: 159,907,578 bytes (0.15 GB)

---

# Tables & Views

- [Table: CWC_App_AFID](#cwc-app-afid)
- [Table: CWC_App_Level](#cwc-app-level)
- [Table: CWC_Main_Table](#cwc-main-table)
- [Table: Plan_List](#plan-list)
- [Table: Refund_Table](#refund-table)

## Table Name: CWC_App_AFID {#cwc-app-afid}
**Type**: TABLE  
**Rows**: 38,885  
**Size**: 6,779,755 bytes  
**Created**: 2025-11-29T06:48:52.146000+00:00  
**Modified**: 2025-11-29T06:48:52.147000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `AFID` | INTEGER | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
| `SS_Users` | INTEGER | NULLABLE |  |
| `SS_Value` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `T7D_Spend` | FLOAT | NULLABLE |  |
| `T7D_Users` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `Refund_Ratio` | FLOAT | NULLABLE |  |
| `Wt_Avg_Refund_ratio` | FLOAT | NULLABLE |  |
| `Avg_Refund_ratio` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `Net_BC4_ARPU` | FLOAT | NULLABLE |  |

---

## Table Name: CWC_App_Level {#cwc-app-level}
**Type**: TABLE  
**Rows**: 6,435  
**Size**: 658,746 bytes  
**Created**: 2025-11-28T10:32:43.147000+00:00  
**Modified**: 2025-11-28T10:32:43.148000+00:00  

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
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `T7D_Spend` | FLOAT | NULLABLE |  |
| `T7D_Users` | FLOAT | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Refund_ratio` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_BC4_ARPU` | FLOAT | NULLABLE |  |

---

## Table Name: CWC_Main_Table {#cwc-main-table}
**Type**: TABLE  
**Rows**: 92,920  
**Size**: 24,865,002 bytes  
**Created**: 2025-11-28T12:51:17.322000+00:00  
**Modified**: 2025-11-28T12:51:17.323000+00:00  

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
| `AFID` | INTEGER | NULLABLE |  |
| `BC_start_date` | DATE | NULLABLE |  |
| `BC_end_date` | DATE | NULLABLE |  |
| `Denominator_BC` | INTEGER | NULLABLE |  |
| `cohort_source` | STRING | NULLABLE |  |
| `Subscription_users` | INTEGER | NULLABLE |  |
| `Subscription_value` | FLOAT | NULLABLE |  |
| `SS_Users` | INTEGER | NULLABLE |  |
| `SS_Value` | FLOAT | NULLABLE |  |
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
| `Recent_Spend` | FLOAT | NULLABLE |  |
| `Recent_Users` | INTEGER | NULLABLE |  |
| `T7D_Spend` | FLOAT | NULLABLE |  |
| `T7D_Users` | FLOAT | NULLABLE |  |
| `Churn_rate` | FLOAT | NULLABLE |  |
| `Refund_ratio` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `Retention_rate` | FLOAT | NULLABLE |  |
| `NET_Retention_rate` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_BC4_ARPU` | FLOAT | NULLABLE |  |

---

## Table Name: Plan_List {#plan-list}
**Type**: TABLE  
**Rows**: 211  
**Size**: 13,165 bytes  
**Created**: 2025-11-28T10:34:32.013000+00:00  
**Modified**: 2025-11-28T10:34:32.014000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `AFID` | INTEGER | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Trial_Period` | INTEGER | NULLABLE |  |
| `Currency` | STRING | NULLABLE |  |
| `Trial_Price` | FLOAT | NULLABLE |  |
| `Regular_Price` | FLOAT | NULLABLE |  |
| `Country_Code` | STRING | NULLABLE |  |

---

## Table Name: Refund_Table {#refund-table}
**Type**: TABLE  
**Rows**: 1,034,375  
**Size**: 127,590,910 bytes  
**Created**: 2025-11-28T10:34:44.462000+00:00  
**Modified**: 2025-11-28T10:34:44.463000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `AFID` | INTEGER | NULLABLE |  |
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

