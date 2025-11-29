# Dataset: Linkedin_ad_spend_data
*Generated: 2025-11-29 13:27:56*
---
## Summary
- **Total Tables**: 4
- **Total Views**: 1
- **Total Rows**: 9,151
- **Total Size**: 513,056 bytes (0.00 GB)

---

# Tables & Views

- [Table: Linkedin_Ads](#linkedin-ads)
- [Table: Linkedin_AdsDailyReport](#linkedin-adsdailyreport)
- [Table: Linkedin_Ads_URL](#linkedin-ads-url)
- [Table: Linkedin_Campaigns](#linkedin-campaigns)
- [View: Linkedin_merged_final_spend](#linkedin-merged-final-spend)

## Table Name: Linkedin_Ads {#linkedin-ads}
**Type**: TABLE  
**Rows**: 35  
**Size**: 1,243 bytes  
**Created**: 2025-09-06T07:17:03.742000+00:00  
**Modified**: 2025-11-29T05:52:30.583000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | INTEGER | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |

---

## Table Name: Linkedin_AdsDailyReport {#linkedin-adsdailyreport}
**Type**: TABLE  
**Rows**: 9,076  
**Size**: 508,256 bytes  
**Created**: 2025-09-06T07:17:03.576000+00:00  
**Modified**: 2025-11-29T05:52:31.169000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `AdId` | INTEGER | NULLABLE |  |
| `CostInUsd` | BIGNUMERIC | NULLABLE |  |
| `LandingPageClicks` | INTEGER | NULLABLE |  |

---

## Table Name: Linkedin_Ads_URL {#linkedin-ads-url}
**Type**: TABLE  
**Rows**: 35  
**Size**: 3,147 bytes  
**Created**: 2025-09-09T09:17:39.245000+00:00  
**Modified**: 2025-09-09T09:17:39.245000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Creative Name` | STRING | NULLABLE |  |
| `Ad ID` | INTEGER | NULLABLE |  |
| `Click URL` | STRING | NULLABLE |  |

---

## Table Name: Linkedin_Campaigns {#linkedin-campaigns}
**Type**: TABLE  
**Rows**: 5  
**Size**: 410 bytes  
**Created**: 2025-09-06T07:17:03.723000+00:00  
**Modified**: 2025-11-29T05:52:21.085000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | INTEGER | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `Locale_Country` | STRING | NULLABLE |  |
| `CostType` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `Type` | STRING | NULLABLE |  |

---

## View Name: Linkedin_merged_final_spend {#linkedin-merged-final-spend}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:10:54.669000+00:00  
**Modified**: 2025-09-09T09:10:54.669000+00:00  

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

