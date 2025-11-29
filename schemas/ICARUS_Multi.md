# Dataset: ICARUS_Multi
*Generated: 2025-11-29 13:27:52*
---
## Summary
- **Total Tables**: 13
- **Total Views**: 2
- **Total Rows**: 9,034,835
- **Total Size**: 1,244,119,758 bytes (1.16 GB)

---

# Tables & Views

- [Table: 7K_30D_Crystal_Ball](#7k-30d-crystal-ball)
- [Table: 7K_30D_Main_Table](#7k-30d-main-table)
- [Table: 7K_Crystal_Ball](#7k-crystal-ball)
- [Table: 7K_Main_Table](#7k-main-table)
- [Table: 7k_SOT_Ratio](#7k-sot-ratio)
- [Table: Active_Plans_6M](#active-plans-6m)
- [Table: BC4_ARPU_Refund_Report](#bc4-arpu-refund-report)
- [Table: BC4_ARPU_Report](#bc4-arpu-report)
- [Table: Final_Table](#final-table)
- [View: Final_Table_1](#final-table-1)
- [Table: Final_Table_Formatted](#final-table-formatted)
- [Table: Final_Table_Historical](#final-table-historical)
- [Table: Plan_List](#plan-list)
- [Table: Refund_Table](#refund-table)
- [View: Refund_Table_Test_ASE8](#refund-table-test-ase8)

## Table Name: 7K_30D_Crystal_Ball {#7k-30d-crystal-ball}
**Type**: TABLE  
**Rows**: 241,774  
**Size**: 68,615,752 bytes  
**Created**: 2025-11-14T12:37:10.792000+00:00  
**Modified**: 2025-11-28T08:45:54.613000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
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

## Table Name: 7K_30D_Main_Table {#7k-30d-main-table}
**Type**: TABLE  
**Rows**: 241,774  
**Size**: 62,804,002 bytes  
**Created**: 2025-11-14T11:52:59.467000+00:00  
**Modified**: 2025-11-28T08:45:48.495000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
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
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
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

## Table Name: 7K_Crystal_Ball {#7k-crystal-ball}
**Type**: TABLE  
**Rows**: 241,774  
**Size**: 71,452,718 bytes  
**Created**: 2025-11-14T14:12:21.289000+00:00  
**Modified**: 2025-11-28T08:45:57.357000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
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

## Table Name: 7K_Main_Table {#7k-main-table}
**Type**: TABLE  
**Rows**: 241,774  
**Size**: 65,371,279 bytes  
**Created**: 2025-11-14T12:00:05.771000+00:00  
**Modified**: 2025-11-28T08:45:49.328000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_date` | DATE | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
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
| `Rebill_users` | INTEGER | NULLABLE |  |
| `Rebill_value` | FLOAT | NULLABLE |  |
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

## Table Name: 7k_SOT_Ratio {#7k-sot-ratio}
**Type**: TABLE  
**Rows**: 249,574  
**Size**: 18,223,205 bytes  
**Created**: 2025-11-28T08:30:20.110000+00:00  
**Modified**: 2025-11-28T08:30:20.111000+00:00  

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

## Table Name: Active_Plans_6M {#active-plans-6m}
**Type**: TABLE  
**Rows**: 24  
**Size**: 953 bytes  
**Created**: 2025-11-28T08:30:06.057000+00:00  
**Modified**: 2025-11-28T08:30:06.058000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `App_Name` | STRING | NULLABLE |  |
| `Product_Name_Final` | STRING | NULLABLE |  |
| `Start_Date` | DATE | NULLABLE |  |
| `End_Date` | DATE | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: BC4_ARPU_Refund_Report {#bc4-arpu-refund-report}
**Type**: TABLE  
**Rows**: 18,076  
**Size**: 739,150 bytes  
**Created**: 2025-11-19T17:24:17.823000+00:00  
**Modified**: 2025-11-19T17:24:17.824000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `Gross_ARPU_BC4` | FLOAT | NULLABLE |  |
| `Net_ARPU_BC4` | FLOAT | NULLABLE |  |
| `Refund_Percent_BC0_to_BC2` | FLOAT | NULLABLE |  |

---

## Table Name: BC4_ARPU_Report {#bc4-arpu-report}
**Type**: TABLE  
**Rows**: 17,976  
**Size**: 735,235 bytes  
**Created**: 2025-11-18T09:52:35.347000+00:00  
**Modified**: 2025-11-18T09:52:35.348000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `Gross_ARPU_BC4` | FLOAT | NULLABLE |  |
| `Net_ARPU_BC4` | FLOAT | NULLABLE |  |
| `Refund_Percent_BC0_to_BC2` | FLOAT | NULLABLE |  |

---

## Table Name: Final_Table {#final-table}
**Type**: TABLE  
**Rows**: 967,096  
**Size**: 111,996,432 bytes  
**Created**: 2025-11-28T09:00:08.895000+00:00  
**Modified**: 2025-11-28T09:00:08.896000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
| `BC` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Subscriptions` | INTEGER | NULLABLE |  |
| `Rebills` | FLOAT | NULLABLE |  |
| `Single_Sale` | INTEGER | NULLABLE |  |
| `Churn_Rate` | FLOAT | NULLABLE |  |
| `Refund_Rate` | FLOAT | NULLABLE |  |
| `Gross_ARPU_Retention_Rate` | FLOAT | NULLABLE |  |
| `Net_ARPU_Retention_Rate` | FLOAT | NULLABLE |  |
| `Cohort_CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `T30D_New_Users` | INTEGER | NULLABLE |  |
| `Gross_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `BC4_CAC_Ceiling` | FLOAT | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Table` | STRING | NULLABLE |  |

---

## View Name: Final_Table_1 {#final-table-1}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-11-21T12:47:25.736000+00:00  
**Modified**: 2025-11-21T12:47:26.004000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
| `BC` | INTEGER | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Subscriptions` | INTEGER | NULLABLE |  |
| `Rebills` | FLOAT | NULLABLE |  |
| `Single_Sale` | INTEGER | NULLABLE |  |
| `Churn_Rate` | FLOAT | NULLABLE |  |
| `Refund_Rate` | FLOAT | NULLABLE |  |
| `Gross_ARPU_Retention_Rate` | FLOAT | NULLABLE |  |
| `Net_ARPU_Retention_Rate` | FLOAT | NULLABLE |  |
| `Cohort_CAC` | FLOAT | NULLABLE |  |
| `Recent_CAC` | FLOAT | NULLABLE |  |
| `T30D_New_Users` | INTEGER | NULLABLE |  |
| `Gross_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_ARPU_Discounted` | FLOAT | NULLABLE |  |
| `Net_LTV_Discounted` | FLOAT | NULLABLE |  |
| `BC4_CAC_Ceiling` | FLOAT | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Table` | STRING | NULLABLE |  |

---

## Table Name: Final_Table_Formatted {#final-table-formatted}
**Type**: TABLE  
**Rows**: 1,038,240  
**Size**: 128,888,079 bytes  
**Created**: 2025-11-28T09:00:07.325000+00:00  
**Modified**: 2025-11-28T09:00:07.325000+00:00  
**Partitioned by**: Reporting_Date  
**Clustered by**: Plan_Name, Metric_Name  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Table_Type` | STRING | NULLABLE |  |
| `Metric_Name` | STRING | NULLABLE |  |
| `BC0` | STRING | NULLABLE |  |
| `BC1` | STRING | NULLABLE |  |
| `BC2` | STRING | NULLABLE |  |
| `BC3` | STRING | NULLABLE |  |
| `BC4` | STRING | NULLABLE |  |
| `BC5` | STRING | NULLABLE |  |
| `BC6` | STRING | NULLABLE |  |
| `BC7` | STRING | NULLABLE |  |
| `BC8` | STRING | NULLABLE |  |
| `BC9` | STRING | NULLABLE |  |
| `BC10` | STRING | NULLABLE |  |
| `BC11` | STRING | NULLABLE |  |
| `BC12` | STRING | NULLABLE |  |

---

## Table Name: Final_Table_Historical {#final-table-historical}
**Type**: TABLE  
**Rows**: 5,534,916  
**Size**: 672,625,275 bytes  
**Created**: 2025-11-28T09:00:12.554000+00:00  
**Modified**: 2025-11-28T09:00:12.555000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `Active_Inactive` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Trial_Type` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `BC` | INTEGER | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Table` | STRING | NULLABLE |  |
| `Particulars` | STRING | NULLABLE |  |
| `App Name | Particulars` | STRING | NULLABLE |  |
| `Metrics` | STRING | NULLABLE |  |

---

## Table Name: Plan_List {#plan-list}
**Type**: TABLE  
**Rows**: 63  
**Size**: 3,408 bytes  
**Created**: 2025-11-28T08:30:03.078000+00:00  
**Modified**: 2025-11-28T08:30:03.079000+00:00  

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
**Rows**: 241,774  
**Size**: 42,664,270 bytes  
**Created**: 2025-11-14T11:49:06.574000+00:00  
**Modified**: 2025-11-28T08:45:23.126000+00:00  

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

## View Name: Refund_Table_Test_ASE8 {#refund-table-test-ase8}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-11-21T12:36:53.713000+00:00  
**Modified**: 2025-11-21T12:36:54.157000+00:00  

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

