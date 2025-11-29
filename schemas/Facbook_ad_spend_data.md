# Dataset: Facbook_ad_spend_data
*Generated: 2025-11-29 13:27:49*
---
## Summary
- **Total Tables**: 9
- **Total Views**: 4
- **Total Rows**: 115,025
- **Total Size**: 18,333,211 bytes (0.02 GB)

---

# Tables & Views

- [Table: Facebook_Ads_AT_Country_Code_map](#facebook-ads-at-country-code-map)
- [Table: Facebook_Ads_AT_DailyAdInsights](#facebook-ads-at-dailyadinsights)
- [Table: Facebook_Ads_AT_URL_map](#facebook-ads-at-url-map)
- [Table: Facebook_Ads_CT_Country_Code_map](#facebook-ads-ct-country-code-map)
- [Table: Facebook_Ads_CT_DailyAdInsights](#facebook-ads-ct-dailyadinsights)
- [Table: Facebook_Ads_CT_URL_map](#facebook-ads-ct-url-map)
- [Table: Facebook_Ads_JF_Country_Code_map](#facebook-ads-jf-country-code-map)
- [Table: Facebook_Ads_JF_DailyAdInsights](#facebook-ads-jf-dailyadinsights)
- [Table: Facebook_Ads_JF_URL_map](#facebook-ads-jf-url-map)
- [View: Facebook_Merged_Spend_View](#facebook-merged-spend-view)
- [View: Facebook_final_spend_AT](#facebook-final-spend-at)
- [View: Facebook_final_spend_CT](#facebook-final-spend-ct)
- [View: Facebook_final_spend_JF](#facebook-final-spend-jf)

## Table Name: Facebook_Ads_AT_Country_Code_map {#facebook-ads-at-country-code-map}
**Type**: TABLE  
**Rows**: 433  
**Size**: 25,610 bytes  
**Created**: 2025-10-03T07:06:50.278000+00:00  
**Modified**: 2025-10-03T07:06:50.278000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Ad name` | STRING | NULLABLE |  |
| `Ad ID` | INTEGER | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |
| `Reporting starts` | DATE | NULLABLE |  |
| `Reporting ends` | DATE | NULLABLE |  |

---

## Table Name: Facebook_Ads_AT_DailyAdInsights {#facebook-ads-at-dailyadinsights}
**Type**: TABLE  
**Rows**: 9,049  
**Size**: 1,122,312 bytes  
**Created**: 2025-09-07T18:33:38.033000+00:00  
**Modified**: 2025-11-29T05:52:38.254000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `DateStart` | DATE | NULLABLE |  |
| `DateStop` | DATE | NULLABLE |  |
| `ReportTime` | STRING | NULLABLE |  |
| `AdId` | INTEGER | NULLABLE |  |
| `AdName` | STRING | NULLABLE |  |
| `AdSetId` | INTEGER | NULLABLE |  |
| `AdSetName` | STRING | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `LandingDestination` | STRING | NULLABLE |  |
| `LinkUrlAsset` | STRING | NULLABLE |  |
| `MediaAassetUrl` | STRING | NULLABLE |  |
| `MediaDestinationUrl` | STRING | NULLABLE |  |
| `MediaOriginUrl` | STRING | NULLABLE |  |
| `Region` | STRING | NULLABLE |  |
| `AccountCurrency` | STRING | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `AccountName` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: Facebook_Ads_AT_URL_map {#facebook-ads-at-url-map}
**Type**: TABLE  
**Rows**: 433  
**Size**: 85,138 bytes  
**Created**: 2025-10-03T10:07:36.063000+00:00  
**Modified**: 2025-10-03T10:07:36.063000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Ad name` | STRING | NULLABLE |  |
| `Ad ID` | INTEGER | NULLABLE |  |
| `URL` | STRING | NULLABLE |  |
| `Reporting starts` | DATE | NULLABLE |  |
| `Reporting ends` | DATE | NULLABLE |  |

---

## Table Name: Facebook_Ads_CT_Country_Code_map {#facebook-ads-ct-country-code-map}
**Type**: TABLE  
**Rows**: 82  
**Size**: 4,288 bytes  
**Created**: 2025-09-08T15:40:52.252000+00:00  
**Modified**: 2025-09-08T15:40:52.252000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Ad name` | STRING | NULLABLE |  |
| `Ad ID` | INTEGER | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |
| `Reporting starts` | DATE | NULLABLE |  |
| `Reporting ends` | DATE | NULLABLE |  |

---

## Table Name: Facebook_Ads_CT_DailyAdInsights {#facebook-ads-ct-dailyadinsights}
**Type**: TABLE  
**Rows**: 10,128  
**Size**: 1,385,552 bytes  
**Created**: 2025-09-07T18:33:00.931000+00:00  
**Modified**: 2025-11-29T05:52:23.894000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `DateStart` | DATE | NULLABLE |  |
| `DateStop` | DATE | NULLABLE |  |
| `ReportTime` | STRING | NULLABLE |  |
| `AdId` | INTEGER | NULLABLE |  |
| `AdName` | STRING | NULLABLE |  |
| `AdSetId` | INTEGER | NULLABLE |  |
| `AdSetName` | STRING | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `LandingDestination` | STRING | NULLABLE |  |
| `LinkUrlAsset` | STRING | NULLABLE |  |
| `MediaAassetUrl` | STRING | NULLABLE |  |
| `MediaDestinationUrl` | STRING | NULLABLE |  |
| `MediaOriginUrl` | STRING | NULLABLE |  |
| `Region` | STRING | NULLABLE |  |
| `AccountCurrency` | STRING | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `AccountName` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: Facebook_Ads_CT_URL_map {#facebook-ads-ct-url-map}
**Type**: TABLE  
**Rows**: 74  
**Size**: 11,898 bytes  
**Created**: 2025-10-03T10:11:58.666000+00:00  
**Modified**: 2025-10-03T10:11:58.666000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Ad name` | STRING | NULLABLE |  |
| `Ad ID` | INTEGER | NULLABLE |  |
| `URL` | STRING | NULLABLE |  |
| `Reporting starts` | DATE | NULLABLE |  |
| `Reporting ends` | DATE | NULLABLE |  |

---

## Table Name: Facebook_Ads_JF_Country_Code_map {#facebook-ads-jf-country-code-map}
**Type**: TABLE  
**Rows**: 838  
**Size**: 43,991 bytes  
**Created**: 2025-09-09T04:09:38.138000+00:00  
**Modified**: 2025-09-09T04:09:38.138000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Ad name` | STRING | NULLABLE |  |
| `Ad ID` | INTEGER | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |
| `Reporting starts` | DATE | NULLABLE |  |
| `Reporting ends` | DATE | NULLABLE |  |

---

## Table Name: Facebook_Ads_JF_DailyAdInsights {#facebook-ads-jf-dailyadinsights}
**Type**: TABLE  
**Rows**: 93,247  
**Size**: 15,548,161 bytes  
**Created**: 2025-09-07T18:32:22.540000+00:00  
**Modified**: 2025-11-29T05:52:43.532000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `DateStart` | DATE | NULLABLE |  |
| `DateStop` | DATE | NULLABLE |  |
| `ReportTime` | STRING | NULLABLE |  |
| `AdId` | INTEGER | NULLABLE |  |
| `AdName` | STRING | NULLABLE |  |
| `AdSetId` | INTEGER | NULLABLE |  |
| `AdSetName` | STRING | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `LandingDestination` | STRING | NULLABLE |  |
| `LinkUrlAsset` | STRING | NULLABLE |  |
| `MediaAassetUrl` | STRING | NULLABLE |  |
| `MediaDestinationUrl` | STRING | NULLABLE |  |
| `MediaOriginUrl` | STRING | NULLABLE |  |
| `Region` | STRING | NULLABLE |  |
| `AccountCurrency` | STRING | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `AccountName` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: Facebook_Ads_JF_URL_map {#facebook-ads-jf-url-map}
**Type**: TABLE  
**Rows**: 741  
**Size**: 106,261 bytes  
**Created**: 2025-09-09T03:48:51.775000+00:00  
**Modified**: 2025-09-09T03:48:51.775000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Ad name` | STRING | NULLABLE |  |
| `Ad ID` | INTEGER | NULLABLE |  |
| `URL` | STRING | NULLABLE |  |
| `Reporting starts` | DATE | NULLABLE |  |
| `Reporting ends` | DATE | NULLABLE |  |

---

## View Name: Facebook_Merged_Spend_View {#facebook-merged-spend-view}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:41:46.926000+00:00  
**Modified**: 2025-09-09T09:41:46.926000+00:00  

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

## View Name: Facebook_final_spend_AT {#facebook-final-spend-at}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:37:55.811000+00:00  
**Modified**: 2025-09-09T09:37:55.811000+00:00  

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

## View Name: Facebook_final_spend_CT {#facebook-final-spend-ct}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-10T09:34:36.064000+00:00  
**Modified**: 2025-09-10T09:34:36.064000+00:00  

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

## View Name: Facebook_final_spend_JF {#facebook-final-spend-jf}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-10T09:25:18.989000+00:00  
**Modified**: 2025-09-10T09:25:18.989000+00:00  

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

