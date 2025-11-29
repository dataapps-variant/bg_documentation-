# Dataset: MS_ad_spend_data
*Generated: 2025-11-29 13:28:00*
---
## Summary
- **Total Tables**: 30
- **Total Views**: 21
- **Total Rows**: 1,332,843
- **Total Size**: 342,185,789 bytes (0.32 GB)

---

# Tables & Views

- [Table: MS_Ads_AT_AdPerformanceDailyReport](#ms-ads-at-adperformancedailyreport)
- [Table: MS_Ads_AT_CampaignPerformanceDailyReport](#ms-ads-at-campaignperformancedailyreport)
- [Table: MS_Ads_AT_GeographicPerformanceDailyReport](#ms-ads-at-geographicperformancedailyreport)
- [Table: MS_Ads_CL_AdPerformanceDailyReport](#ms-ads-cl-adperformancedailyreport)
- [Table: MS_Ads_CL_CampaignPerformanceDailyReport](#ms-ads-cl-campaignperformancedailyreport)
- [Table: MS_Ads_CL_GeographicPerformanceDailyReport](#ms-ads-cl-geographicperformancedailyreport)
- [Table: MS_Ads_CN_AdPerformanceDailyReport](#ms-ads-cn-adperformancedailyreport)
- [Table: MS_Ads_CN_CampaignPerformanceDailyReport](#ms-ads-cn-campaignperformancedailyreport)
- [Table: MS_Ads_CN_GeographicPerformanceDailyReport](#ms-ads-cn-geographicperformancedailyreport)
- [Table: MS_Ads_CT_AdPerformanceDailyReport](#ms-ads-ct-adperformancedailyreport)
- [Table: MS_Ads_CT_CampaignPerformanceDailyReport](#ms-ads-ct-campaignperformancedailyreport)
- [Table: MS_Ads_CT_GeographicPerformanceDailyReport](#ms-ads-ct-geographicperformancedailyreport)
- [Table: MS_Ads_EN_AdPerformanceDailyReport](#ms-ads-en-adperformancedailyreport)
- [Table: MS_Ads_EN_CampaignPerformanceDailyReport](#ms-ads-en-campaignperformancedailyreport)
- [Table: MS_Ads_EN_GeographicPerformanceDailyReport](#ms-ads-en-geographicperformancedailyreport)
- [Table: MS_Ads_FS_AdPerformanceDailyReport](#ms-ads-fs-adperformancedailyreport)
- [Table: MS_Ads_FS_CampaignPerformanceDailyReport](#ms-ads-fs-campaignperformancedailyreport)
- [Table: MS_Ads_FS_GeographicPerformanceDailyReport](#ms-ads-fs-geographicperformancedailyreport)
- [Table: MS_Ads_IQ_AdPerformanceDailyReport](#ms-ads-iq-adperformancedailyreport)
- [Table: MS_Ads_IQ_CampaignPerformanceDailyReport](#ms-ads-iq-campaignperformancedailyreport)
- [Table: MS_Ads_IQ_GeographicPerformanceDailyReport](#ms-ads-iq-geographicperformancedailyreport)
- [Table: MS_Ads_JF_AdPerformanceDailyReport](#ms-ads-jf-adperformancedailyreport)
- [Table: MS_Ads_JF_CampaignPerformanceDailyReport](#ms-ads-jf-campaignperformancedailyreport)
- [Table: MS_Ads_JF_GeographicPerformanceDailyReport](#ms-ads-jf-geographicperformancedailyreport)
- [Table: MS_Ads_PD_AdPerformanceDailyReport](#ms-ads-pd-adperformancedailyreport)
- [Table: MS_Ads_PD_CampaignPerformanceDailyReport](#ms-ads-pd-campaignperformancedailyreport)
- [Table: MS_Ads_PD_GeographicPerformanceDailyReport](#ms-ads-pd-geographicperformancedailyreport)
- [Table: MS_Ads_RT_AdPerformanceDailyReport](#ms-ads-rt-adperformancedailyreport)
- [Table: MS_Ads_RT_CampaignPerformanceDailyReport](#ms-ads-rt-campaignperformancedailyreport)
- [Table: MS_Ads_RT_GeographicPerformanceDailyReport](#ms-ads-rt-geographicperformancedailyreport)
- [View: MS_Ads_final_spend_AT](#ms-ads-final-spend-at)
- [View: MS_Ads_final_spend_CL](#ms-ads-final-spend-cl)
- [View: MS_Ads_final_spend_CN](#ms-ads-final-spend-cn)
- [View: MS_Ads_final_spend_CT](#ms-ads-final-spend-ct)
- [View: MS_Ads_final_spend_EN](#ms-ads-final-spend-en)
- [View: MS_Ads_final_spend_FS](#ms-ads-final-spend-fs)
- [View: MS_Ads_final_spend_IQ](#ms-ads-final-spend-iq)
- [View: MS_Ads_final_spend_JF](#ms-ads-final-spend-jf)
- [View: MS_Ads_final_spend_PD](#ms-ads-final-spend-pd)
- [View: MS_Ads_final_spend_RT](#ms-ads-final-spend-rt)
- [View: MS_Merged_Spend_View](#ms-merged-spend-view)
- [View: MS_campaigns_final_spend_AT](#ms-campaigns-final-spend-at)
- [View: MS_campaigns_final_spend_CL](#ms-campaigns-final-spend-cl)
- [View: MS_campaigns_final_spend_CN](#ms-campaigns-final-spend-cn)
- [View: MS_campaigns_final_spend_CT](#ms-campaigns-final-spend-ct)
- [View: MS_campaigns_final_spend_EN](#ms-campaigns-final-spend-en)
- [View: MS_campaigns_final_spend_FS](#ms-campaigns-final-spend-fs)
- [View: MS_campaigns_final_spend_IQ](#ms-campaigns-final-spend-iq)
- [View: MS_campaigns_final_spend_JF](#ms-campaigns-final-spend-jf)
- [View: MS_campaigns_final_spend_PD](#ms-campaigns-final-spend-pd)
- [View: MS_campaigns_final_spend_RT](#ms-campaigns-final-spend-rt)

## Table Name: MS_Ads_AT_AdPerformanceDailyReport {#ms-ads-at-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 43,039  
**Size**: 8,918,534 bytes  
**Created**: 2025-08-28T22:47:00.488000+00:00  
**Modified**: 2025-11-29T05:47:06.986000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_AT_CampaignPerformanceDailyReport {#ms-ads-at-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 2,353  
**Size**: 278,437 bytes  
**Created**: 2025-08-28T22:47:00.492000+00:00  
**Modified**: 2025-11-29T05:47:09.980000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_AT_GeographicPerformanceDailyReport {#ms-ads-at-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 2,375  
**Size**: 235,413 bytes  
**Created**: 2025-08-28T22:47:00.451000+00:00  
**Modified**: 2025-11-29T05:47:06.799000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CL_AdPerformanceDailyReport {#ms-ads-cl-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 107,779  
**Size**: 32,295,414 bytes  
**Created**: 2025-09-05T10:54:35.245000+00:00  
**Modified**: 2025-11-29T05:47:22.245000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CL_CampaignPerformanceDailyReport {#ms-ads-cl-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,096  
**Size**: 252,628 bytes  
**Created**: 2025-09-05T10:54:35.244000+00:00  
**Modified**: 2025-11-29T05:47:15.812000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CL_GeographicPerformanceDailyReport {#ms-ads-cl-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,100  
**Size**: 123,176 bytes  
**Created**: 2025-09-05T10:54:35.236000+00:00  
**Modified**: 2025-11-29T05:47:40.838000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CN_AdPerformanceDailyReport {#ms-ads-cn-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 70,207  
**Size**: 22,110,666 bytes  
**Created**: 2025-08-28T22:47:04.041000+00:00  
**Modified**: 2025-11-29T05:47:12.149000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CN_CampaignPerformanceDailyReport {#ms-ads-cn-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 712  
**Size**: 90,424 bytes  
**Created**: 2025-08-28T22:47:04.072000+00:00  
**Modified**: 2025-11-29T05:47:15.123000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CN_GeographicPerformanceDailyReport {#ms-ads-cn-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 708  
**Size**: 75,756 bytes  
**Created**: 2025-08-28T22:47:03.903000+00:00  
**Modified**: 2025-11-29T05:47:13.260000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CT_AdPerformanceDailyReport {#ms-ads-ct-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 15,655  
**Size**: 4,050,156 bytes  
**Created**: 2025-08-28T22:47:31.229000+00:00  
**Modified**: 2025-11-29T05:47:20.348000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CT_CampaignPerformanceDailyReport {#ms-ads-ct-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,989  
**Size**: 267,003 bytes  
**Created**: 2025-08-28T22:47:31.284000+00:00  
**Modified**: 2025-11-29T05:47:19.358000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_CT_GeographicPerformanceDailyReport {#ms-ads-ct-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,987  
**Size**: 212,555 bytes  
**Created**: 2025-08-28T22:47:31.367000+00:00  
**Modified**: 2025-11-29T05:47:16.022000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_EN_AdPerformanceDailyReport {#ms-ads-en-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 8,470  
**Size**: 1,888,810 bytes  
**Created**: 2025-08-28T22:47:14.371000+00:00  
**Modified**: 2025-11-29T05:47:14.094000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_EN_CampaignPerformanceDailyReport {#ms-ads-en-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 710  
**Size**: 89,460 bytes  
**Created**: 2025-08-28T22:47:14.413000+00:00  
**Modified**: 2025-11-29T05:47:22.600000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_EN_GeographicPerformanceDailyReport {#ms-ads-en-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 713  
**Size**: 72,696 bytes  
**Created**: 2025-08-28T22:47:14.260000+00:00  
**Modified**: 2025-11-29T05:47:19.048000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_FS_AdPerformanceDailyReport {#ms-ads-fs-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 34,323  
**Size**: 6,594,078 bytes  
**Created**: 2025-09-02T11:28:18.521000+00:00  
**Modified**: 2025-11-29T05:47:26.255000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_FS_CampaignPerformanceDailyReport {#ms-ads-fs-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,927  
**Size**: 209,802 bytes  
**Created**: 2025-09-02T11:28:18.592000+00:00  
**Modified**: 2025-11-29T05:47:20.271000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_FS_GeographicPerformanceDailyReport {#ms-ads-fs-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,927  
**Size**: 175,116 bytes  
**Created**: 2025-09-02T11:28:18.542000+00:00  
**Modified**: 2025-11-29T05:47:20.087000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_IQ_AdPerformanceDailyReport {#ms-ads-iq-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 99,865  
**Size**: 20,220,828 bytes  
**Created**: 2025-08-28T22:47:27.667000+00:00  
**Modified**: 2025-11-29T05:47:19.974000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_IQ_CampaignPerformanceDailyReport {#ms-ads-iq-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,343  
**Size**: 168,561 bytes  
**Created**: 2025-08-28T22:47:27.815000+00:00  
**Modified**: 2025-11-29T05:47:13.600000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_IQ_GeographicPerformanceDailyReport {#ms-ads-iq-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,355  
**Size**: 132,764 bytes  
**Created**: 2025-08-28T22:47:27.746000+00:00  
**Modified**: 2025-11-29T05:47:13.405000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_JF_AdPerformanceDailyReport {#ms-ads-jf-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 367,437  
**Size**: 85,007,759 bytes  
**Created**: 2025-08-28T22:47:30.564000+00:00  
**Modified**: 2025-11-29T05:47:25.008000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_JF_CampaignPerformanceDailyReport {#ms-ads-jf-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 5,557  
**Size**: 716,495 bytes  
**Created**: 2025-08-28T22:47:30.503000+00:00  
**Modified**: 2025-11-29T05:47:14.594000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_JF_GeographicPerformanceDailyReport {#ms-ads-jf-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 5,567  
**Size**: 606,227 bytes  
**Created**: 2025-08-28T22:47:30.585000+00:00  
**Modified**: 2025-11-29T05:47:25.743000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_PD_AdPerformanceDailyReport {#ms-ads-pd-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 393,898  
**Size**: 107,890,368 bytes  
**Created**: 2025-08-28T22:46:58.615000+00:00  
**Modified**: 2025-11-29T05:47:27.394000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_PD_CampaignPerformanceDailyReport {#ms-ads-pd-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 2,456  
**Size**: 481,034 bytes  
**Created**: 2025-08-28T22:46:58.560000+00:00  
**Modified**: 2025-11-29T05:47:19.442000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_PD_GeographicPerformanceDailyReport {#ms-ads-pd-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 2,851  
**Size**: 304,545 bytes  
**Created**: 2025-08-28T22:46:58.594000+00:00  
**Modified**: 2025-11-29T05:47:25.746000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_RT_AdPerformanceDailyReport {#ms-ads-rt-adperformancedailyreport}
**Type**: TABLE  
**Rows**: 153,210  
**Size**: 48,331,591 bytes  
**Created**: 2025-08-28T22:47:04.223000+00:00  
**Modified**: 2025-11-29T05:47:11.960000+00:00  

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
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_RT_CampaignPerformanceDailyReport {#ms-ads-rt-campaignperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,096  
**Size**: 258,108 bytes  
**Created**: 2025-08-28T22:47:04.202000+00:00  
**Modified**: 2025-11-29T05:47:15.621000+00:00  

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
| `CustomerId` | INTEGER | NULLABLE |  |
| `CurrencyCode` | STRING | NULLABLE |  |
| `FinalUrlSuffix` | STRING | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## Table Name: MS_Ads_RT_GeographicPerformanceDailyReport {#ms-ads-rt-geographicperformancedailyreport}
**Type**: TABLE  
**Rows**: 1,138  
**Size**: 127,385 bytes  
**Created**: 2025-08-28T22:47:04.124000+00:00  
**Modified**: 2025-11-29T05:47:13.435000+00:00  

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
| `Clicks` | INTEGER | NULLABLE |  |
| `Conversions` | INTEGER | NULLABLE |  |
| `Spend` | FLOAT | NULLABLE |  |

---

## View Name: MS_Ads_final_spend_AT {#ms-ads-final-spend-at}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:29:30.383000+00:00  
**Modified**: 2025-09-09T09:29:30.383000+00:00  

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

## View Name: MS_Ads_final_spend_CL {#ms-ads-final-spend-cl}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:28:55.658000+00:00  
**Modified**: 2025-09-09T09:28:55.658000+00:00  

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

## View Name: MS_Ads_final_spend_CN {#ms-ads-final-spend-cn}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:27:55.955000+00:00  
**Modified**: 2025-09-09T09:27:55.955000+00:00  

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

## View Name: MS_Ads_final_spend_CT {#ms-ads-final-spend-ct}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:28:27.366000+00:00  
**Modified**: 2025-09-09T09:28:27.366000+00:00  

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

## View Name: MS_Ads_final_spend_EN {#ms-ads-final-spend-en}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:27:31.825000+00:00  
**Modified**: 2025-09-09T09:27:31.825000+00:00  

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

## View Name: MS_Ads_final_spend_FS {#ms-ads-final-spend-fs}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:27:07.100000+00:00  
**Modified**: 2025-09-09T09:27:07.100000+00:00  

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

## View Name: MS_Ads_final_spend_IQ {#ms-ads-final-spend-iq}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:26:40.954000+00:00  
**Modified**: 2025-09-09T09:26:40.954000+00:00  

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

## View Name: MS_Ads_final_spend_JF {#ms-ads-final-spend-jf}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:26:09.453000+00:00  
**Modified**: 2025-09-09T09:26:09.453000+00:00  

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

## View Name: MS_Ads_final_spend_PD {#ms-ads-final-spend-pd}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:25:34.122000+00:00  
**Modified**: 2025-09-09T09:25:34.122000+00:00  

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

## View Name: MS_Ads_final_spend_RT {#ms-ads-final-spend-rt}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T06:16:19.877000+00:00  
**Modified**: 2025-09-09T06:16:19.877000+00:00  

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

## View Name: MS_Merged_Spend_View {#ms-merged-spend-view}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-05T12:15:12.861000+00:00  
**Modified**: 2025-09-05T12:15:12.861000+00:00  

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

## View Name: MS_campaigns_final_spend_AT {#ms-campaigns-final-spend-at}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:03:27.656000+00:00  
**Modified**: 2025-09-09T09:03:27.656000+00:00  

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

## View Name: MS_campaigns_final_spend_CL {#ms-campaigns-final-spend-cl}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:02:46.174000+00:00  
**Modified**: 2025-09-09T09:02:46.174000+00:00  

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

## View Name: MS_campaigns_final_spend_CN {#ms-campaigns-final-spend-cn}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:01:45.497000+00:00  
**Modified**: 2025-09-09T09:01:45.497000+00:00  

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

## View Name: MS_campaigns_final_spend_CT {#ms-campaigns-final-spend-ct}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:00:37.714000+00:00  
**Modified**: 2025-09-09T09:00:37.714000+00:00  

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

## View Name: MS_campaigns_final_spend_EN {#ms-campaigns-final-spend-en}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T07:18:21.127000+00:00  
**Modified**: 2025-09-09T07:18:21.127000+00:00  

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

## View Name: MS_campaigns_final_spend_FS {#ms-campaigns-final-spend-fs}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T07:17:15.132000+00:00  
**Modified**: 2025-09-09T07:17:15.132000+00:00  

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

## View Name: MS_campaigns_final_spend_IQ {#ms-campaigns-final-spend-iq}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T07:16:12.405000+00:00  
**Modified**: 2025-09-09T07:16:12.405000+00:00  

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

## View Name: MS_campaigns_final_spend_JF {#ms-campaigns-final-spend-jf}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T07:15:09.965000+00:00  
**Modified**: 2025-09-09T07:15:09.965000+00:00  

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

## View Name: MS_campaigns_final_spend_PD {#ms-campaigns-final-spend-pd}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T07:13:38.474000+00:00  
**Modified**: 2025-09-09T07:13:38.474000+00:00  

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

## View Name: MS_campaigns_final_spend_RT {#ms-campaigns-final-spend-rt}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T06:34:40.972000+00:00  
**Modified**: 2025-09-09T06:34:40.972000+00:00  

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

