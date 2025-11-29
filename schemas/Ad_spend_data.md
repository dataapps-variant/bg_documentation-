# Dataset: Ad_spend_data
*Generated: 2025-11-29 13:27:44*
---
## Summary
- **Total Tables**: 9
- **Total Views**: 3
- **Total Rows**: 5,513,983
- **Total Size**: 606,165,930 bytes (0.56 GB)

---

# Tables & Views

- [Table: Dim_Facebook_custid_appname_map](#dim-facebook-custid-appname-map)
- [Table: Dim_Linkedin_custid_appname_map](#dim-linkedin-custid-appname-map)
- [Table: Dim_channel_name_code_map](#dim-channel-name-code-map)
- [Table: Dim_finalurl_entityname_map](#dim-finalurl-entityname-map)
- [Table: Dim_geocode_countrycode_map](#dim-geocode-countrycode-map)
- [Table: Dim_google_custid_appname_map](#dim-google-custid-appname-map)
- [Table: Dim_spend_split](#dim-spend-split)
- [Table: Merged_Spend_Split_TBL](#merged-spend-split-tbl)
- [View: Merged_Spend_View](#merged-spend-view)
- [View: Merged_Spend_View_Split](#merged-spend-view-split)
- [View: Merged_Spend_View_Updated](#merged-spend-view-updated)
- [Table: Monthly_Spend_Summary](#monthly-spend-summary)

## Table Name: Dim_Facebook_custid_appname_map {#dim-facebook-custid-appname-map}
**Type**: TABLE  
**Rows**: 3  
**Size**: 76 bytes  
**Created**: 2025-09-08T12:49:32.185000+00:00  
**Modified**: 2025-09-08T12:49:32.185000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `App_ name` | STRING | NULLABLE |  |

---

## Table Name: Dim_Linkedin_custid_appname_map {#dim-linkedin-custid-appname-map}
**Type**: TABLE  
**Rows**: 1  
**Size**: 23 bytes  
**Created**: 2025-09-06T13:58:22.643000+00:00  
**Modified**: 2025-09-06T14:10:05.447000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `App_ name` | STRING | NULLABLE |  |

---

## Table Name: Dim_channel_name_code_map {#dim-channel-name-code-map}
**Type**: TABLE  
**Rows**: 12  
**Size**: 337 bytes  
**Created**: 2025-09-08T15:45:15.660000+00:00  
**Modified**: 2025-09-08T15:45:15.660000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | STRING | NULLABLE |  |

---

## Table Name: Dim_finalurl_entityname_map {#dim-finalurl-entityname-map}
**Type**: TABLE  
**Rows**: 97  
**Size**: 6,545 bytes  
**Created**: 2025-11-11T13:06:08.039000+00:00  
**Modified**: 2025-11-11T13:06:08.039000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Final_Url` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |

---

## Table Name: Dim_geocode_countrycode_map {#dim-geocode-countrycode-map}
**Type**: TABLE  
**Rows**: 226  
**Size**: 15,188 bytes  
**Created**: 2025-10-03T07:50:09.032000+00:00  
**Modified**: 2025-10-03T07:50:09.032000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Criteria ID` | INTEGER | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `Canonical Name` | STRING | NULLABLE |  |
| `Parent ID` | STRING | NULLABLE |  |
| `Country Code` | STRING | NULLABLE |  |
| `Target Type` | STRING | NULLABLE |  |
| `Status` | STRING | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## Table Name: Dim_google_custid_appname_map {#dim-google-custid-appname-map}
**Type**: TABLE  
**Rows**: 12  
**Size**: 314 bytes  
**Created**: 2025-09-09T10:12:04.116000+00:00  
**Modified**: 2025-09-09T10:12:04.116000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `external_customer_id` | INTEGER | NULLABLE |  |
| `account_name` | STRING | NULLABLE |  |
| `App_ name` | STRING | NULLABLE |  |

---

## Table Name: Dim_spend_split {#dim-spend-split}
**Type**: TABLE  
**Rows**: 183  
**Size**: 6,958 bytes  
**Created**: 2025-10-23T14:08:13.119000+00:00  
**Modified**: 2025-10-23T14:08:13.119000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Product_Name_final` | STRING | NULLABLE |  |
| `Allocation` | FLOAT | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Start_Date` | DATE | NULLABLE |  |
| `End_Date` | DATE | NULLABLE |  |
| `Country_code` | STRING | NULLABLE |  |

---

## Table Name: Merged_Spend_Split_TBL {#merged-spend-split-tbl}
**Type**: TABLE  
**Rows**: 5,513,421  
**Size**: 606,135,851 bytes  
**Created**: 2025-11-29T07:40:20.057000+00:00  
**Modified**: 2025-11-29T07:40:20.058000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | INTEGER | NULLABLE |  |
| `App_Name` | STRING | NULLABLE |  |
| `Final_URL_suffix_AFID` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Amount` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |
| `Product_Name_final` | STRING | NULLABLE |  |
| `Allocation` | FLOAT | NULLABLE |  |
| `allocated_spend` | FLOAT | NULLABLE |  |
| `Product_Name_Final_Merged` | STRING | NULLABLE |  |

---

## View Name: Merged_Spend_View {#merged-spend-view}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:49:55.526000+00:00  
**Modified**: 2025-09-09T09:49:55.526000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | STRING | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |
| `Final_URL_suffix_AFID` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Amount` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## View Name: Merged_Spend_View_Split {#merged-spend-view-split}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-16T10:00:07.778000+00:00  
**Modified**: 2025-10-16T10:00:07.778000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | INTEGER | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |
| `Final_URL_suffix_AFID` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Amount` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |
| `Product_Name_final` | STRING | NULLABLE |  |
| `Allocation` | FLOAT | NULLABLE |  |
| `allocated_spend` | FLOAT | NULLABLE |  |

---

## View Name: Merged_Spend_View_Updated {#merged-spend-view-updated}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-16T11:52:55.270000+00:00  
**Modified**: 2025-09-16T11:52:55.270000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Channel_name` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Channel_type` | STRING | NULLABLE |  |
| `Channel_code` | INTEGER | NULLABLE |  |
| `App_name` | STRING | NULLABLE |  |
| `Final_URL_suffix_AFID` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Amount` | FLOAT | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## Table Name: Monthly_Spend_Summary {#monthly-spend-summary}
**Type**: TABLE  
**Rows**: 28  
**Size**: 638 bytes  
**Created**: 2025-11-24T09:00:03.710000+00:00  
**Modified**: 2025-11-24T09:00:03.711000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `App_Name` | STRING | NULLABLE |  |
| `Channel_Name` | STRING | NULLABLE |  |
| `Total_Amount` | FLOAT | NULLABLE |  |

---

