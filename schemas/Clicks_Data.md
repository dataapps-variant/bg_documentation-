# Dataset: Clicks_Data
*Generated: 2025-11-29 13:27:47*
---
## Summary
- **Total Tables**: 7
- **Total Views**: 0
- **Total Rows**: 875,992
- **Total Size**: 260,843,911 bytes (0.24 GB)

---

# Tables & Views

- [Table: Facebook_Clicks_JF_DailyAdInsights](#facebook-clicks-jf-dailyadinsights)
- [Table: Facebook_Clicks_JF_fullloadDailyAdInsights](#facebook-clicks-jf-fullloaddailyadinsights)
- [Table: Facebook_Clicks_JF_fullload_DailyAdInsights](#facebook-clicks-jf-fullload-dailyadinsights)
- [Table: MS_Ads_JF_AdPerformanceDailyReport](#ms-ads-jf-adperformancedailyreport)
- [Table: MS_Ads_JF_GeographicPerformanceDailyReport](#ms-ads-jf-geographicperformancedailyreport)
- [Table: MS_Clicks_PD_AdPerformanceDailyReport](#ms-clicks-pd-adperformancedailyreport)
- [Table: MS_Clicks_PD_GeographicPerformanceDailyReport](#ms-clicks-pd-geographicperformancedailyreport)

## Table Name: Facebook_Clicks_JF_DailyAdInsights {#facebook-clicks-jf-dailyadinsights}
**Type**: TABLE  
**Rows**: 50,310  
**Size**: 10,530,762 bytes  
**Created**: 2025-11-15T10:46:51.715000+00:00  
**Modified**: 2025-11-21T13:43:26.823000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `CostPerAdClick` | STRING | NULLABLE |  |
| `CostPerUniqueClick` | FLOAT | NULLABLE |  |
| `FullViewImpressions` | INTEGER | NULLABLE |  |
| `Impressions` | INTEGER | NULLABLE |  |
| `Reach` | FLOAT | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: Facebook_Clicks_JF_fullloadDailyAdInsights {#facebook-clicks-jf-fullloaddailyadinsights}
**Type**: TABLE  
**Rows**: 49,135  
**Size**: 10,282,474 bytes  
**Created**: 2025-11-25T14:19:49.085000+00:00  
**Modified**: 2025-11-25T14:27:05.300000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `CostPerAdClick` | STRING | NULLABLE |  |
| `CostPerUniqueClick` | FLOAT | NULLABLE |  |
| `FullViewImpressions` | INTEGER | NULLABLE |  |
| `Impressions` | INTEGER | NULLABLE |  |
| `Reach` | FLOAT | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: Facebook_Clicks_JF_fullload_DailyAdInsights {#facebook-clicks-jf-fullload-dailyadinsights}
**Type**: TABLE  
**Rows**: 1,313  
**Size**: 276,932 bytes  
**Created**: 2025-11-25T10:42:16.998000+00:00  
**Modified**: 2025-11-25T10:49:38.144000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `CostPerAdClick` | STRING | NULLABLE |  |
| `CostPerUniqueClick` | FLOAT | NULLABLE |  |
| `FullViewImpressions` | INTEGER | NULLABLE |  |
| `Impressions` | INTEGER | NULLABLE |  |
| `Reach` | FLOAT | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_JF_AdPerformanceDailyReport {#ms-ads-jf-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 367,441  
**Size**: 113,006,346 bytes  
**Created**: 2025-11-15T10:58:01.881000+00:00  
**Modified**: 2025-11-29T05:47:37.804000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `AccountName` | STRING | NULLABLE |  |
| `AccountNumber` | STRING | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `CampaignType` | STRING | NULLABLE |  |
| `BaseCampaignId` | INTEGER | NULLABLE |  |
| `AdGroupId` | INTEGER | NULLABLE |  |
| `AdId` | INTEGER | NULLABLE |  |
| `AdType` | STRING | NULLABLE |  |
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `DestinationUrl` | STRING | NULLABLE |  |
| `DisplayUrl` | STRING | NULLABLE |  |
| `FinalAppUrl` | STRING | NULLABLE |  |
| `FinalMobileUrl` | STRING | NULLABLE |  |
| `FinalUrl` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `AllConversionRate` | FLOAT | NULLABLE |  |
| `AllConversions` | INTEGER | NULLABLE |  |
| `AllConversionsQualified` | FLOAT | NULLABLE |  |
| `AllCostPerConversion` | FLOAT | NULLABLE |  |
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `CostPerConversion` | FLOAT | NULLABLE |  |
| `Impressions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_JF_GeographicPerformanceDailyReport {#ms-ads-jf-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 11,046  
**Size**: 1,539,438 bytes  
**Created**: 2025-11-15T10:58:01.867000+00:00  
**Modified**: 2025-11-29T05:47:31.577000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `BaseCampaignId` | INTEGER | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `AllConversions` | INTEGER | NULLABLE |  |
| `AllCostPerConversion` | FLOAT | NULLABLE |  |
| `Clicks` | INTEGER | NULLABLE |  |
| `ConversionRate` | FLOAT | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `CostPerConversion` | FLOAT | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Clicks_PD_AdPerformanceDailyReport {#ms-clicks-pd-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 393,898  
**Size**: 124,833,856 bytes  
**Created**: 2025-11-15T10:41:30.336000+00:00  
**Modified**: 2025-11-29T05:47:45.119000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `AccountName` | STRING | NULLABLE |  |
| `AccountNumber` | STRING | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `CampaignType` | STRING | NULLABLE |  |
| `BaseCampaignId` | INTEGER | NULLABLE |  |
| `AdGroupId` | INTEGER | NULLABLE |  |
| `AdId` | INTEGER | NULLABLE |  |
| `AdType` | STRING | NULLABLE |  |
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `DestinationUrl` | STRING | NULLABLE |  |
| `DisplayUrl` | STRING | NULLABLE |  |
| `FinalAppUrl` | STRING | NULLABLE |  |
| `FinalMobileUrl` | STRING | NULLABLE |  |
| `FinalUrl` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `AllConversionRate` | FLOAT | NULLABLE |  |
| `AllConversions` | INTEGER | NULLABLE |  |
| `AllConversionsQualified` | FLOAT | NULLABLE |  |
| `AllCostPerConversion` | FLOAT | NULLABLE |  |
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `CostPerConversion` | FLOAT | NULLABLE |  |
| `Impressions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Clicks_PD_GeographicPerformanceDailyReport {#ms-clicks-pd-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 2,849  
**Size**: 374,103 bytes  
**Created**: 2025-11-15T10:41:30.382000+00:00  
**Modified**: 2025-11-29T05:47:31.428000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Date` | DATE | NULLABLE |  |
| `AccountId` | INTEGER | NULLABLE |  |
| `BaseCampaignId` | INTEGER | NULLABLE |  |
| `CampaignId` | INTEGER | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `Country` | STRING | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `AllConversions` | INTEGER | NULLABLE |  |
| `AllCostPerConversion` | FLOAT | NULLABLE |  |
| `Clicks` | INTEGER | NULLABLE |  |
| `ConversionRate` | FLOAT | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `CostPerConversion` | FLOAT | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

