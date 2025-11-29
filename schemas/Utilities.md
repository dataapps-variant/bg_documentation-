# Dataset: Utilities
*Generated: 2025-11-29 13:28:29*
---
## Summary
- **Total Tables**: 3
- **Total Views**: 0
- **Total Rows**: 181,439
- **Total Size**: 8,161,811 bytes (0.01 GB)

---

# Tables & Views

- [Table: All_Apps_Users_Spend](#all-apps-users-spend)
- [Table: CWC_base_data](#cwc-base-data)
- [Table: New_User_Count_by_Day](#new-user-count-by-day)

## Table Name: All_Apps_Users_Spend {#all-apps-users-spend}
**Type**: TABLE  
**Rows**: 66,386  
**Size**: 3,225,407 bytes  
**Created**: 2025-10-06T16:37:43.357000+00:00  
**Modified**: 2025-10-06T16:37:43.358000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Day_Charged` | DATE | NULLABLE |  |
| `APP_SHORT_NAME` | STRING | NULLABLE |  |
| `PLAN_NAME` | STRING | NULLABLE |  |
| `Channel` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Cohort` | STRING | NULLABLE |  |
| `Type` | STRING | NULLABLE |  |
| `Metric` | FLOAT | NULLABLE |  |

---

## Table Name: CWC_base_data {#cwc-base-data}
**Type**: TABLE  
**Rows**: 33,414  
**Size**: 1,508,351 bytes  
**Created**: 2025-11-28T10:15:05.433000+00:00  
**Modified**: 2025-11-28T10:15:05.434000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date_of_Sale` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | STRING | NULLABLE |  |
| `Spend_Country_Code_AFID` | STRING | NULLABLE |  |
| `Metric` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## Table Name: New_User_Count_by_Day {#new-user-count-by-day}
**Type**: TABLE  
**Rows**: 81,639  
**Size**: 3,428,053 bytes  
**Created**: 2025-11-28T12:00:04.020000+00:00  
**Modified**: 2025-11-28T12:00:04.021000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date_of_Sale` | DATE | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `AFID_CHANNEL` | INTEGER | NULLABLE |  |
| `Spend_Country_Code_AFID` | STRING | NULLABLE |  |
| `Plan_Name` | STRING | NULLABLE |  |
| `Daily_Users` | INTEGER | NULLABLE |  |

---

