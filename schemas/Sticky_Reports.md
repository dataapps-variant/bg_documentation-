# Dataset: Sticky_Reports
*Generated: 2025-11-29 13:28:25*
---
## Summary
- **Total Tables**: 8
- **Total Views**: 0
- **Total Rows**: 242,645
- **Total Size**: 12,796,619 bytes (0.01 GB)

---

# Tables & Views

- [Table: Approval_Rate_by_AFID](#approval-rate-by-afid)
- [Table: Approval_Rate_by_App](#approval-rate-by-app)
- [Table: BC4_ARPU_Refund_Report](#bc4-arpu-refund-report)
- [Table: Daily_Report_All](#daily-report-all)
- [Table: Daily_Report_All_CAC](#daily-report-all-cac)
- [Table: Daily_Report_All_Rebill](#daily-report-all-rebill)
- [Table: Major_Metrics_Report](#major-metrics-report)
- [Table: Marketing_Reports](#marketing-reports)

## Table Name: Approval_Rate_by_AFID {#approval-rate-by-afid}
**Type**: TABLE  
**Rows**: 44,554  
**Size**: 2,529,759 bytes  
**Created**: 2025-11-24T13:23:28.884000+00:00  
**Modified**: 2025-11-24T13:23:28.884000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `AFID` | STRING | NULLABLE |  |
| `Approved_Count` | INTEGER | NULLABLE |  |
| `RMA_Count` | INTEGER | NULLABLE |  |
| `Total_Count` | INTEGER | NULLABLE |  |
| `Approval_Rate` | FLOAT | NULLABLE |  |
| `RMA_Rate` | FLOAT | NULLABLE |  |

---

## Table Name: Approval_Rate_by_App {#approval-rate-by-app}
**Type**: TABLE  
**Rows**: 3,550  
**Size**: 184,540 bytes  
**Created**: 2025-11-24T13:19:59.534000+00:00  
**Modified**: 2025-11-24T13:19:59.535000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Reporting_Date` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Approved_Count` | INTEGER | NULLABLE |  |
| `RMA_Count` | INTEGER | NULLABLE |  |
| `Total_Count` | INTEGER | NULLABLE |  |
| `Approval_Rate` | FLOAT | NULLABLE |  |
| `RMA_Rate` | FLOAT | NULLABLE |  |

---

## Table Name: BC4_ARPU_Refund_Report {#bc4-arpu-refund-report}
**Type**: TABLE  
**Rows**: 18,076  
**Size**: 739,150 bytes  
**Created**: 2025-11-19T17:24:40.269000+00:00  
**Modified**: 2025-11-19T17:24:40.269000+00:00  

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

## Table Name: Daily_Report_All {#daily-report-all}
**Type**: TABLE  
**Rows**: 9,601  
**Size**: 814,960 bytes  
**Created**: 2025-11-14T19:08:34.900000+00:00  
**Modified**: 2025-11-14T19:08:34.901000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `report_date` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `daily_users_bc1` | INTEGER | NULLABLE |  |
| `daily_users_bc0` | INTEGER | NULLABLE |  |
| `daily_users_total` | INTEGER | NULLABLE |  |
| `t7d_users_avg` | FLOAT | NULLABLE |  |
| `daily_spend` | FLOAT | NULLABLE |  |
| `t7d_spend` | FLOAT | NULLABLE |  |
| `daily_cac` | FLOAT | NULLABLE |  |
| `single_sale_revenue_pct` | FLOAT | NULLABLE |  |
| `single_sale_users_pct` | FLOAT | NULLABLE |  |
| `organic_revenue_pct` | FLOAT | NULLABLE |  |

---

## Table Name: Daily_Report_All_CAC {#daily-report-all-cac}
**Type**: TABLE  
**Rows**: 52,478  
**Size**: 2,226,826 bytes  
**Created**: 2025-11-17T10:16:26.917000+00:00  
**Modified**: 2025-11-17T10:16:26.917000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `date` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `channel_code` | INTEGER | NULLABLE |  |
| `new_users` | INTEGER | NULLABLE |  |
| `spend_amount` | FLOAT | NULLABLE |  |
| `daily_cac` | FLOAT | NULLABLE |  |

---

## Table Name: Daily_Report_All_Rebill {#daily-report-all-rebill}
**Type**: TABLE  
**Rows**: 54,587  
**Size**: 2,273,634 bytes  
**Created**: 2025-11-20T16:14:34.292000+00:00  
**Modified**: 2025-11-20T16:14:34.293000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_Date` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Billing_Cycle` | INTEGER | NULLABLE |  |
| `Subscription_Users` | INTEGER | NULLABLE |  |
| `Rebill_Users` | INTEGER | NULLABLE |  |
| `Retention_Rate` | FLOAT | NULLABLE |  |

---

## Table Name: Major_Metrics_Report {#major-metrics-report}
**Type**: TABLE  
**Rows**: 10,169  
**Size**: 657,973 bytes  
**Created**: 2025-11-28T10:30:04.218000+00:00  
**Modified**: 2025-11-28T10:30:04.219000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_Date` | DATE | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Net_Revenue` | FLOAT | NULLABLE |  |
| `Daily_New_Users` | INTEGER | NULLABLE |  |
| `Daily_Spend` | FLOAT | NULLABLE |  |
| `Daily_CPA` | FLOAT | NULLABLE |  |
| `Daily_Regular_Users` | INTEGER | NULLABLE |  |
| `Daily_SS_Users` | INTEGER | NULLABLE |  |

---

## Table Name: Marketing_Reports {#marketing-reports}
**Type**: TABLE  
**Rows**: 49,630  
**Size**: 3,369,777 bytes  
**Created**: 2025-11-28T10:30:03.808000+00:00  
**Modified**: 2025-11-28T10:30:03.809000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Report_Date` | DATE | NULLABLE |  |
| `Entity_Name` | STRING | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Channel_Code` | STRING | NULLABLE |  |
| `Channel_Name` | STRING | NULLABLE |  |
| `Daily_New_Users` | INTEGER | NULLABLE |  |
| `Daily_Regular_Users` | INTEGER | NULLABLE |  |
| `Daily_SS_Users` | INTEGER | NULLABLE |  |
| `Daily_Spend` | FLOAT | NULLABLE |  |
| `Daily_CPA` | FLOAT | NULLABLE |  |

---

