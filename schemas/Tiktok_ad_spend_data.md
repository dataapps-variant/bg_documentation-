# Dataset: Tiktok_ad_spend_data
*Generated: 2025-11-29 13:28:27*
---
## Summary
- **Total Tables**: 16
- **Total Views**: 4
- **Total Rows**: 1,006,551
- **Total Size**: 89,927,790 bytes (0.08 GB)

---

# Tables & Views

- [Table: AdId_EntityName_Map_Override](#adid-entityname-map-override)
- [Table: TikTok_CT_AdGroups](#tiktok-ct-adgroups)
- [Table: TikTok_CT_Ads](#tiktok-ct-ads)
- [Table: TikTok_CT_AdsDailyReport](#tiktok-ct-adsdailyreport)
- [Table: TikTok_CT_Campaigns](#tiktok-ct-campaigns)
- [Table: TikTok_CT_Locations](#tiktok-ct-locations)
- [Table: TikTok_DT_AdGroups](#tiktok-dt-adgroups)
- [Table: TikTok_DT_Ads](#tiktok-dt-ads)
- [Table: TikTok_DT_AdsDailyReport](#tiktok-dt-adsdailyreport)
- [Table: TikTok_DT_Campaigns](#tiktok-dt-campaigns)
- [Table: TikTok_DT_Locations](#tiktok-dt-locations)
- [Table: TikTok_JF_AdGroups](#tiktok-jf-adgroups)
- [Table: TikTok_JF_Ads](#tiktok-jf-ads)
- [Table: TikTok_JF_AdsDailyReport](#tiktok-jf-adsdailyreport)
- [Table: TikTok_JF_Campaigns](#tiktok-jf-campaigns)
- [Table: TikTok_JF_Locations](#tiktok-jf-locations)
- [View: TikTok_merged_spend_view](#tiktok-merged-spend-view)
- [View: Tiktok_final_spend_CT](#tiktok-final-spend-ct)
- [View: Tiktok_final_spend_DT](#tiktok-final-spend-dt)
- [View: Tiktok_final_spend_JF](#tiktok-final-spend-jf)

## Table Name: AdId_EntityName_Map_Override {#adid-entityname-map-override}
**Type**: TABLE  
**Rows**: 33  
**Size**: 396 bytes  
**Created**: 2025-10-03T08:52:47.487000+00:00  
**Modified**: 2025-10-03T08:52:47.487000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `ADID` | INTEGER | NULLABLE |  |
| `Entity Name` | STRING | NULLABLE |  |

---

## Table Name: TikTok_CT_AdGroups {#tiktok-ct-adgroups}
**Type**: TABLE  
**Rows**: 9  
**Size**: 8,180 bytes  
**Created**: 2025-09-11T08:07:45.330000+00:00  
**Modified**: 2025-11-29T05:57:24.325000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `CampaignId` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `PlacementType` | STRING | NULLABLE |  |
| `LocationIds` | STRING | NULLABLE |  |
| `BudgetMode` | STRING | NULLABLE |  |
| `Budget` | BIGNUMERIC | NULLABLE |  |
| `ScheduleType` | STRING | NULLABLE |  |
| `ScheduleStartTime` | DATETIME | NULLABLE |  |
| `Pacing` | STRING | NULLABLE |  |
| `BillingEvent` | STRING | NULLABLE |  |
| `PromotionType` | STRING | NULLABLE |  |
| `ScheduleEndTime` | DATETIME | NULLABLE |  |
| `AdAccountId` | STRING | NULLABLE |  |
| `SplitTestGroupId` | STRING | NULLABLE |  |
| `SplitTestStatus` | STRING | NULLABLE |  |
| `ShareDisabled` | BOOLEAN | NULLABLE |  |
| `Placements` | STRING | NULLABLE |  |
| `InventoryFilterEnabled` | BOOLEAN | NULLABLE |  |
| `CommentDisabled` | BOOLEAN | NULLABLE |  |
| `AppId` | STRING | NULLABLE |  |
| `StoreId` | STRING | NULLABLE |  |
| `StoreAuthorizedBcId` | STRING | NULLABLE |  |
| `IdentityId` | STRING | NULLABLE |  |
| `IdentityType` | STRING | NULLABLE |  |
| `IdentityAuthorizedBcId` | STRING | NULLABLE |  |
| `AppDownloadUrl` | STRING | NULLABLE |  |
| `PixelId` | STRING | NULLABLE |  |
| `OptimizationEvent` | STRING | NULLABLE |  |
| `SecondaryOptimizationEvent` | STRING | NULLABLE |  |
| `CreativeMaterialMode` | STRING | NULLABLE |  |
| `AudienceIds` | STRING | NULLABLE |  |
| `ExcludedAudienceIds` | STRING | NULLABLE |  |
| `AudienceRule` | STRING | NULLABLE |  |
| `AudienceType` | STRING | NULLABLE |  |
| `IsHfss` | BOOLEAN | NULLABLE |  |
| `InterestCategoryIds` | STRING | NULLABLE |  |
| `InterestKeywordIds` | STRING | NULLABLE |  |
| `AgeGroups` | STRING | NULLABLE |  |
| `Gender` | STRING | NULLABLE |  |
| `Languages` | STRING | NULLABLE |  |
| `OperatingSystems` | STRING | NULLABLE |  |
| `NetworkTypes` | STRING | NULLABLE |  |
| `DevicePriceRanges` | STRING | NULLABLE |  |
| `MinAndroidVersion` | STRING | NULLABLE |  |
| `MinIosVersion` | STRING | NULLABLE |  |
| `Ios14Targeting` | STRING | NULLABLE |  |
| `DeviceModelIds` | STRING | NULLABLE |  |
| `HouseholdIncome` | STRING | NULLABLE |  |
| `ScheduledBudget` | BIGNUMERIC | NULLABLE |  |
| `Dayparting` | STRING | NULLABLE |  |
| `OptimizationGoal` | STRING | NULLABLE |  |
| `BidDisplayMode` | STRING | NULLABLE |  |
| `CpvVideoDuration` | STRING | NULLABLE |  |
| `ConversionWindow` | STRING | NULLABLE |  |
| `SkipLearningPhase` | BOOLEAN | NULLABLE |  |
| `BidType` | STRING | NULLABLE |  |
| `BidPrice` | BIGNUMERIC | NULLABLE |  |
| `ConversionBidPrice` | BIGNUMERIC | NULLABLE |  |
| `DeepBidType` | STRING | NULLABLE |  |
| `DeepCpaBid` | BIGNUMERIC | NULLABLE |  |
| `NextDayRetention` | BIGNUMERIC | NULLABLE |  |
| `SecondaryStatus` | STRING | NULLABLE |  |
| `OperationStatus` | STRING | NULLABLE |  |
| `Frequency` | INTEGER | NULLABLE |  |
| `FrequencySchedule` | INTEGER | NULLABLE |  |
| `StatisticType` | STRING | NULLABLE |  |
| `CarrierIds` | STRING | NULLABLE |  |
| `VideoDownloadDisabled` | BOOLEAN | NULLABLE |  |
| `BlockedPangleAppIds` | STRING | NULLABLE |  |
| `Actions` | STRING | NULLABLE |  |
| `RfPurchasedType` | STRING | NULLABLE |  |
| `PurchasedImpression` | INTEGER | NULLABLE |  |
| `PurchasedReach` | INTEGER | NULLABLE |  |
| `RfEstimatedCpr` | INTEGER | NULLABLE |  |
| `RfEstimatedFrequency` | INTEGER | NULLABLE |  |
| `IncludedPangleAudiencePackageIds` | STRING | NULLABLE |  |
| `ExcludedPangleAudiencePackageIds` | STRING | NULLABLE |  |
| `IsNewStructure` | BOOLEAN | NULLABLE |  |
| `CatalogId` | STRING | NULLABLE |  |
| `ProductSetId` | STRING | NULLABLE |  |
| `CatalogAuthorizedBcId` | STRING | NULLABLE |  |
| `IncludedCustomActions` | STRING | NULLABLE |  |
| `ExcludedCustomActions` | STRING | NULLABLE |  |
| `ShoppingAdsRetargetingType` | STRING | NULLABLE |  |
| `BrandSafetyType` | STRING | NULLABLE |  |
| `BrandSafetyPartner` | STRING | NULLABLE |  |
| `PromotionWebsiteType` | STRING | NULLABLE |  |
| `Ios14QuotaType` | STRING | NULLABLE |  |
| `RoasBid` | BIGNUMERIC | NULLABLE |  |
| `AutoTargetingEnabled` | BOOLEAN | NULLABLE |  |
| `ExpansionEnabled` | BOOLEAN | NULLABLE |  |
| `ExpansionTypes` | STRING | NULLABLE |  |
| `AppProfilePageState` | STRING | NULLABLE |  |
| `ShoppingAdsType` | STRING | NULLABLE |  |
| `ProductSource` | STRING | NULLABLE |  |
| `CreatedDate` | DATETIME | NULLABLE |  |
| `UpdatedDate` | DATETIME | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_CT_Ads {#tiktok-ct-ads}
**Type**: TABLE  
**Rows**: 128  
**Size**: 38,665 bytes  
**Created**: 2025-09-11T08:07:45.429000+00:00  
**Modified**: 2025-11-29T05:57:24.184000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `AdGroupId` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `IdentityId` | STRING | NULLABLE |  |
| `IdentityType` | STRING | NULLABLE |  |
| `CampaignId` | STRING | NULLABLE |  |
| `AdvertiserId` | STRING | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `LandingPageUrl` | STRING | NULLABLE |  |
| `LandingPageUrls` | STRING | NULLABLE |  |
| `DisplayName` | STRING | NULLABLE |  |
| `ProfileImageUrl` | STRING | NULLABLE |  |
| `ImpressionTrackingUrl` | STRING | NULLABLE |  |
| `ClickTrackingUrl` | STRING | NULLABLE |  |
| `PlayableUrl` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_CT_AdsDailyReport {#tiktok-ct-adsdailyreport}
**Type**: TABLE  
**Rows**: 15,385  
**Size**: 3,860,468 bytes  
**Created**: 2025-09-11T07:12:06.808000+00:00  
**Modified**: 2025-11-29T05:57:26.154000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `CampaignId` | STRING | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `AdGroupId` | STRING | NULLABLE |  |
| `AdGroupName` | STRING | NULLABLE |  |
| `AdId` | STRING | NULLABLE |  |
| `AdName` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Spend` | BIGNUMERIC | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_CT_Campaigns {#tiktok-ct-campaigns}
**Type**: TABLE  
**Rows**: 9  
**Size**: 1,036 bytes  
**Created**: 2025-09-11T08:07:45.336000+00:00  
**Modified**: 2025-11-29T05:57:22.691000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `Type` | STRING | NULLABLE |  |
| `AdAccountId` | STRING | NULLABLE |  |
| `CreatedDate` | DATETIME | NULLABLE |  |
| `UpdatedDate` | DATETIME | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_CT_Locations {#tiktok-ct-locations}
**Type**: TABLE  
**Rows**: 249,708  
**Size**: 12,312,014 bytes  
**Created**: 2025-09-11T08:07:45.455000+00:00  
**Modified**: 2025-09-11T08:09:57.317000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `Placement` | STRING | NULLABLE |  |
| `ObjectiveType` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_DT_AdGroups {#tiktok-dt-adgroups}
**Type**: TABLE  
**Rows**: 25  
**Size**: 2,860 bytes  
**Created**: 2025-09-03T10:02:09.955000+00:00  
**Modified**: 2025-11-29T05:56:11.400000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `CampaignId` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `PlacementType` | STRING | NULLABLE |  |
| `LocationIds` | STRING | NULLABLE |  |
| `AdAccountId` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |
| `Actions` | STRING | NULLABLE |  |

---

## Table Name: TikTok_DT_Ads {#tiktok-dt-ads}
**Type**: TABLE  
**Rows**: 305  
**Size**: 87,140 bytes  
**Created**: 2025-09-03T10:02:09.951000+00:00  
**Modified**: 2025-11-29T05:56:12.285000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `AdGroupId` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `IdentityId` | STRING | NULLABLE |  |
| `IdentityType` | STRING | NULLABLE |  |
| `CampaignId` | STRING | NULLABLE |  |
| `AdvertiserId` | STRING | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `LandingPageUrl` | STRING | NULLABLE |  |
| `LandingPageUrls` | STRING | NULLABLE |  |
| `DisplayName` | STRING | NULLABLE |  |
| `ProfileImageUrl` | STRING | NULLABLE |  |
| `ImpressionTrackingUrl` | STRING | NULLABLE |  |
| `ClickTrackingUrl` | STRING | NULLABLE |  |
| `PlayableUrl` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_DT_AdsDailyReport {#tiktok-dt-adsdailyreport}
**Type**: TABLE  
**Rows**: 11,629  
**Size**: 2,878,190 bytes  
**Created**: 2025-09-03T10:02:10.022000+00:00  
**Modified**: 2025-11-29T05:56:32.661000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `CampaignId` | STRING | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `AdGroupId` | STRING | NULLABLE |  |
| `AdGroupName` | STRING | NULLABLE |  |
| `AdId` | STRING | NULLABLE |  |
| `AdName` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Spend` | BIGNUMERIC | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_DT_Campaigns {#tiktok-dt-campaigns}
**Type**: TABLE  
**Rows**: 15  
**Size**: 1,601 bytes  
**Created**: 2025-09-03T10:02:10.040000+00:00  
**Modified**: 2025-11-29T05:56:15.492000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `Type` | STRING | NULLABLE |  |
| `AdAccountId` | STRING | NULLABLE |  |
| `CreatedDate` | DATETIME | NULLABLE |  |
| `UpdatedDate` | DATETIME | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_DT_Locations {#tiktok-dt-locations}
**Type**: TABLE  
**Rows**: 249,708  
**Size**: 10,314,350 bytes  
**Created**: 2025-09-03T10:02:10.421000+00:00  
**Modified**: 2025-09-11T01:57:45.426000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `Placement` | STRING | NULLABLE |  |
| `ObjectiveType` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_JF_AdGroups {#tiktok-jf-adgroups}
**Type**: TABLE  
**Rows**: 261  
**Size**: 22,415 bytes  
**Created**: 2025-09-11T09:07:39.742000+00:00  
**Modified**: 2025-11-29T05:47:23.815000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `CampaignId` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `PlacementType` | STRING | NULLABLE |  |
| `LocationIds` | STRING | NULLABLE |  |
| `Actions` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_JF_Ads {#tiktok-jf-ads}
**Type**: TABLE  
**Rows**: 1,667  
**Size**: 476,031 bytes  
**Created**: 2025-09-11T09:07:39.926000+00:00  
**Modified**: 2025-11-29T05:47:31.378000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `AdGroupId` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `IdentityId` | STRING | NULLABLE |  |
| `IdentityType` | STRING | NULLABLE |  |
| `CampaignId` | STRING | NULLABLE |  |
| `AdvertiserId` | STRING | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `LandingPageUrl` | STRING | NULLABLE |  |
| `LandingPageUrls` | STRING | NULLABLE |  |
| `DisplayName` | STRING | NULLABLE |  |
| `ProfileImageUrl` | STRING | NULLABLE |  |
| `ImpressionTrackingUrl` | STRING | NULLABLE |  |
| `ClickTrackingUrl` | STRING | NULLABLE |  |
| `PlayableUrl` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_JF_AdsDailyReport {#tiktok-jf-adsdailyreport}
**Type**: TABLE  
**Rows**: 227,906  
**Size**: 47,605,040 bytes  
**Created**: 2025-09-11T07:16:11.535000+00:00  
**Modified**: 2025-11-29T05:47:34.888000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `CampaignId` | STRING | NULLABLE |  |
| `CampaignName` | STRING | NULLABLE |  |
| `AdGroupId` | STRING | NULLABLE |  |
| `AdGroupName` | STRING | NULLABLE |  |
| `AdId` | STRING | NULLABLE |  |
| `AdName` | STRING | NULLABLE |  |
| `Date` | DATE | NULLABLE |  |
| `Spend` | BIGNUMERIC | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_JF_Campaigns {#tiktok-jf-campaigns}
**Type**: TABLE  
**Rows**: 55  
**Size**: 7,390 bytes  
**Created**: 2025-09-11T09:07:39.929000+00:00  
**Modified**: 2025-11-29T05:47:17.127000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `Type` | STRING | NULLABLE |  |
| `AdAccountId` | STRING | NULLABLE |  |
| `CreatedDate` | DATETIME | NULLABLE |  |
| `UpdatedDate` | DATETIME | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## Table Name: TikTok_JF_Locations {#tiktok-jf-locations}
**Type**: TABLE  
**Rows**: 249,708  
**Size**: 12,312,014 bytes  
**Created**: 2025-09-11T09:07:39.927000+00:00  
**Modified**: 2025-09-11T09:12:26.739000+00:00  

### Schema
| Column Name | Data Type | Mode | Description |
|-------------|-----------|------|-------------|
| `Id` | STRING | NULLABLE |  |
| `Placement` | STRING | NULLABLE |  |
| `ObjectiveType` | STRING | NULLABLE |  |
| `Name` | STRING | NULLABLE |  |
| `_skyvia_sync` | DATETIME | NULLABLE |  |

---

## View Name: TikTok_merged_spend_view {#tiktok-merged-spend-view}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-09T09:30:41.299000+00:00  
**Modified**: 2025-09-09T09:30:41.299000+00:00  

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
| `Amount` | BIGNUMERIC | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |
| `Data_Source` | STRING | NULLABLE |  |

---

## View Name: Tiktok_final_spend_CT {#tiktok-final-spend-ct}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-10-03T09:01:10.432000+00:00  
**Modified**: 2025-10-03T09:01:10.432000+00:00  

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
| `Amount` | BIGNUMERIC | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## View Name: Tiktok_final_spend_DT {#tiktok-final-spend-dt}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-11T09:41:53.792000+00:00  
**Modified**: 2025-09-11T09:41:53.792000+00:00  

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
| `Amount` | BIGNUMERIC | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

## View Name: Tiktok_final_spend_JF {#tiktok-final-spend-jf}
**Type**: VIEW  
**Rows**: 0  
**Size**: 0 bytes  
**Created**: 2025-09-11T09:38:26.412000+00:00  
**Modified**: 2025-09-11T09:38:26.412000+00:00  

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
| `Amount` | BIGNUMERIC | NULLABLE |  |
| `Source` | STRING | NULLABLE |  |

---

